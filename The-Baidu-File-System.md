
# Overview
The Baidu File System (BFS) is a distributed file system designed to support real-time applications. Like many other distributed file systems, BFS is highly fault-tolerant. But different from others, BFS provides low read/write latency while maintaining high throughput rates. Together with Galaxy and Tera, BFS supports many real-time products in Baidu, including Baidu webpage database, Baidu incremental indexing system, Baidu user behavior analysis system, etc.

# Features
1. Continuous availability: Nameserver is implemented as a `raft group`, no single point failure.
2. High throughput: High performance data engine to maximize IO utils.
3. Low latency: Global load balance and slow node detection.
4. Linear scalability: Support multi data center deployment and up to 10,000 data nodes.

# Architecture


# Quick Start
## Build
    ./build.sh
## Standalone BFS
    cd sandbox
    ./deploy.sh
    ./start.sh

# How to Contribute
1. Please read the [RoadMap](docs/en/roadmap.md) or source code.
2. Find something you are interested in and start working on it.
3. Test your code by simply running `make test` and `make check`.
4. Make a pull request.
5. Once your code has passed the code-review and merged, it will be run on thousands of servers :)

