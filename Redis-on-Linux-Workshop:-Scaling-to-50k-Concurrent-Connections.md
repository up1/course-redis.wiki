# Redis on Linux Workshop: Scaling to 50k Concurrent Connections

## 1. Setup Redis
```
sudo apt update && sudo apt install -y redis-server redis-tools
redis-server --version 
sudo systemctl stop redis-server
mkdir -p ~/redis-lab && cd ~/redis-lab
```

## 2. Essential config for 50k concurrency

### 2.1 Layer 1: file descriptors
For systemd (recommended): sudo systemctl edit redis-server
```
[Service]
LimitNOFILE=100000
```

For a shell-launched test: ulimit -n 100000 (may require raising the hard limit in /etc/security/limits.conf)

### 2.2 Layer 2: kernel sysctls
Create /etc/sysctl.d/99-redis.conf, then sudo sysctl --system

```
# Accept queue: Redis tcp-backlog is silently capped by somaxconn
net.core.somaxconn = 65535
net.ipv4.tcp_max_syn_backlog = 65535
net.core.netdev_max_backlog = 16384

# System-wide fd ceiling
fs.file-max = 2097152

# Needed for fork-based RDB/AOF rewrite under memory pressure
vm.overcommit_memory = 1

# Lower swap eagerness (swap = latency disaster for Redis)
vm.swappiness = 1

# Load generator / client machine only: more source ports
net.ipv4.ip_local_port_range = 1024 65535
net.ipv4.tcp_tw_reuse = 1
```

Disable transparent huge pages (causes latency spikes during fork/copy-on-write)
```
echo never > /sys/kernel/mm/transparent_hugepage/enabled
echo never > /sys/kernel/mm/transparent_hugepage/defrag
```

### 2.3 Layer 3: redis.conf
```
bind 0.0.0.0              # or the private interface; always pair with a password/ACL + firewall
protected-mode yes
requirepass change-me
port 6379

# --- connections ---
maxclients 50000
tcp-backlog 65535         # capped by net.core.somaxconn
timeout 300               # drop idle clients after 5 min
tcp-keepalive 60

# --- threads (Redis 6/7; needs 4+ real cores to help) ---
io-threads 4
io-threads-do-reads yes

# --- memory ---
maxmemory 4gb
maxmemory-policy allkeys-lru   # cache. Use noeviction for primary data

# --- persistence: choose deliberately ---
save ""                   # pure cache. For durable data use: appendonly yes + appendfsync everysec
appendonly no

# --- protect the server from slow clients ---
client-output-buffer-limit normal 0 0 0
client-output-buffer-limit pubsub 32mb 8mb 60

# --- observability ---
slowlog-log-slower-than 10000   # 10 ms
slowlog-max-len 256
latency-monitor-threshold 50
```

**Notes**
* io-threads offload socket read/write only. Command execution stays single-threaded. Leave at 1 (default) on machines with fewer than 4 cores. Redis 8 reworked I/O threading, so check the docs for your version.
* Persistence is a trade-off, not a tuning knob: save / appendonly cost CPU, disk I/O and fork latency. Decide based on whether Redis is a cache or a database.
* Avoid KEYS *, big SMEMBERS/HGETALL, and long Lua scripts at this scale: one slow command stalls all 50k clients.