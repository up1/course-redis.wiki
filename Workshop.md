# Workshop
* Data types
* [Job queue with Redis](https://github.com/up1/demo-node-queue)

## Tools
* [Redis stack](https://redis.io/download/)
* [Redis insight](https://redis.io/insight/)

**Install Redis with Docker**
* [Docker image](https://hub.docker.com/r/redis/redis-stack)
```
$docker container run -d --name redis -p 6379:6379 -p 8001:8001 redis/redis-stack

CONTAINER ID   IMAGE               COMMAND            CREATED              STATUS              PORTS                                            NAMES
7de5d63626a3   redis/redis-stack   "/entrypoint.sh"   About a minute ago   Up About a minute   0.0.0.0:6379->6379/tcp, 0.0.0.0:8001->8001/tcp   redis
```

**Access to redis from CLI**
```
$docker container exec -it redis bash
$redis-cli
$keys *
```

**List of commands**
* ping
* set
* get
* del
* keys
* flushdb or flushall


**Access to redis from web browser**
* http://localhost:8001

## Data types workshop

### String and [JSON](https://redis.io/docs/latest/develop/data-types/json/)
```
SET key1 1

// Expire in 5 seconds
SET key2 2 EX 5

GET key1
GET key2
```

### [Hash](https://redis.io/docs/latest/develop/data-types/hashes/)
* Structured data

Product detail
```
// Add new products
HSET product:1 name product01 price 100
HSET product:2 name product02 price 200
HSET product:3 name product03 price 300

// Add new products with expire time ( 5 second)
HSET product:4 name product04 price 400
HEXPIRE product:4 5 FIELDS 2 name price
HGETALL product:4

// Get data by key and field
HGET product:1 name
HGET product:1 price

// Get data by key and all fields
HGETALL product:1

// Add view count of product
HINCRBY product:1 view_count 1
HGETALL product:1
```

### [List](https://redis.io/docs/latest/develop/data-types/lists/)
* Stack and queue

**List of products**
* Add product at left or right side
  * RPUSH
  * LPUSH

```
// Delete all keys
FLUSHALL

// Add new products
HSET product:1 name product01 price 100
HSET product:2 name product02 price 200

// Add products to list
RPUSH product:list product:1
RPUSH product:list product:2
RPUSH product:list product:2

// Get all elements in list
LRANGE product:list 0 -1

// Remove element in list
LREM product:list 0 product:1
LREM product:list 0 product:2

```

**Workshop with queue and stack**
* Queue = First in First out
* Stack = First in Last out


### [Set](https://redis.io/docs/latest/develop/data-types/sets/)
* Unique keys in list/collection
* Use for
  * Track unique item
  * Represent relationship
  * Set operations => Union, intersection, difference

```
// Delete all keys
FLUSHALL

// Add new products
HSET product:1 name product01 price 100
HSET product:2 name product02 price 200

// Add product to SET
SADD product:set product:1
SADD product:set product:1
SADD product:set product:2

// Get allmembers in SET
SMEMBERS product:set

// Remove
SREM product:set product:1

// Random remove
SPOP product:set
```

### [Sorted Set](https://redis.io/docs/latest/develop/data-types/sorted-sets/)
* a collection of unique strings (members) ordered by an associated score
* used for
  * [Leaderboard](https://redis.io/solutions/leaderboards/)
  * [How can I sort a leaderboard on multiple fields?](https://redis.io/kb/doc/1p7wk5is89/how-can-i-sort-a-leaderboard-on-multiple-fields)
  * Rate limiter
  

**List of hot products (by view count)**
```
// Delete all keys
FLUSHALL

// Add new products
HSET product:1 name product01 price 100
HSET product:2 name product02 price 200
HSET product:3 name product03 price 300

// Add products by page view
ZADD product:viewcount 1 product:1
ZADD product:viewcount 10 product:2
ZADD product:viewcount 5 product:3

// Top 10 products by page view (score high to low)
ZREVRANGE product:viewcount 0 9

// Increase score
ZINCRBY product:viewcount 10 product:3

// All (score low to high)
ZRANGE product:viewcount 0 -1

// Remove by member
ZREM product:viewcount product:1

```

## [Bloom filter](https://redis.io/docs/latest/develop/data-types/probabilistic/bloom-filter/)
* a probabilistic data structure that checks for presence of an item in a set
* reduce memory usages

**Check username in system**
* 1M users

With simple solution
```
// Delete all keys
FLUSHALL

// Add a million of users
$go run main.go | redis-cli -p 6379 --pipe


// Count all keys (db0:keys=1000000)
INFO keyspace
DBSIZE
EVAL "return #redis.call('keys', 'userId:*')" 0


// Memory usage (79.01M)
INFO memory


// Check data in redis
GET userId:45
```


With Bloom filter
```
// Delete all keys
FLUSHALL

// Create bloom filter
BF.RESERVE users 0.001 1000000

// Add user
BF.ADD users "user01"

// Check
BF.EXISTS users "user01"

// Memory usage (4.32M)
INFO memory
```



