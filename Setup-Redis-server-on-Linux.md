# Setup Redis server on [Linux](https://redis.io/docs/latest/operate/oss_and_stack/install/archive/install-redis/install-redis-on-linux/)
* Standalone
* Master-Replica

## 1. Standalone

**Install**
```
sudo apt-get install lsb-release curl gpg
curl -fsSL https://packages.redis.io/gpg | sudo gpg --dearmor -o /usr/share/keyrings/redis-archive-keyring.gpg
sudo chmod 644 /usr/share/keyrings/redis-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/redis-archive-keyring.gpg] https://packages.redis.io/deb $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/redis.list
sudo apt-get update
sudo apt-get install redis

redis-server --version
```

**Enable and restart redis service**
* Config file `/etc/redis/redis.conf`
```
sudo systemctl enable redis-server
sudo systemctl start redis-server
sudo systemctl status redis-server
```

Example of `redis.conf`
```
bind 127.0.0.1 -::1          # add the server's private IP if remote clients need access
port 6379
protected-mode yes
requirepass StrongPassword123

supervised systemd
daemonize no
dir /var/lib/redis

# Persistence
appendonly yes
appendfsync everysec
save 900 1
save 300 10
save 60 10000

# Memory
maxmemory 1gb
maxmemory-policy allkeys-lru   # use noeviction if Redis is a primary datastore

# Logging
logfile /var/log/redis/redis-server.log
```

**OS tuning (recommended)**
```
echo 'vm.overcommit_memory = 1' | sudo tee -a /etc/sysctl.conf
echo 'net.core.somaxconn = 1024' | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
echo never | sudo tee /sys/kernel/mm/transparent_hugepage/enabled   # persist via rc.local or a systemd unit
```

## 2. Master-replica (1 master, 2 replicas) in same server

Instance | Port | Config | Data dir
-- | -- | -- | --
master | 6379 | /etc/redis/redis-6379.conf | /var/lib/redis/6379
replica1 | 6380 | /etc/redis/redis-6380.conf | /var/lib/redis/6380
replica2 | 6381 | /etc/redis/redis-6381.conf | /var/lib/redis/6381

**2.1 Stop the default service**
```
sudo systemctl disable --now redis-server

redis-cli
```
**2.2 Create the directories**

```
for p in 6379 6380 6381; do
  sudo mkdir -p /var/lib/redis/$p
  sudo chown redis:redis /var/lib/redis/$p
done

sudo mkdir -p /var/log/redis && sudo chown redis:redis /var/log/redis
```

**2.3 Config files Master: `/etc/redis/redis-6379.conf`**
```
bind 127.0.0.1
port 6379
protected-mode yes
requirepass StrongPassword123
masterauth StrongPassword123

dir /var/lib/redis/6379
pidfile /run/redis/redis-6379.pid
logfile /var/log/redis/redis-6379.log
dbfilename dump.rdb

appendonly yes
appendfilename "appendonly.aof"
maxmemory 512mb
maxmemory-policy allkeys-lru
```





