# Basic of Redis CLI

## 1. Working with `redis-cli`
```
redis-cli                      # interactive, default localhost:6379
redis-cli -h 10.0.0.5 -p 6379 -a 'secret'   # remote + password (use ACLs in real life)
redis-cli -p 6379 PING         # one-shot command, expect PONG
```