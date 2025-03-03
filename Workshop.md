# Workshop
* Data types
* [Job queue with Redis](https://github.com/up1/demo-node-queue)

## Tools
* [Redis stack](https://redis.io/download/)
* [Redis insight](https://redis.io/insight/)

## Install Redis with Docker
* [Docker image](https://hub.docker.com/r/redis/redis-stack)
```
$docker container run -d --name redis -p 6379:6379 -p 8001:8001 redis/redis-stack

CONTAINER ID   IMAGE               COMMAND            CREATED              STATUS              PORTS                                            NAMES
7de5d63626a3   redis/redis-stack   "/entrypoint.sh"   About a minute ago   Up About a minute   0.0.0.0:6379->6379/tcp, 0.0.0.0:8001->8001/tcp   redis
```
## Access to redis from CLI
```
$docker container exec -it redis bash
$redis-cli
$keys *
```

List of commands
* ping
* set <key> <value>
* get <key>
* del <key>
* keys <key>
* flushdb or flushall


## Access to redis from web browser
* http://localhost:8001
