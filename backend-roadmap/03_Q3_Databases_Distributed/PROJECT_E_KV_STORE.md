# Project E: Key-Value Store

Milestones
1. In-memory store with GET/PUT/DELETE over a simple TCP protocol
2. Write-ahead log: every write appended to disk before ack; replay on restart
3. Memtable + flush to sorted immutable files (SSTables)
4. Compaction (merge SSTables, drop tombstones)
5. Bloom filter to skip files on reads
6. Benchmark reads/writes; document tradeoffs vs a B-tree approach
Reference: DDIA Ch 3, Database Internals Part I, the LevelDB design doc.

# Project F: Serious Backend App
Pick: booking system, job queue, or chat backend.
Include: PostgreSQL schema + migrations, Redis, Kafka or RabbitMQ with background workers,
idempotent APIs, Docker Compose, basic metrics, load test results, README with architecture diagram.
