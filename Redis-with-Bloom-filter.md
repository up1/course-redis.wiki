# Redis with [Bloom filter](https://redis.io/docs/latest/develop/data-types/probabilistic/bloom-filter/)

## What is Redis Bloom filter ?
```
Redis Bloom filter is a space-efficient, probabilistic data structure
and the RedisBloom module) used to quickly test whether an item is a member of a set
```

## Important Considerations
* **False Positives**: Remember, Bloom filters can have false positives ( BF.EXISTS returns true for an item never added) 
  - but `never false negatives` (if BF.EXISTS returns false, the item is definitely not there)
* **Error Rate and Capacity**: Carefully choose these parameters when creating the filter. 
  - A lower error rate and larger capacity will consume more memory in Redis
* **No Deletion**: Standard Bloom filters do not support deleting items. 
  - If you need deletion, you might look into Counting Bloom filters

## Common Use Cases
* Cache penetration protection. Block requests for non-existent IDs before they hit your database.
* Username & email checks. Instantly verify if a username is already taken during sign-up.
* Deduplication. Prevent web crawlers from visiting the same URL twice or block duplicate ad impressions.
* Fraud detection. Quickly flag known malicious IPs, blocked credit cards, or blacklisted URLs

## Essential Redis Commands

Command | Syntax | Description
-- | -- | --
BF.RESERVE | BF.RESERVE key error_rate capacity | Creates a custom filter with a specific false-positive rate (e.g., 0.01 for 1%) and expected item count.
BF.ADD | BF.ADD key item | Adds a single item to the filter (creates the filter automatically with defaults if it doesn't exist).
BF.MADD | BF.MADD key item1 item2 ... | Adds multiple items at once.
BF.EXISTS | BF.EXISTS key item | Returns 1 if the item probably exists, or 0 if it definitely does not.
BF.MEXISTS | BF.MEXISTS key item1 item2 ... | Checks multiple items at once.
BF.INFO | BF.INFO key | Returns capacity, size, number of filters, and items inserted.



## Example :: Username is existed in system

### 1. Standard String Key-Value (1 Key Per User)
```
# 1. User registers "alice": store key (can optionally store user_id as value)
SET user:taken:alice "usr_9821"
# -> OK

# 2. New user checks if "bob" is available
EXISTS user:taken:bob
# -> (integer) 0  (100% available)

# 3. New user checks if "alice" is available
EXISTS user:taken:alice
# -> (integer) 1  (100% taken — no DB check needed)

# 4. User deletes account: free up the username (not possible in Bloom filters)
DEL user:taken:alice
# -> (integer) 1

# 5. Check memory footprint of just ONE key
MEMORY USAGE user:taken:alice
# -> (integer) 72  (48 bytes × 1,000,000 users = ~48 MB+)
```

### 2. Redis Bloom Filter (1 Key Total)

```
# 1. Create a filter expecting 10,000 items with a 0.1% false-positive rate
BF.RESERVE users:taken 0.001 10000

# 2. Add usernames
BF.MADD users:taken "alice" "bob" "charlie"

# 3. Check existence
BF.EXISTS users:taken "alice"   # Returns 1 (probably exists)
BF.EXISTS users:taken "david"   # Returns 0 (definitely does not exist)

# 4. Check memory footprint
MEMORY USAGE users:taken
```

## String Key-Value Bulk Load
Create file `load_strings.sh`

```
#!/usr/bin/env bash
set -euo pipefail

REDIS_HOST="127.0.0.1"
REDIS_PORT="6379"
PREFIX="user:taken:"
TOTAL=100000
BATCH=1000

# 1. Generate 100,000 key-value pairs, chunk by 1,000, and pipe into Redis
seq 1 "$TOTAL" | awk -v prefix="$PREFIX" -v batch="$BATCH" '
  {
    line = line " " prefix "user_" $1 " 1"
    if (NR % batch == 0) {
      print "MSET" line
      line = ""
    }
  }
  END {
    if (line != "") print "MSET" line
  }
' | redis-cli -h "$REDIS_HOST" -p "$REDIS_PORT" --pipe
```

Run
```
sh load_strings.sh
```

Check total memory used across Redis
```
redis-cli INFO memory | grep "used_memory_human"
redis-cli --memkeys
```

## Bloom Filter Bulk Load

Create file `load_bloom.sh`
```
#!/usr/bin/env bash
set -euo pipefail

REDIS_HOST="127.0.0.1"
REDIS_PORT="6379"
KEY="users:bloom"
TOTAL=100000
BATCH=1000

# 1. Reserve capacity first (0.1% error rate for 100,000 items)
redis-cli -h "$REDIS_HOST" -p "$REDIS_PORT" BF.RESERVE "$KEY" 0.001 "$TOTAL"

# 2. Generate 100,000 users, chunk by 1,000 with awk, and pipe into Redis
seq 1 "$TOTAL" | awk -v key="$KEY" -v batch="$BATCH" '
  {
    line = line " user_" $1
    if (NR % batch == 0) {
      print "BF.MADD " key line
      line = ""
    }
  }
  END {
    if (line != "") print "BF.MADD " key line
  }
' | redis-cli -h "$REDIS_HOST" -p "$REDIS_PORT" --pipe
```

Run
```
redis-cli flushall
sh load_bloom.sh
```

Check total memory used across Redis
```
redis-cli INFO memory | grep "used_memory_human"
redis-cli BF.INFO users:bloom
redis-cli MEMORY USAGE users:bloom

redis-cli --memkeys
```

## Performance & Memory Comparison (100,000 Users)


Metric | Bloom Filter (BF.MADD) | String Key-Value (MSET)
-- | -- | --
Load Time (Pipelined) | ~0.1 – 0.3 seconds | ~0.2 – 0.5 seconds
Network Round-Trips | 1 (via pipeline) | 1 (via pipeline)
Total Memory Used | ~180 KB | ~7.5 MB – 10 MB
Keys Created | 1 | 100,000



