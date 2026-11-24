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
HSET product:1001 name "Sneaker X" price 2990 stock 5
EXPIRE product:1001 300
HGETALL product:1001
TTL product:1001
```

