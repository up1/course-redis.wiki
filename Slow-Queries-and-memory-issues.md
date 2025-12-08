# Slow Queries and memory issues

## 1. Detecting Slow Queries

### Redis Slow Log
* Redis provides a built-in `SLOWLOG` feature that logs commands exceeding a defined execution time threshold
* Configure `slowlog-log-slower-than` (in microseconds) in your `redis.conf` to set this threshold
* Use `SLOWLOG GET <count>` to retrieve recent slow log entries
* Use `SLOWLOG RESET` to clear the slow log

### Latency Monitoring
* LATENCY LATEST shows the latest latency spikes for various events
* LATENCY HISTORY <event> provides a historical view of latency for a specific event

## 2. Detecting Memory Issues

### Redis `INFO` memory
* The INFO memory command provides detailed information about Redis's memory usage, including used_memory, used_memory_rss, mem_fragmentation_ratio, and maxmemory settings
* A high `mem_fragmentation_ratio` indicates memory fragmentation, which can lead to inefficient memory utilization

### Key Inspection
* Use `redis-cli --bigkeys` to identify large keys that might be consuming excessive memory
* Use `MEMORY USAGE <key>` to check the memory usage of specific keys

### Configuration Review
* Examine your `redis.conf` for `maxmemory` settings and `maxmemory-policy` (eviction policy)
* Misconfigured settings can lead to memory issues and performance degradation


