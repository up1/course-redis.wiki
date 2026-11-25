# Redis provides 16 logical databases
* 0-15

## Useful Database Commands & Limits
* Check active keys across databases
  - Run `INFO keyspace` to see which database indices currently hold keys.
* Count keys in the current database
  - Run `DBSIZE`
* Clear a single database
  - Run `FLUSHDB` (avoid FLUSHALL, which wipes every database from 0 to 15
* Increase the limit
  - If you need database index 16 or higher, update the databases directive in `redis.conf` 
    - (for example, `databases 32`) and restart the Redis server.
* Cluster limitation
  * Redis Cluster only supports database 0
  * running SELECT or -n with any other number will return an error

## 1. Connect directly from the terminal
```
# Open interactive prompt on database 2
redis-cli -n 2

# Run a single command on database 5
redis-cli -n 5 GET my_key
```

## 2. Switch inside an active redis-cli session
```
redis-cli

127.0.0.1:6379> SELECT 3
OK
127.0.0.1:6379[3]> 
```

## 3. Connect via URI
```
redis-cli -u redis://localhost:6379/4
```