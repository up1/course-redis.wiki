# Real use cases with Redis


Use case | Redis feature | Key
-- | -- | --
Fast product page | Cache-aside hash with TTL | `product:1001`
Logged-in state across app servers | Session string with expiry | `session:<id>`
Stop bots hammering checkout | Rate limit counter | `rl:<user>:<window>`
Never oversell | Atomic Lua reserve | `product:1001 stock`

## 1. Product cache (cache-aside: app loads from DB on miss, then writes here
* [Hash](https://redis.io/docs/latest/develop/data-types/hashes/)
```
redis-cli -p 6379 

FLUSHALL
HSET product:1001 name "Sneaker X" price 2990 stock 5
EXPIRE product:1001 300
HGETALL product:1001
TTL product:1001
```

## 2. Session shared by all app servers
```
redis-cli -p 6379 

FLUSHALL
SET session:abc123 '{"uid":42}' EX 1800
GET session:abc123
```

## 3. Rate limit: max 5 requests per user per 10-second window

File `demo_rate_limit.sh`
```
redis-cli -p 6379 FLUSHALL

for i in 1 2 3 4 5 6 7; do
  key=rl:user42:$(( $(date +%s) / 10 ))
  n=$(redis-cli -p 6379 INCR $key)
  [ "$n" = 1 ] && redis-cli -p 6379 EXPIRE $key 10 >/dev/null
  [ "$n" -gt 5 ] && echo "req $i: BLOCKED" || echo "req $i: ok"
done
# Result: requests 1-5 ok, 6-7 BLOCKED
```

## 4. Leaderboard of top buyers
* [Sorted Set](https://redis.io/docs/latest/develop/data-types/sorted-sets/)
```
redis-cli -p 6379 

FLUSHALL

ZADD sales:today 3 alice 7 bob 5 carol
ZINCRBY sales:today 5 alice        # alice is now 8
ZREVRANGE sales:today 0 2 WITHSCORES   # alice 8, bob 7, carol 5
ZREVRANK sales:today carol         # 2 (zero-based rank)
```

## 5. Overselling with stock=5

File `reserve.lua`
```
local stock = tonumber(redis.call('HGET', KEYS[1], 'stock'))
if stock and stock >= tonumber(ARGV[1]) then
  redis.call('HINCRBY', KEYS[1], 'stock', -tonumber(ARGV[1]))
  return 1
end
return 0
```

Check data
```
redis-cli -p 6379 FLUSHALL

redis-cli -p 6379 HSET product:1001 name "Sneaker X" price 2990 stock 5

for u in 1 2 3 4 5 6 7; do echo -n "buyer $u -> "; redis-cli -p 6379 --eval reserve.lua product:1001 , 1; done

redis-cli -p 6379 HGET product:1001 stock
```

## Inspect what you built
```
DBSIZE
redis-cli -p 6379 --scan --pattern 'product:*'
MEMORY USAGE product:1001
