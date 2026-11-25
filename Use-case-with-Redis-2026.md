# Use case with Redis 2026

Use Case Name | Description | Data Type | Example Commands
-- | -- | -- | --
API & Query Caching | Stores frequent database queries or API responses in memory with an expiration time to reduce latency and database load. | Strings, JSON, Hashes | SET user:101 "{...}" EX 3600GET user:101
AI Chat Memory & Context | Persists short-term conversation history and agent state for fast LLM prompt retrieval. | Lists, JSON, Streams | RPUSH chat:session1 "User: Hi" <br/>LRANGE chat:session1 -10 -1
Semantic Caching | Caches LLM responses using vector embeddings so similar prompts reuse cached answers and save token costs. | Vector Sets, Hashes / JSON (Vector) | FT.SEARCH idx:cache "*=>[KNN 1 @vec $blob]" <br/>VADD cache_vecs VALUES 3 0.1 0.2 0.3 "resp1"
Session Storage | Manages user login states, tokens, and shopping carts with automatic TTL expiration. | Hashes, Strings | HSET sess:xyz user_id 42 role admin <br/> EXPIRE sess:xyz 1800
Rate Limiting | Controls request volume per IP, user, or API key within fixed or sliding time windows to prevent abuse. | Strings, Sorted Sets | INCR rate:192.168.1.1:1030 <br/>EXPIRE rate:192.168.1.1:1030 60
Real-Time Leaderboards | Tracks and ranks user scores dynamically with instant range and rank lookups. | Sorted Sets (ZSET) | ZADD leaderboard 1500 "player1" <br/>ZREVRANGE leaderboard 0 9 WITHSCORES
Job Queues & Background Tasks | Coordinates asynchronous worker tasks, retries, and delayed processing across services. | Lists, Streams | LPUSH queue:emails "job_payload" <br/>POP queue:emails 0
Pub/Sub & Event Streaming | Delivers real-time notifications, chat messages, and durable microservice event logs. | Pub/Sub Channels, Streams | PUBLISH alerts "Server down" <br/>XADD events * type order_paid id 99
Distributed Locking | Prevents race conditions by granting exclusive, time-bound access to shared resources across nodes. | Strings | SET lock:order:55 "node1" NX PX 5000 <br/>DEL lock:order:55
Real-Time Analytics & Geospatial | Tracks unique visitors, live telemetry metrics, and proximity-based location searches. | HyperLogLog, TimeSeries, Geospatial | PFADD daily:visitors "user_88" <br/>GEOSEARCH stores FROMLONLAT 100.53 13.75 BYRADIUS 5 km
