# Redis on Docker

## Install redis (standalone mode)
```
docker container run -d -p 6379:6379 redis

docker container ps
```

## Redis CLI
```
redis-cli -v
```

## Connect to Redis server
```
redis-cli -p 6379
```