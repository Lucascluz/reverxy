# Reverxy: Production-Grade Reverse Proxy in Go

[![Go Version](https://img.shields.io/badge/go-1.25.1-blue.svg)](https://golang.org/dl/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![Build](https://github.com/Lucascluz/reverxy/actions/workflows/go.yml/badge.svg)](https://github.com/Lucascluz/reverxy/actions/workflows/go.yml)
[![Go Report Card](https://goreportcard.com/badge/github.com/Lucascluz/reverxy)](https://goreportcard.com/report/github.com/Lucascluz/reverxy)

A high-performance, production-ready reverse proxy built with modern Go practices. Reverxy demonstrates advanced backend engineering concepts including load balancing, caching, rate limiting, observability, and graceful shutdown handling.

## 🎯 Why This Project Stands Out

Reverxy showcases expertise in:
- **Systems Programming**: Low-level networking, connection pooling, and resource management
- **Concurrent Architecture**: Efficient goroutine usage, synchronization patterns, and context propagation
- **Cloud-Native Design**: Docker readiness, Kubernetes-friendly configuration, and observability patterns
- **Production Concerns**: Health checks, graceful shutdown, configuration management, and security best practices
- **Performance Optimization**: Minimizing allocations, efficient caching algorithms, and connection reuse

## 🔧 Core Features

### Traffic Management
- **Multiple Load Balancing Strategies**: Round-robin, weighted round-robin, least-connections
- **Intelligent Caching**: LRU cache with TTL, max-age enforcement, and cache-control header compliance
- **Rate Limiting**: Fixed-window algorithm with X-Forwarded-For header support for trusted proxies

### Reliability & Observability
- **Active Health Checking**: Configurable intervals, timeouts, and concurrent checks
- **Graceful Shutdown**: Connection draining and proper resource cleanup on SIGTERM/SIGINT
- **Dual-Server Architecture**: Separate proxy (`:8080`) and probe (`:8085`) servers for security isolation
- **Health Endpoints**: `/live`, `/ready`, and `/metrics` for orchestration platform integration

### Operational Excellence
- **External Configuration**: YAML-based with environment variable overrides (Kubernetes-style)
- **Structured Logging**: Timestamped, leveled output suitable for log aggregation systems
- **Docker Multi-Stage Build**: Production-ready minimal container images
- **Comprehensive Testing**: Unit test coverage with integration test scaffolding

## 🏗️ System Architecture

```
┌─────────────────┐    ┌──────────────────┐    ┌──────────────────┐
│   Client       │───▶│   Reverxy Proxy  │───▶│   Backend Pool   │
└─────────────────┘    └─────────┬────────┘    └─────────┬────────┘
                                 │                       │
                    ┌────────────▼────────────┐   ┌───────▼────────┐
                    │   Health Checker        │   │   Cache Store  │
                    │   (Active Monitoring)   │   │   (LRU + TTL)  │
                    └─────────────────────────┘   └────────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │   Rate Limiter          │
                    │   (Fixed Window)        │
                    └─────────────────────────┘
```

## 🚀 Getting Started

### Prerequisites
- Go 1.25+ (for source build)
- Docker 20.10+ (for containerized deployment)
- Make (optional, for convenience commands)

### Local Development

```bash
# Clone and enter directory
git clone https://github.com/Lucascluz/reverxy.git
cd reverxy

# Build binary
make build

# Run with default configuration
make run

# Alternative direct build
go build -o reverxy ./cmd/main.go
./reverxy
```

### Docker Deployment

```bash
# Build container image
make docker-build

# Run container (mounting local config)
docker run -d \
  --name reverxy \
  -p 8080:8080 \
  -p 8085:8085 \
  -v $(pwd)/config.yaml:/etc/config/config.yaml:ro \
  lcluz/reverxy:latest

# Or use the convenience target
make docker-run
```

## ⚙️ Configuration Highlights

Reverxy uses a comprehensively commented [config.yaml](./config.yaml) demonstrating:

- **Externalized Configuration**: All parameters externalized for environment-specific tuning
- **Kubernetes Patterns**: Environment variable override (`CONFIG_PATH`) for config maps/secrets
- **Production Defaults**: Sensible defaults with clear documentation for tuning
- **Security Considerations**: Trusted proxy configuration for secure header forwarding

Key sections:
```yaml
proxy:
  host: "0.0.0.0"        # Bind to all interfaces (container best practice)
  port: "8080"           # Main traffic port
  probe_port: "8085"     # Separate port for health checks (security boundary)
  default_ttl: 5m        # Cache TTL when no backend headers
  max_age: 24h           # Maximum cache duration regardless of headers

load_balancer:
  type: "round-robin"    # Algorithm selection
  pool:
    health_checker:
      interval: 10s      # Backend health check frequency
      timeout: 2s        # Health check response timeout
    backends:            # Configure backend services
      - name: "backend-1"
        url: "http://localhost:8081"
        health_url: "/health"
```

## 💡 Technical Implementation Details

### Concurrency Patterns
- **Worker Pools**: Bounded goroutines for health checking to prevent resource exhaustion
- **Context Propagation**: Proper timeout and cancellation handling throughout request lifecycle
- **Sync Primitives**: WaitGroups for graceful shutdown, mutexes for shared state protection
- **Channel Patterns**: Buffered channels for error reporting and signal handling

### Performance Optimizations
- **Connection Reuse**: HTTP client with optimized transport settings (keep-alive, connection pooling)
- **Allocation Minimization**: Buffer reuse, pre-allocated slices where beneficial
- **Efficient Data Structures**: LRU cache implementation with O(1) operations
- **Non-blocking I/O**: Leveraging Go's netpoll for scalable connection handling

### Production Hardening
- **Graceful Degradation**: Continues serving cached responses during backend outages
- **Resource Bounds**: Maximum connection limits, memory usage controls
- **Security Boundaries**: Separate ports for traffic vs. management interfaces
- **Observability**: Structured logs, metrics endpoints, health checks for SRE teams

## 🧪 Testing & Quality Assurance

```bash
# Run unit tests
make test

# Format code according to Go standards
make fmt

# Lint for potential issues
make lint

# Tidy dependencies
make mod-tidy
```

## 📊 What This Demonstrates to Recruiters

### Backend/Systems Engineering
- Proficiency with Go's standard library (net/http, sync, context, time)
- Understanding of networking fundamentals (HTTP, TCP connection management)
- Experience with concurrent programming patterns and pitfalls
- Knowledge of proxy/load balancer algorithms and trade-offs

### Cloud-Native/DevOps
- Containerization best practices (multi-stage builds, non-root users)
- Configuration management for dynamic environments
- Observability patterns (logs, metrics, health checks)
- Familiarity with Kubernetes deployment patterns

### Software Craftsmanship
- Clean, readable code with meaningful naming
- Comprehensive inline documentation for complex logic
- Proper error handling and propagation
- Defensive programming practices (input validation, bounds checking)
- Testability through dependency injection and interfaces

## 🔮 Future Enhancements

This foundation could be extended with:
- TLS termination with automatic certificate management (Let's Encrypt)
- Advanced load balancing algorithms (consistent hashing, response-time based)
- Circuit breaker patterns for failure isolation
- Distributed tracing integration (OpenTelemetry)
- Prometheus metrics endpoint with detailed latency histograms
- WebSocket support with proper upgrade handling
- Admin API for runtime configuration changes

## 📜 License

MIT License - see [LICENSE](LICENSE) file for details.

## 👨‍💻 About the Author

**Lucas Cluz** - Backend Engineer specializing in distributed systems, networking, and cloud-native infrastructure.

[![GitHub](https://img.shields.io/badge/GitHub-Lucascluz-181717?logo=github)](https://github.com/Lucascluz)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-LucasCluz-0A66C2?logo=linkedin)](https://linkedin.com/in/lucascluz)
[![Email](https://img.shields.io/badge/Email-lucascluz%40gmail.com-EA4335?logo=gmail&logoColor=white)](mailto:lucascluz@gmail.com)

---

⭐ **Star this repository** if you appreciate the technical depth and would like to see similar projects!