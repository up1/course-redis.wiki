# Setup [Redis Cluster](https://redis.io/docs/latest/operate/oss_and_stack/management/scaling/) on Linux

## Goal
* build a 6-node cluster (3 masters + 3 replicas, one replica each) on a single Linux server
* test sharding and failover

Node | Port | Bus port | Expected role
-- | -- | -- | --
1 | 7000 | 17000 | master
2 | 7001 | 17001 | master
3 | 7002 | 17002 | master
4 | 7003 | 17003 | replica/follower
5 | 7004 | 17004 | replica/follower
6 | 7005 | 17005 | replica/follower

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
sudo mkdir -p  /etc/redis/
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
cluster-bus-port-protected-mode no
EOF
done
```

Change permission
```
sudo ls -la /var/lib/redis

sudo chown -R redis:redis /var/lib/redis /var/log/redis
sudo chown redis:redis /etc/redis/redis-7000.conf
sudo chown redis:redis /etc/redis/redis-7001.conf
sudo chown redis:redis /etc/redis/redis-7002.conf
sudo chown redis:redis /etc/redis/redis-7003.conf
sudo chown redis:redis /etc/redis/redis-7004.conf
sudo chown redis:redis /etc/redis/redis-7005.conf

sudo ls -la /etc/redis/
```

**Cluster settings**
* cluster-enabled yes turns on cluster mode
* cluster-config-file is generated and managed by Redis, so never edit it by hand
* cluster-node-timeout 5000 means a node is considered failing after 5 seconds without a response

## 3. Start services

Create systemd template: `/etc/systemd/system/redis-cluster@.service`
```
[Unit]
Description=Redis cluster node %i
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

Start all
```
sudo systemctl daemon-reload

for p in 7000 7001 7002 7003 7004 7005; do sudo systemctl enable --now redis-cluster@$p; done


sudo systemctl status redis-cluster@7000
sudo systemctl status redis-cluster@7001
sudo systemctl status redis-cluster@7002
sudo systemctl status redis-cluster@7003
sudo systemctl status redis-cluster@7004
sudo systemctl status redis-cluster@7005

# expect 7000-7005 and 17000-17005
ss -tlnp   
```

## 4. Create cluster with `--cluster-replicas 1`
```
redis-cli -a StrongPassword123 --cluster create \
  127.0.0.1:7000 127.0.0.1:7001 127.0.0.1:7002 \
  127.0.0.1:7003 127.0.0.1:7004 127.0.0.1:7005 \
  --cluster-replicas 1
```

Check cluster
```
redis-cli -p 7000 -a StrongPassword123 cluster info | head -8     # cluster_state:ok
redis-cli -p 7000 -a StrongPassword123 cluster nodes              # who is master/replica, slot ranges
redis-cli -a StrongPassword123 --cluster check 127.0.0.1:7000
```

## 5. Add data with sharding and hash slots
```
redis-cli -p 7000 -a StrongPassword123 set foo bar

redis-cli -c -p 7000 -a StrongPassword123
> set foo bar          # -> Redirected to slot [12182] located at 127.0.0.1:7002
> set hello world
> cluster keyslot foo  # 12182
```

## 6. Failover test
```
# 1. Find a master
redis-cli -p 7000 -a StrongPassword123 cluster nodes | grep master

# 2. Kill it (assume 7000 is a master)
sudo systemctl stop redis-cluster@7000

# 3. Wait about 5-10 seconds, then look again
redis-cli -p 7001 -a StrongPassword123 cluster nodes
```

Get data
```
redis-cli -c -p 7001 -a StrongPassword123 get foo
```

Start 7000
```
sudo systemctl start redis-cluster@7000
redis-cli -p 7001 -a StrongPassword123 cluster nodes   # 7000 is now a replica of the new master
```

## 7. Add nodes and reshard
```
# Create two new nodes on 7006 and 7007
redis-cli -a StrongPassword123 --cluster add-node 127.0.0.1:7006 127.0.0.1:7000
redis-cli -a StrongPassword123 --cluster add-node 127.0.0.1:7007 127.0.0.1:7000 --cluster-slave
redis-cli -a StrongPassword123 --cluster reshard 127.0.0.1:7000    # move e.g. 4096 slots to the new master
redis-cli -a StrongPassword123 --cluster rebalance 127.0.0.1:7000
```

## Delete all
```
for p in 7000 7001 7002 7003 7004 7005; do sudo systemctl disable --now redis-cluster@$p; done

sudo rm -rf /var/lib/redis/700* /etc/redis/redis-700*.conf /var/log/redis/redis-700*.log
sudo rm /etc/systemd/system/redis-cluster@.service && sudo systemctl daemon-reload
```
