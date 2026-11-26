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
