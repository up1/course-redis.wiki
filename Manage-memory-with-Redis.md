# Manage memory with Redis
* [Database memory limits](https://redis.io/docs/latest/operate/rs/databases/memory-performance/memory-limit/)
  * default value of `maxmemory`=0 (unlimit)
* [Eviction policy](https://redis.io/docs/latest/operate/rs/databases/memory-performance/eviction-policy/)
  * maxmemory-policy

## 1. Project structure
```
redis-workshop/
├── docker-compose.yml     # redis:7.4, mem_limit 64m
├── conf/redis.conf        # maxmemory 20mb + noeviction (the "broken" start state)
└── scripts/fill.sh        # bulk-write helper
```

## 2. Redis configuration

File `conf/redis.conf`
```
# Workshop redis.conf  (starts in the "broken" state on purpose)
bind 0.0.0.0
# lab only! never disable protected-mode like this in production
protected-mode no
port 6379

# --- Memory ---------------------------------------------------------------
maxmemory 20mb
# noeviction = never delete keys; when full, reject writes with OOM error.
maxmemory-policy noeviction

# Used by LRU/LFU/TTL algorithms: sample N keys per eviction (5 = default,
# 10 = closer to true LRU, more CPU).
maxmemory-samples 5

# --- Persistence off for the lab (pure cache behaviour) ---
save ""
appendonly no
```

## 3. Working with docker compose

File `docker-compose.yml`
```
services:
  redis:
    image: redis:8.12
    container_name: redis-lab
    command: ["redis-server", "/usr/local/etc/redis/redis.conf"]
    ports:
      - "6379:6379"
    volumes:
      - ./conf/redis.conf:/usr/local/etc/redis/redis.conf
    # Container hard limit. Keep it ABOVE maxmemory (see README, "Sizing").
    # If Redis exceeds this, the kernel OOM-killer kills the container (bad).
    # If Redis hits maxmemory first, Redis handles it gracefully (good).
    mem_limit: 64m
```

Start redis server
```
docker compose up -d
docker exec redis-lab redis-cli ping 
```