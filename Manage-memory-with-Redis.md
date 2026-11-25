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

Check starting config
```
docker exec redis-lab redis-cli config get maxmemory          # 20971520  (20 MB)
docker exec redis-lab redis-cli config get maxmemory-policy   # noeviction
```

Watch live memory usages
```
watch -n1 "docker exec redis-lab redis-cli info memory | grep -E 'used_memory_human|maxmemory_human|maxmemory_policy'"
```

## 4. Generate problem !!

File `demo.sh`
```
#!/usr/bin/env bash
# Usage: ./demo.sh <prefix> <count> [value_bytes]
# Writes <count> keys of ~value_bytes (default 1024) via redis-cli --pipe.
# Prints only the summary ("errors: N, replies: M"); N = rejected writes.
set -euo pipefail
PREFIX="${1:?prefix}"; COUNT="${2:?count}"; SIZE="${3:-1024}"
CONTAINER="${CONTAINER:-redis-lab}"
VAL=$(head -c "$SIZE" /dev/zero | tr '\0' 'x')
for i in $(seq 1 "$COUNT"); do echo "SET ${PREFIX}:${i} ${VAL}"; done \
  | docker exec -i "$CONTAINER" redis-cli --pipe 2>&1 \
  | grep -v '^OOM command not allowed' || true
```

Run
```
./demo.sh key 30000
```

Check redis
```
# 1. Memory is pinned at the limit
docker exec redis-lab redis-cli info memory | grep -E 'used_memory_human|maxmemory_human'

#   used_memory_human:20.04M   maxmemory_human:20.00M

# 2. READ still works
docker exec redis-lab redis-cli get key:1

# 3. WRITE fails
docker exec redis-lab redis-cli set newkey hello
#   (error) OOM command not allowed when used memory > 'maxmemory' !!

# 4. DELETE still works (it frees memory, so Redis allows it)
docker exec redis-lab redis-cli del key:1                    

# 5. Nothing was evicted
docker exec redis-lab redis-cli info stats | grep evicted_keys # evicted_keys:0
```

## 5. Fix without restart redis
* config maxmemory-policy=allkeys-lru
```
docker exec redis-lab redis-cli config set maxmemory-policy allkeys-lru

# Try to write a new key
docker exec redis-lab redis-cli set newkey hello 
```

Load again !!
```
./demo.sh key 30000
```

Check redis again
```
docker exec redis-lab redis-cli info stats  | grep evicted_keys
docker exec redis-lab redis-cli info memory | grep used_memory_human
docker exec redis-lab redis-cli dbsize
docker exec redis-lab redis-cli get key:2
docker exec redis-lab redis-cli get new:30000 
```