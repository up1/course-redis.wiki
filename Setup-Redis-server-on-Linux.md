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

Install redis-cli
```
sudo apt install redis-tools -y

redis-cli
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

**2.4 Replicas: same file, with the port, paths and replicaof changed**

Generate both from the master file
```
for p in 6380 6381; do
  sudo sed "s/6379/$p/g" /etc/redis/redis-6379.conf | sudo tee /etc/redis/redis-$p.conf >/dev/null
  printf 'replicaof 127.0.0.1 6379\nreplica-read-only yes\n' | sudo tee -a /etc/redis/redis-$p.conf >/dev/null
done


sudo chown redis:redis /etc/redis/redis-6380.conf
sudo chown redis:redis /etc/redis/redis-6381.conf

sudo chmod 640 /etc/redis/redis-6380.conf
sudo chmod 640 /etc/redis/redis-6381.conf
```

**2.5 Create systemd template unit**
* Create file `/etc/systemd/system/redis@.service`

```
[Unit]
Description=Redis instance on port %i
After=network.target

[Service]
User=redis
Group=redis
ExecStart=/usr/bin/redis-server /etc/redis/redis-%i.conf --supervised systemd --daemonize no
Restart=always
LimitNOFILE=65535
RuntimeDirectory=redis
RuntimeDirectoryMode=2755

[Install]
WantedBy=multi-user.target
```

**2.6 Start, master first**
```
sudo systemctl daemon-reload

# Master
sudo systemctl enable --now redis@6379

# Replicas
sudo systemctl enable --now redis@6380 redis@6381

# Status of servers
systemctl status redis@6379 redis@6380 redis@6381 --no-pager
```

**2.7 Verify**
```
# role:master, connected_slaves:2
redis-cli -p 6379 -a StrongPassword123 info replication

# role:slave, master_link_status:up
redis-cli -p 6380 -a StrongPassword123 info replication
redis-cli -p 6381 -a StrongPassword123 info replication
```

Testing with data
```
# Set data on master
redis-cli -p 6379 -a StrongPassword123 set test hello

# Get data on master and slave
redis-cli -p 6379 -a StrongPassword123 get test
redis-cli -p 6380 -a StrongPassword123 get test    # hello
redis-cli -p 6381 -a StrongPassword123 get test    # hello

redis-cli -p 6380 -a StrongPassword123 set x 1     # READONLY error, as expected
```

## Uninstall all !!

Stop and disable all instances
```
sudo systemctl disable --now redis@6379 redis@6380 redis@6381
sudo systemctl disable --now redis-server 2>/dev/null
```

Remove the custom systemd unit
```
sudo rm -f /etc/systemd/system/redis@.service
sudo rm -rf /etc/systemd/system/redis-server.service.d   # only if you made an override earlier

sudo systemctl daemon-reload
sudo systemctl reset-failed
```

Uninstall the package
```
sudo apt purge -y redis-server redis-tools redis
sudo apt autoremove -y
```

Delete configs, data and logs
```
sudo rm -rf /etc/redis /var/lib/redis /var/log/redis /run/redis
```

Remove the user and OS tuning (optional)
```
sudo userdel -r redis 2>/dev/null
sudo groupdel redis 2>/dev/null
```


