# Real use cases with Redis


Use case | Redis feature | Key
-- | -- | --
Fast product page | Cache-aside hash with TTL | `product:1001`
Logged-in state across app servers | Session string with expiry | `session:<id>`
Stop bots hammering checkout | Rate limit counter | `rl:<user>:<window>`
Never oversell | Atomic Lua reserve | `product:1001 stock`

