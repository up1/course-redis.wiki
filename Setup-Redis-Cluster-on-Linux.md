# Setup Redis Cluster on Linux

## Goal
* build a 6-node cluster (3 masters + 3 replicas, one replica each) on a single Linux server
* test sharding and failover

Node | Port | Bus port | Expected role
-- | -- | -- | --
1 | 7000 | 17000 | master
2 | 7001 | 17001 | master
3 | 7002 | 17002 | master
4 | 7003 | 17003 | replica
5 | 7004 | 17004 | replica
6 | 7005 | 17005 | replica

## 1. Install, check and disable service
```
sudo apt-get install lsb-release curl gpg
curl -fsSL https://packages.redis.io/gpg | sudo gpg --dearmor -o /usr/share/keyrings/redis-archive-keyring.gpg
sudo chmod 644 /usr/share/keyrings/redis-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/redis-archive-keyring.gpg] https://packages.redis.io/deb $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/redis.list
sudo apt-get update
sudo apt-get install redis


sudo systemctl disable --now redis-server
redis-server --version

redis-cli
```

## 2. Create the 6 node configs

Create folder to keep config files
```
sudo mkdir -p /var/log/redis
```

Create config files
```
for p in 7000 7001 7002 7003 7004 7005; do
  sudo mkdir -p /var/lib/redis/$p
  sudo tee /etc/redis/redis-$p.conf >/dev/null <<EOF
bind 127.0.0.1
port $p
protected-mode yes
requirepass StrongPassword123
masterauth StrongPassword123

dir /var/lib/redis/$p
pidfile /run/redis/redis-$p.pid
logfile /var/log/redis/redis-$p.log

appendonly yes

cluster-enabled yes
cluster-config-file nodes-$p.conf
cluster-node-timeout 5000
cluster-require-full-coverage yes
EOF
done
```

Change permission
```
sudo ls -la /var/lib/redis
sudo chown -R redis:redis /var/lib/redis /var/log/redis /etc/redis/redis-700*.conf
```

**Cluster settings**
* cluster-enabled yes turns on cluster mode
* cluster-config-file is generated and managed by Redis, so never edit it by hand
* cluster-node-timeout 5000 means a node is considered failing after 5 seconds without a response

