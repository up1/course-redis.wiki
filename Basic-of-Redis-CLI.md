# Basic of Redis CLI

## 1. Working with `redis-cli`
```
redis-cli                      # interactive, default localhost:6379
redis-cli -h 10.0.0.5 -p 6379 -a 'secret'   # remote + password (use ACLs in real life)
redis-cli -p 6379 PING         # one-shot command, expect PONG
```

## 2. Data types you will use constantly
```
# Strings / counters
SET greeting "hello"
GET greeting
SET token:abc "x" EX 60      # expires in 60 s
INCR visits                    # atomic counter
TTL token:abc                  # seconds left (-1 no expiry, -2 gone)

# Hashes (an object)
HSET user:42 name "Ann" plan "pro"
HGET user:42 name
HGETALL user:42

# Lists (queue)
LPUSH jobs "resize:1" "resize:2"
RPOP jobs
LLEN jobs

# Sets
SADD tags:post1 redis linux
SMEMBERS tags:post1
SISMEMBER tags:post1 redis

# Sorted sets (leaderboards)
ZADD scores 100 ann 250 bob
ZREVRANGE scores 0 9 WITHSCORES

# Housekeeping
EXISTS user:42
DEL greeting                   # or UNLINK for big keys (non-blocking)
TYPE user:42
```

## 3. Operations and troubleshooting
```
redis-cli INFO server | head           # version, uptime
redis-cli INFO clients                 # connected_clients, blocked_clients
redis-cli INFO memory | grep used_memory_human
redis-cli INFO stats | grep -E 'rejected_connections|instantaneous_ops'
redis-cli CLIENT LIST | head           # who is connected, idle time, last cmd
redis-cli SLOWLOG GET 5                # slowest recent commands
redis-cli --scan --pattern 'user:*'    # SAFE iteration. Never use KEYS in production
redis-cli MEMORY USAGE user:42         # bytes for one key
redis-cli --bigkeys                    # sample for oversized keys
redis-cli --latency                    # live round-trip latency (Ctrl-C to stop)
redis-cli --latency-history -i 5       # latency sampled every 5 s
redis-cli CONFIG GET maxclients
redis-cli CONFIG SET timeout 300       # change live; persist in redis.conf too
redis-cli MONITOR                      # prints every command. Debug only, it slows the server
```