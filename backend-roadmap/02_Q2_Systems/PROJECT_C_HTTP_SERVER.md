# Project C: HTTP Server From Scratch

Use raw sockets (java.net.ServerSocket or plain sockets in C/Go/Python). No web framework.

Milestones
1. Accept a connection, read a request, return a hardcoded 200 response
2. Parse request line, headers, body
3. Static file serving with correct Content-Type
4. Concurrency: thread-per-request, then a thread pool (Project D)
5. Keep-alive connections, timeouts
6. Basic routing and 404/400/500 handling
7. Load test with wrk or ab; find and explain the bottleneck

# Project D: Thread Pool + Concurrent LRU Cache
- Fixed-size thread pool with task queue (write it yourself first, then compare to java.util.concurrent)
- Thread-safe LRU cache; first break it with a race condition on purpose, then fix it
- Write tests that expose the races
