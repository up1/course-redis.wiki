# Redis with [Bloom filter](https://redis.io/docs/latest/develop/data-types/probabilistic/bloom-filter/)

## What is Redis Bloom filter ?
```
Redis Bloom filter is a space-efficient, probabilistic data structure
and the RedisBloom module) used to quickly test whether an item is a member of a set
```

## Important Considerations
* False Positives: Remember, Bloom filters can have false positives ( BF.EXISTS returns true for an item never added) 
  - but `never false negatives` (if BF.EXISTS returns false, the item is definitely not there)
* Error Rate and Capacity: Carefully choose these parameters when creating the filter. 
  - A lower error rate and larger capacity will consume more memory in Redis
* No Deletion: Standard Bloom filters do not support deleting items. 
  - If you need deletion, you might look into Counting Bloom filters

## Common Use Cases
* Cache penetration protection. Block requests for non-existent IDs before they hit your database.
* Username & email checks. Instantly verify if a username is already taken during sign-up.
* Deduplication. Prevent web crawlers from visiting the same URL twice or block duplicate ad impressions.
* Fraud detection. Quickly flag known malicious IPs, blocked credit cards, or blacklisted URLs