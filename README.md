<div align="center">

<img src="https://pub-f05780b6bec249b5915e18fd35a30c60.r2.dev/sentrygatelogo.png" alt="SentryGate Logo" width="600"/>

<br/>
<br/>

> APIm · APIGateway · ESB — a single <5 MB native binary. No runtime, no GC, no dependencies.

[![License: MIT](https://img.shields.io/badge/License-MIT-00e5a0.svg?style=flat-square&labelColor=0d0d0d)](https://opensource.org/licenses/MIT)
[![Built with Zig](https://img.shields.io/badge/Built%20with-Zig%200.16-f7a41d.svg?style=flat-square&labelColor=0d0d0d)](https://ziglang.org)
[![Release: v2.0](https://img.shields.io/badge/Release-v2.0-00e5a0.svg?style=flat-square&labelColor=0d0d0d)](https://github.com/emekadefirst/SentryGate-2.0/releases)

</div>

---

## What is SentryGate?

**SentryGate v2** is a high-performance platform that combines an **API gateway**, **API management** (APIM), and **enterprise service bus** (ESB) in a single native executable. Built in Zig 0.16 for regulated environments — fintech, crypto exchanges, healthcare APIs — where performance, security, and operational simplicity are non-negotiable.

Configured entirely through one `.toml` file. Deploy only what you need: use it as a simple reverse proxy, enable the APIM layer for runtime service management, or activate the ESB for event-driven async messaging.

---

## Core Pillars

| | |
|---|---|
| **⚡ Performance** | <0.05ms p50 latency, 21K+ RPS on a single instance, lock-free hot path |
| **🔒 Security** | Zero-trust IP model, JWT HS256 with algorithm pinning, anti-smuggling HTTP parser |
| **📈 Scale** | Lock-free rate limiting, connection pooling, async I/O with 1024 concurrent connections |
| **🛠️ Simplicity** | One `.toml` file, one binary, zero dependencies. Hot-reload via SIGHUP |
| **🚌 Integration** | Built-in message bus (AMQP-style routing keys), service registry, policy chain |

---

## Features

- **Reverse Proxy** — Longest-prefix route matching, prefix stripping, upstream connection pooling with keepalive
- **JWT Authentication** — HS256 with constant-time HMAC, exp/nbf validation, algorithm pinning
- **Rate Limiting** — Lock-free token bucket per (IP, service), atomic CAS on hot path, CLOCK eviction
- **WebSocket & SSE** — Transparent upgrade detection, bidirectional tunnel, gRPC pass-through
- **Body Guard** — Per-service request body size limits enforced before proxying
- **Policy Chain** — Trace header injection, CORS, content-type validation, path rewriting
- **Service Registry** — Runtime registration via admin API, health-checked endpoints
- **Message Bus (ESB)** — Publish/subscribe with wildcard routing keys (`*` and `#`)
- **Circuit Breaker** — Per-service Closed → Open → Half-Open state machine
- **Observability** — NDJSON structured logs, `/sentry-status` JSON, `/sentry-metrics` Prometheus
- **Hot Reload** — `SIGHUP` reloads config without dropping connections
- **Graceful Shutdown** — `SIGTERM` drains in-flight requests before exit

---

## Security

SentryGate is hardened for production deployment in regulated environments. Security is enforced at every layer of the request pipeline.

### Security Policies

| Policy | Implementation |
|--------|---------------|
| **Zero Trust** | X-Forwarded-For only honored when TCP peer matches `trusted_proxies` CIDR list |
| **Fail Closed** | Empty `admin_token` = admin API disabled. Invalid JWT `alg` = rejected. Bad config = startup error |
| **Input Validation** | Strict `\r\n\r\n` parsing (no bare-LF — prevents HTTP smuggling). CRLF/null rejected in headers |
| **Cryptographic Hygiene** | ChaCha CSPRNG for trace IDs. 32-byte minimum JWT secrets (RFC 7518). Constant-time comparisons |
| **Algorithm Pinning** | Only `HS256` accepted. `alg: none`, RS256 confusion, and all others explicitly rejected |
| **Leakage Prevention** | Random jitter on Retry-After. Rounded rate-limit headers. JSON-escaped log fields |
| **Config Safety** | Validate-before-swap on reload. `${ENV_VAR}` interpolation for secrets. Actionable error messages |
| **Least Privilege** | Admin connections never reused. Hop-by-hop headers stripped. Monitoring gated by IP ACL |

### Standards Referenced

- **OWASP API Security Top 10 (2023)** — API2, API4, API6, API8
- **RFC 7518 §3.2** — Minimum HMAC key length
- **RFC 7230 §3.3.3** — HTTP body framing / smuggling prevention
- **CWE-444** — Request Smuggling
- **CWE-113** — Header Injection
- **CWE-330** — Weak Randomness
- **CWE-208** — Timing Side-Channel
- **CWE-117** — Log Injection

### Security Configuration

```toml
[server]
# Only these CIDRs may set X-Forwarded-For. Empty = trust no proxy.
trusted_proxies = "10.0.0.0/8,172.16.0.0/12"

[auth]
# Minimum 32 bytes required (RFC 7518 §3.2). Use env vars in production.
secret      = "${SENTRYGATE_JWT_SECRET}"
# Required for /sentry-admin/* access. Empty = admin API disabled.
admin_token = "${SENTRYGATE_ADMIN_TOKEN}"

[admin]
# IP allowlist for admin endpoints. Empty = all IPs allowed.
allowed_cidrs = "10.0.0.0/8,192.168.0.0/16"

[monitoring]
# Who can access /sentry-status and /sentry-metrics. Empty = allow all.
allowed_cidrs = "10.0.0.0/8"

[services.api]
max_body_size = "10MB"   # Reject oversized requests before proxying
```

---

## Quick Start

### Download

Pre-compiled static binaries — no toolchain required:

| Platform | Link |
|:---|:---|
| **Linux x86_64** | [sentrygate-linux-x86_64](https://github.com/emekadefirst/SentryGate-2.0/raw/main/dist/sentrygate-linux-x86_64) |
| **Linux ARM64** | [sentrygate-linux-aarch64](https://github.com/emekadefirst/SentryGate-2.0/raw/main/dist/sentrygate-linux-aarch64) |
| **Windows x64** | [sentrygate-windows-x86_64.exe](https://github.com/emekadefirst/SentryGate-2.0/raw/main/dist/sentrygate-windows-x86_64.exe) |
| **macOS ARM64** | [sentrygate-macos-aarch64](https://github.com/emekadefirst/SentryGate-2.0/raw/main/dist/sentrygate-macos-aarch64) |

### Install & Run

```bash
# Linux/macOS
curl -fsSL https://github.com/emekadefirst/SentryGate-2.0/raw/main/dist/sentrygate-linux-x86_64 \
  -o /usr/local/bin/sentrygate
chmod +x /usr/local/bin/sentrygate

# Create config
cat > sentrygate.toml << 'EOF'
[server]
port = 8080
name = "MyGateway"

[auth]
secret = "your-256-bit-secret-minimum-32-bytes-long!!"

[services.api]
target       = "http://localhost:3000"
strip_prefix = true
rate_limit   = 100
EOF

# Validate
sentrygate validate

# Start
sentrygate start

# Hot reload (no downtime)
kill -HUP $(pidof sentrygate)

# Graceful shutdown
kill -TERM $(pidof sentrygate)
```

### Windows (PowerShell)

```powershell
Invoke-WebRequest -Uri https://github.com/emekadefirst/SentryGate-2.0/raw/main/dist/sentrygate-windows-x86_64.exe `
  -OutFile sentrygate.exe

.\sentrygate.exe validate
.\sentrygate.exe start
```

---

## Configuration

```toml
[base]
logging            = true    # Enable NDJSON request logging
default_rate_limit = true    # Enable per-service token bucket
custom_rate_limit  = false   # Enable custom rate limit rules

[server]
port    = 8080               # Listen port
name    = "SentryGate"       # Instance name (appears in logs + /sentry-status)
backlog = 65535              # TCP listen backlog
trusted_proxies = ""         # CIDRs that may set X-Forwarded-For

[auth]
secret      = ""             # JWT HS256 secret (min 32 bytes)
admin_token = ""             # Bearer token for /sentry-admin/* (min 32 chars)

[admin]
allowed_cidrs = ""           # IP allowlist for admin API

[monitoring]
allowed_cidrs = ""           # IP allowlist for /sentry-status & /sentry-metrics

[logging]
path = ""                    # Log file path. Empty = stdout.

[services.example]
target         = "http://host:port"  # REQUIRED. Upstream URL.
strip_prefix   = false               # Remove /NAME prefix before forwarding
auth_required  = false               # Require valid JWT Bearer token
timeout_ms     = 5000                # Upstream request timeout
rate_limit     = 60                  # Token bucket capacity
rate_window_s  = 60                  # Refill window in seconds
max_body_size  = "10MB"              # Max request body (0 = unlimited)
```

---

## Observability

### `/sentry-status` (JSON)

```json
{
  "status": "ok",
  "name": "MyGateway",
  "uptime_s": 86412,
  "requests_total": 4521033,
  "requests_success": 4489102,
  "requests_failed": 12841,
  "requests_blocked": 19090,
  "active_connections": 47,
  "active_streams": 3,
  "pool_idle": 12
}
```

### `/sentry-metrics` (Prometheus)

```
sentrygate_requests_total{gateway="MyGateway"} 4521033
sentrygate_requests_success{gateway="MyGateway"} 4489102
sentrygate_requests_failed{gateway="MyGateway"} 12841
sentrygate_requests_blocked{gateway="MyGateway"} 19090
sentrygate_active_connections{gateway="MyGateway"} 47
sentrygate_uptime_seconds{gateway="MyGateway"} 86412
```

### NDJSON Request Logs

```json
{"ts":1749254400,"ts_ms":421,"client_ip":"41.58.120.10","method":"POST","path":"/trade/sell","service":"trade","status":"SUCCESS","http_status":202,"latency_us":312,"agent":"KozaApp/2.1"}
```

---

## Performance

Benchmarked on Windows 11, 8-core CPU, 16 GB RAM (gateway + upstream + client co-located):

| Metric | Value |
|--------|-------|
| Throughput | **21,634 RPS** (64 workers, HTTP keepalive) |
| Latency p50 | **1.42 ms** |
| Latency p99 | **23.8 ms** |
| Memory (idle) | ~2 MB |
| Memory (under load) | Flat (pre-allocated, no GC) |
| Binary size | ~3 MB |

On Linux with `epoll` and dedicated hardware, expect 50K–100K+ RPS.

---

## Build from Source

Requires Zig 0.16:

```bash
# Build
zig build

# Run
zig build run -- start -c sentrygate.toml

# Run tests
zig build test

# Release build (optimized)
zig build -Doptimize=ReleaseFast
```

---

## Project Structure

```
src/
├── core/               # Engine, HTTP parser, proxy, router, pool, status, admin, signals
├── middlewares/        # Auth (JWT), rate limiter, logger, bodyguard, circuit breaker, IP ACL
├── apim/              # Policy chain, service registry
├── esb/               # Protocol adapter, message bus
├── utils/             # Config loader, header utilities
├── app.zig            # Library aggregator (test entry point)
└── main.zig           # CLI entry point (start, validate, help)
example/
└── sentrygate.toml    # Example configuration
tests/
├── config_test.zig
├── router_test.zig
├── ratelimit_test.zig
└── pool_test.zig
```

---

## CLI Reference

```
sentrygate start                      # Start with sentrygate.toml in cwd
sentrygate start -c /etc/sg/sg.toml   # Custom config path
sentrygate validate                   # Validate config, exit 0 if ok
sentrygate validate -c /etc/sg/sg.toml
sentrygate help                       # Print usage
```

---

## Documentation

Full interactive documentation with architecture diagrams, use cases, and API reference:

**[https://emekadefirst.github.io/SentryGate-2.0/](https://emekadefirst.github.io/SentryGate-2.0/)**

---

## License

MIT © 2026 Victor Chibuogwu Chukwuemeka
<div align="center">

<img src="https://pub-f05780b6bec249b5915e18fd35a30c60.r2.dev/sentrygatelogo.png" alt="SentryGate Logo" width="600"/>

<br/>
<br/>

> APIm · APIGateway · ESB — a single <5 MB native binary. No runtime, no GC, no dependencies.

[![License: MIT](https://img.shields.io/badge/License-MIT-00e5a0.svg?style=flat-square&labelColor=0d0d0d)](https://opensource.org/licenses/MIT)
[![Built with Zig](https://img.shields.io/badge/Built%20with-Zig%200.16-f7a41d.svg?style=flat-square&labelColor=0d0d0d)](https://ziglang.org)
[![Release: v2.0](https://img.shields.io/badge/Release-v2.0-00e5a0.svg?style=flat-square&labelColor=0d0d0d)](https://github.com/emekadefirst/SentryGate-2.0/releases)

</div>

---

## What is SentryGate?

**SentryGate v2** is a high-performance platform that combines an **API gateway**, **API management** (APIM), and **enterprise service bus** (ESB) in a single native executable. Built in Zig 0.16 for regulated environments — fintech, crypto exchanges, healthcare APIs — where performance, security, and operational simplicity are non-negotiable.

Configured entirely through one `.toml` file. Deploy only what you need: use it as a simple reverse proxy, enable the APIM layer for runtime service management, or activate the ESB for event-driven async messaging.

---

## Core Pillars

| | |
|---|---|
| **⚡ Performance** | <0.05ms p50 latency, 21K+ RPS on a single instance, lock-free hot path |
| **🔒 Security** | Zero-trust IP model, JWT HS256 with algorithm pinning, anti-smuggling HTTP parser |
| **📈 Scale** | Lock-free rate limiting, connection pooling, async I/O with 1024 concurrent connections |
| **🛠️ Simplicity** | One `.toml` file, one binary, zero dependencies. Hot-reload via SIGHUP |
| **🚌 Integration** | Built-in message bus (AMQP-style routing keys), service registry, policy chain |

---

## Features

- **Reverse Proxy** — Longest-prefix route matching, prefix stripping, upstream connection pooling with keepalive
- **JWT Authentication** — HS256 with constant-time HMAC, exp/nbf validation, algorithm pinning
- **Rate Limiting** — Lock-free token bucket per (IP, service), atomic CAS on hot path, CLOCK eviction
- **WebSocket & SSE** — Transparent upgrade detection, bidirectional tunnel, gRPC pass-through
- **Body Guard** — Per-service request body size limits enforced before proxying
- **Policy Chain** — Trace header injection, CORS, content-type validation, path rewriting
- **Service Registry** — Runtime registration via admin API, health-checked endpoints
- **Message Bus (ESB)** — Publish/subscribe with wildcard routing keys (`*` and `#`)
- **Circuit Breaker** — Per-service Closed → Open → Half-Open state machine
- **Observability** — NDJSON structured logs, `/sentry-status` JSON, `/sentry-metrics` Prometheus
- **Hot Reload** — `SIGHUP` reloads config without dropping connections
- **Graceful Shutdown** — `SIGTERM` drains in-flight requests before exit

---

## Security

SentryGate is hardened for production deployment in regulated environments. Security is enforced at every layer of the request pipeline.

### Security Policies

| Policy | Implementation |
|--------|---------------|
| **Zero Trust** | X-Forwarded-For only honored when TCP peer matches `trusted_proxies` CIDR list |
| **Fail Closed** | Empty `admin_token` = admin API disabled. Invalid JWT `alg` = rejected. Bad config = startup error |
| **Input Validation** | Strict `\r\n\r\n` parsing (no bare-LF — prevents HTTP smuggling). CRLF/null rejected in headers |
| **Cryptographic Hygiene** | ChaCha CSPRNG for trace IDs. 32-byte minimum JWT secrets (RFC 7518). Constant-time comparisons |
| **Algorithm Pinning** | Only `HS256` accepted. `alg: none`, RS256 confusion, and all others explicitly rejected |
| **Leakage Prevention** | Random jitter on Retry-After. Rounded rate-limit headers. JSON-escaped log fields |
| **Config Safety** | Validate-before-swap on reload. `${ENV_VAR}` interpolation for secrets. Actionable error messages |
| **Least Privilege** | Admin connections never reused. Hop-by-hop headers stripped. Monitoring gated by IP ACL |

### Standards Referenced

- **OWASP API Security Top 10 (2023)** — API2, API4, API6, API8
- **RFC 7518 §3.2** — Minimum HMAC key length
- **RFC 7230 §3.3.3** — HTTP body framing / smuggling prevention
- **CWE-444** — Request Smuggling
- **CWE-113** — Header Injection
- **CWE-330** — Weak Randomness
- **CWE-208** — Timing Side-Channel
- **CWE-117** — Log Injection

### Security Configuration

```toml
[server]
# Only these CIDRs may set X-Forwarded-For. Empty = trust no proxy.
trusted_proxies = "10.0.0.0/8,172.16.0.0/12"

[auth]
# Minimum 32 bytes required (RFC 7518 §3.2). Use env vars in production.
secret      = "${SENTRYGATE_JWT_SECRET}"
# Required for /sentry-admin/* access. Empty = admin API disabled.
admin_token = "${SENTRYGATE_ADMIN_TOKEN}"

[admin]
# IP allowlist for admin endpoints. Empty = all IPs allowed.
allowed_cidrs = "10.0.0.0/8,192.168.0.0/16"

[monitoring]
# Who can access /sentry-status and /sentry-metrics. Empty = allow all.
allowed_cidrs = "10.0.0.0/8"

[services.api]
max_body_size = "10MB"   # Reject oversized requests before proxying
```

---

## Quick Start

### Download

Pre-compiled static binaries — no toolchain required:

| Platform | Link |
|:---|:---|
| **Linux x86_64** | [sentrygate-linux-x86_64](https://github.com/emekadefirst/SentryGate-2.0/raw/main/dist/sentrygate-linux-x86_64) |
| **Linux ARM64** | [sentrygate-linux-aarch64](https://github.com/emekadefirst/SentryGate-2.0/raw/main/dist/sentrygate-linux-aarch64) |
| **Windows x64** | [sentrygate-windows-x86_64.exe](https://github.com/emekadefirst/SentryGate-2.0/raw/main/dist/sentrygate-windows-x86_64.exe) |
| **macOS ARM64** | [sentrygate-macos-aarch64](https://github.com/emekadefirst/SentryGate-2.0/raw/main/dist/sentrygate-macos-aarch64) |

### Install & Run

```bash
# Linux/macOS
curl -fsSL https://github.com/emekadefirst/SentryGate-2.0/raw/main/dist/sentrygate-linux-x86_64 \
  -o /usr/local/bin/sentrygate
chmod +x /usr/local/bin/sentrygate

# Create config
cat > sentrygate.toml << 'EOF'
[server]
port = 8080
name = "MyGateway"

[auth]
secret = "your-256-bit-secret-minimum-32-bytes-long!!"

[services.api]
target       = "http://localhost:3000"
strip_prefix = true
rate_limit   = 100
EOF

# Validate
sentrygate validate

# Start
sentrygate start

# Hot reload (no downtime)
kill -HUP $(pidof sentrygate)

# Graceful shutdown
kill -TERM $(pidof sentrygate)
```

### Windows (PowerShell)

```powershell
Invoke-WebRequest -Uri https://github.com/emekadefirst/SentryGate-2.0/raw/main/dist/sentrygate-windows-x86_64.exe `
  -OutFile sentrygate.exe

.\sentrygate.exe validate
.\sentrygate.exe start
```

---

## Configuration

```toml
[base]
logging            = true    # Enable NDJSON request logging
default_rate_limit = true    # Enable per-service token bucket
custom_rate_limit  = false   # Enable custom rate limit rules

[server]
port    = 8080               # Listen port
name    = "SentryGate"       # Instance name (appears in logs + /sentry-status)
backlog = 65535              # TCP listen backlog
trusted_proxies = ""         # CIDRs that may set X-Forwarded-For

[auth]
secret      = ""             # JWT HS256 secret (min 32 bytes)
admin_token = ""             # Bearer token for /sentry-admin/* (min 32 chars)

[admin]
allowed_cidrs = ""           # IP allowlist for admin API

[monitoring]
allowed_cidrs = ""           # IP allowlist for /sentry-status & /sentry-metrics

[logging]
path = ""                    # Log file path. Empty = stdout.

[services.example]
target         = "http://host:port"  # REQUIRED. Upstream URL.
strip_prefix   = false               # Remove /NAME prefix before forwarding
auth_required  = false               # Require valid JWT Bearer token
timeout_ms     = 5000                # Upstream request timeout
rate_limit     = 60                  # Token bucket capacity
rate_window_s  = 60                  # Refill window in seconds
max_body_size  = "10MB"              # Max request body (0 = unlimited)
```

---

## Observability

### `/sentry-status` (JSON)

```json
{
  "status": "ok",
  "name": "MyGateway",
  "uptime_s": 86412,
  "requests_total": 4521033,
  "requests_success": 4489102,
  "requests_failed": 12841,
  "requests_blocked": 19090,
  "active_connections": 47,
  "active_streams": 3,
  "pool_idle": 12
}
```

### `/sentry-metrics` (Prometheus)

```
sentrygate_requests_total{gateway="MyGateway"} 4521033
sentrygate_requests_success{gateway="MyGateway"} 4489102
sentrygate_requests_failed{gateway="MyGateway"} 12841
sentrygate_requests_blocked{gateway="MyGateway"} 19090
sentrygate_active_connections{gateway="MyGateway"} 47
sentrygate_uptime_seconds{gateway="MyGateway"} 86412
```

### NDJSON Request Logs

```json
{"ts":1749254400,"ts_ms":421,"client_ip":"41.58.120.10","method":"POST","path":"/trade/sell","service":"trade","status":"SUCCESS","http_status":202,"latency_us":312,"agent":"KozaApp/2.1"}
```

---

## Performance

Benchmarked on Windows 11, 8-core CPU, 16 GB RAM (gateway + upstream + client co-located):

| Metric | Value |
|--------|-------|
| Throughput | **21,634 RPS** (64 workers, HTTP keepalive) |
| Latency p50 | **1.42 ms** |
| Latency p99 | **23.8 ms** |
| Memory (idle) | ~2 MB |
| Memory (under load) | Flat (pre-allocated, no GC) |
| Binary size | ~3 MB |

On Linux with `epoll` and dedicated hardware, expect 50K–100K+ RPS.

---

## Build from Source

Requires Zig 0.16:

```bash
# Build
zig build

# Run
zig build run -- start -c sentrygate.toml

# Run tests
zig build test

# Release build (optimized)
zig build -Doptimize=ReleaseFast
```

---

## Project Structure

```
src/
├── core/               # Engine, HTTP parser, proxy, router, pool, status, admin, signals
├── middlewares/        # Auth (JWT), rate limiter, logger, bodyguard, circuit breaker, IP ACL
├── apim/              # Policy chain, service registry
├── esb/               # Protocol adapter, message bus
├── utils/             # Config loader, header utilities
├── app.zig            # Library aggregator (test entry point)
└── main.zig           # CLI entry point (start, validate, help)
example/
└── sentrygate.toml    # Example configuration
tests/
├── config_test.zig
├── router_test.zig
├── ratelimit_test.zig
└── pool_test.zig
```

---

## CLI Reference

```
sentrygate start                      # Start with sentrygate.toml in cwd
sentrygate start -c /etc/sg/sg.toml   # Custom config path
sentrygate validate                   # Validate config, exit 0 if ok
sentrygate validate -c /etc/sg/sg.toml
sentrygate help                       # Print usage
```

---

## Documentation

Full interactive documentation with architecture diagrams, use cases, and API reference:

**[https://emekadefirst.github.io/SentryGate-2.0/](https://emekadefirst.github.io/SentryGate-2.0/)**

---

## License

MIT © 2026 Victor Chibuogwu Chukwuemeka
