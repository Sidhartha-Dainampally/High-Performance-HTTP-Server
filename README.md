<div align="center">

# ⚡ High-Performance HTTP/1.1 Server

**A systems-level HTTP server built entirely from raw POSIX sockets in C++20.**

*No frameworks. No libraries. Just sockets, threads, and systems programming.*

[![C++20](https://img.shields.io/badge/C%2B%2B-20-blue.svg)](https://isocpp.org/std/the-standard)
[![Build](https://img.shields.io/badge/build-passing-brightgreen.svg)]()
[![Tests](https://img.shields.io/badge/tests-65%20passed-brightgreen.svg)]()
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![ASAN](https://img.shields.io/badge/AddressSanitizer-clean-brightgreen.svg)]()
[![UBSAN](https://img.shields.io/badge/UBSanitizer-clean-brightgreen.svg)]()

</div>

---

## 📋 Project Scope

This project is a **ground-up implementation** of an HTTP/1.1 server designed to explore and demonstrate core systems programming concepts:

- **Socket Programming** — Raw `socket()`, `bind()`, `listen()`, `accept()`, `recv()`, `send()` system calls
- **Protocol Engineering** — Hand-written state-machine HTTP parser with incremental feed
- **Concurrency Models** — Thread-per-connection baseline vs. bounded thread pool comparison
- **Event-Driven I/O** — `epoll`-based non-blocking reactor pattern (Linux)
- **Memory Safety** — Zero issues under AddressSanitizer and UndefinedBehaviorSanitizer
- **Security Hardening** — Request size limits, path traversal protection, connection timeouts

> **This is not a wrapper around a web framework.** Every byte of network I/O, every HTTP header parsed, and every thread managed is done through direct system calls and standard C++20 primitives.

---

## 🏗️ Architecture

```
                    ┌──────────────────────────────┐
                    │         main.cpp             │
                    │    Signal Handling + CLI      │
                    └──────────┬───────────────────┘
                               │
                    ┌──────────▼───────────────────┐
                    │      server::Server           │
                    │   Accept Loop + Dispatch      │
                    ├───────────┬───────────────────┤
                    │ ThreadPool│    Router          │
                    │ (jthread) │  Path + Method     │
                    ├───────────┴───────────────────┤
                    │       http::HttpParser         │
                    │  State Machine (Incremental)   │
                    ├───────────┬───────────────────┤
                    │  Request  │   Response         │
                    │  (struct) │   (factories)      │
                    ├───────────┴───────────────────┤
                    │      http::HttpSerializer      │
                    │   Response → Wire Format       │
                    ├──────────────────────────────-─┤
                    │       net::Connection          │
                    │   read_some / write_all        │
                    ├───────────┬───────────────────┤
                    │ Listener  │     Socket         │
                    │ TCP Setup │   RAII Wrapper      │
                    └───────────┴───────────────────┘
```

---

## 🔑 What Makes This Different

| Aspect | This Project | Typical HTTP Server Projects |
|--------|-------------|------------------------------|
| **Network Layer** | Raw POSIX sockets (`socket`, `bind`, `recv`, `send`) | Uses `boost::asio`, `libuv`, or framework sockets |
| **HTTP Parsing** | Hand-written state machine with incremental feed | Uses `http-parser`, `llhttp`, or framework parsers |
| **Thread Management** | `std::jthread` + `std::stop_token` for cooperative cancellation | Raw `pthread_create` or `std::thread` without cancellation |
| **Concurrency** | Two modes: thread-per-connection baseline + bounded thread pool | Single approach, no comparison |
| **Event I/O** | Native `epoll` with edge-triggered non-blocking sockets | Abstracted behind `libevent`, `libuv`, `boost::asio` |
| **Memory Safety** | Validated with ASAN + UBSAN (zero issues) | Rarely verified with sanitizers |
| **Benchmarking** | Built-in `wrk` scripts with before/after comparison tooling | Manual or absent |
| **Resource Management** | RAII socket wrapper, move-only semantics, no raw `new/delete` | Often manual resource cleanup |

### Key Technical Highlights

- **Zero-copy incremental parsing** — The HTTP parser maintains internal state across partial reads. No buffering the entire request before parsing.
- **Backpressure via bounded queue** — When the thread pool queue is full, the server returns `503 Service Unavailable` instead of unbounded memory growth.
- **Cooperative thread shutdown** — `std::jthread` destructors automatically request stop and join, making shutdown exception-safe and deterministic.
- **Canonical path security** — Static file serving uses `std::filesystem::canonical()` to resolve symlinks, then verifies containment within the mount directory.

---

## 📊 Performance Analytics

### Test Suite Results

| Suite | Tests | Result |
|-------|-------|--------|
| Unit Tests (Parser, Serializer, Router, ThreadPool, Connection) | 49 | ✅ All Passed |
| Integration Tests (Server Endpoints, Security) | 16 | ✅ All Passed |
| **Total** | **65** | **✅ 100% Pass Rate** |

### Sanitizer Validation

| Sanitizer | Scope | Issues Found |
|-----------|-------|-------------|
| AddressSanitizer (ASAN) | 65 tests (unit + integration) | **0** — No buffer overflows, use-after-free, or leaks |
| UndefinedBehaviorSanitizer (UBSAN) | 49 tests (unit) | **0** — No undefined behavior |

### Keep-Alive Performance (Sequential, Single Client)

| Mode | Requests | Time | Throughput |
|------|----------|------|-----------|
| New connection per request | 100 | ~645ms | ~155 req/s |
| Keep-alive (connection reuse) | 100 | ~25ms | ~4,000 req/s |
| **Speedup** | | | **~25×** |

> *Sequential single-client measurements on macOS. Concurrent benchmarks with `wrk` will show significantly higher throughput.*

### Concurrency Modes

| Mode | Flag | Use Case |
|------|------|----------|
| Thread-per-connection | `--workers 0` | Baseline reference, simple workloads |
| Bounded thread pool | `--workers N` | Production use, controlled resource usage |
| epoll event loop | Linux only | Maximum throughput, I/O-bound workloads |

---

## 🚀 Quick Start

### Prerequisites
- C++20 compiler (GCC 11+, Clang 14+, AppleClang 15+)
- CMake 3.16+

### Build & Run

```bash
# Clone
git clone https://github.com/santhosh-goparaju/High-Performance-HTTP-Server.git
cd High-Performance-HTTP-Server

# Build
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release ..
make -j$(nproc)

# Run
./http_server --port 8080 --workers 4 --static-dir ../static
```

### Verify

```bash
curl http://localhost:8080/health
# → {"status":"ok"}

curl http://localhost:8080/api/info
# → {"name":"httpserver","version":"1.0","language":"C++20"}

curl -X POST -d 'Hello!' http://localhost:8080/api/echo
# → Hello!
```

---

## 📖 Usage

### Command-Line Options

```
./http_server [OPTIONS]

Options:
  --port <port>          Listen port (default: 8080)
  --workers <N>          Thread pool size; 0 = thread-per-connection (default: 4)
  --queue-size <N>       Max pending connections in queue (default: 256)
  --static-dir <path>    Directory for static file serving (default: ./static)
  --no-keepalive         Disable HTTP keep-alive
  --timeout <seconds>    Read/write timeout (default: 30)
  --help                 Show help message
```

### API Endpoints

| Method | Path | Response |
|--------|------|----------|
| `GET` | `/` | HTML welcome page |
| `GET` | `/health` | `{"status":"ok"}` |
| `GET` | `/api/info` | Server metadata (JSON) |
| `POST` | `/api/echo` | Echoes request body |
| `DELETE` | `/api/data` | `204 No Content` |
| `GET` | `/static/*` | Static file with MIME type |

### Running Tests

```bash
cd build

# Build with tests
cmake -DCMAKE_BUILD_TYPE=Debug -DBUILD_TESTS=ON ..
make -j$(nproc)

# Run all tests
./unit_tests          # 49 unit tests
./integration_tests   # 16 integration tests
```

### Sanitizer Builds

```bash
# AddressSanitizer
cmake -DCMAKE_BUILD_TYPE=Debug -DBUILD_TESTS=ON -DENABLE_ASAN=ON ..

# UndefinedBehaviorSanitizer
cmake -DCMAKE_BUILD_TYPE=Debug -DBUILD_TESTS=ON -DENABLE_UBSAN=ON ..

# ThreadSanitizer
cmake -DCMAKE_BUILD_TYPE=Debug -DBUILD_TESTS=ON -DENABLE_TSAN=ON ..
```

### Benchmarking

```bash
# Install wrk
brew install wrk        # macOS
# or build from https://github.com/wg/wrk

# Run benchmark suite
./benchmarks/run_benchmarks.sh 8080 30

# Compare results
python3 benchmarks/compare.py results/baseline.json results/threadpool.json
```

### Docker

```bash
docker compose up --build
# Server available at http://localhost:8080
```

---

## 📁 Project Structure

```
├── include/                    # Header files
│   ├── http/                   # HTTP protocol layer
│   │   ├── parser.hpp          #   State-machine request parser
│   │   ├── request.hpp         #   Request data structure
│   │   ├── response.hpp        #   Response with factory methods
│   │   ├── serializer.hpp      #   Response → wire format
│   │   └── status.hpp          #   HTTP status code enum
│   ├── net/                    # Network layer
│   │   ├── connection.hpp      #   Buffered I/O with timeouts
│   │   ├── listener.hpp        #   TCP bind/listen/accept
│   │   └── socket.hpp          #   RAII file descriptor wrapper
│   ├── router/
│   │   └── router.hpp          #   Method + path dispatch
│   └── server/
│       ├── config.hpp          #   CLI argument parsing
│       ├── epoll_server.hpp    #   epoll event loop (Linux)
│       ├── server.hpp          #   Main server logic
│       └── thread_pool.hpp     #   Bounded work queue
├── src/                        # Implementation files
├── tests/
│   ├── unit/                   # 49 unit tests
│   └── integration/            # 16 integration tests
├── benchmarks/                 # Benchmark scripts & results
├── docs/                       # Architecture & traceability docs
├── static/                     # Sample static files
├── Dockerfile                  # Multi-stage production build
├── docker-compose.yml
└── CMakeLists.txt              # Build configuration
```

---

## 🛡️ Security

| Protection | Implementation |
|-----------|---------------|
| Path traversal (`../`) | Pre-check + canonical path containment |
| Null byte injection | Rejected at router level |
| Request line overflow | 8 KB limit → `414 URI Too Long` |
| Header overflow | 8 KB per header, 64 KB total, 100 max → `431` |
| Body overflow | 1 MB limit → `413 Payload Too Large` |
| Method whitelist | GET, POST, DELETE, HEAD only → `405` |
| Slowloris defense | Configurable read/write timeouts |
| Queue exhaustion | Bounded thread pool → `503 Service Unavailable` |

---

## 📚 Documentation

- **[Architecture](docs/architecture.md)** — Detailed component design, concurrency model, data flow
- **[Requirements Traceability](docs/requirements_traceability.md)** — Specification-to-implementation mapping

---

## 🛠️ Technology Stack

| Component | Technology |
|-----------|-----------|
| Language | C++20 |
| Build System | CMake 3.16+ |
| Test Framework | GoogleTest 1.14 |
| Concurrency | `std::jthread`, `std::stop_token`, `std::latch` |
| Networking | POSIX Sockets API |
| Event I/O | `epoll` (Linux) |
| Containerization | Docker (multi-stage) |
| Benchmarking | wrk |

---

## License

MIT License — see [LICENSE](LICENSE) for details.
