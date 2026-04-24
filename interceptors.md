# Interceptor Chain

The gRPC server applies interceptors in a fixed order. Each request passes through all interceptors before reaching the handler.

## Unary Interceptor Chain (8 interceptors)

```
Request ──→ Timeout(30s) ──→ RateLimit ──→ Metrics ──→ RequestID
         ──→ Recovery ──→ Logging ──→ Auth(JWT+Blacklist) ──→ SubscriptionGuard ──→ Handler
```

```go
// internal/interceptors/chain.go
grpc.ChainUnaryInterceptor(
    UnaryTimeoutInterceptor(30*time.Second),
    UnaryRateLimitInterceptor(rl),
    MetricsUnaryInterceptor(),
    UnaryRequestIDInterceptor(),
    UnaryRecoveryInterceptor(logger),
    UnaryLoggingInterceptor(logger),
    UnaryAuthInterceptor(jwt, tokenBL),
    subGuard.UnaryInterceptor(),
)
```

## Stream Interceptor Chain (5 interceptors)

```go
grpc.ChainStreamInterceptor(
    MetricsStreamInterceptor(),
    StreamRequestIDInterceptor(),
    StreamRecoveryInterceptor(logger),
    StreamLoggingInterceptor(logger),
    StreamAuthInterceptor(jwt, tokenBL),
)
```

> Note: Stream chain omits Timeout, RateLimit, and SubscriptionGuard (streams have their own lifecycle).

## HTTP Middleware Chain (gateway)

Applied to gRPC-Gateway HTTP routes:

```go
gwHandler = interceptors.HTTPLoggingMiddleware(logger)(gwHandler)
gwHandler = interceptors.RateLimitMiddleware(rl)(gwHandler)
gwHandler = interceptors.HTTPRequestIDMiddleware()(gwHandler)
gwHandler = interceptors.CORSMiddleware(corsOrigins)(gwHandler)
gwHandler = securityHeadersMiddleware(gwHandler)
```

Security headers added:
- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: DENY`
- `X-XSS-Protection: 1; mode=block`
- `Referrer-Policy: strict-origin-when-cross-origin`

## Interceptor Details

### `timeout.go`
- Applies `context.WithTimeout(ctx, 30s)` to every request
- Prevents runaway handlers from blocking indefinitely

### `ratelimit.go`
- Token bucket algorithm: 100 RPS, burst 200 (configurable via env)
- Per-IP for HTTP, global for gRPC
- Can be disabled via `RATE_LIMIT_DISABLED=true`

### `metrics.go`
- Prometheus counters: `grpc_requests_total{method, code}`
- Prometheus histograms: `grpc_request_duration_seconds{method}`

### `requestid.go`
- Generates UUID if no `x-request-id` header
- Propagates via context and response metadata
- Enables request tracing across logs

### `recovery.go`
- Catches panics in handlers
- Logs stack trace via logger
- Returns `codes.Internal` to client

### `logging.go`
- Structured logging of method, duration, status code
- Request/response size tracking
- Skips health check endpoints for noise reduction

### `auth.go`
- Extracts `Authorization: Bearer <token>` header
- Validates JWT signature and expiration
- Checks token against blacklist (in-memory)
- Sets `UserIDKey`, `RoleKey`, `EmailKey` in context
- **Public methods** (skip auth): Login, Register, ForgotPassword, VerifyEmail, etc.
- **Admin methods**: require `admin` or `super_admin` role
- **Super admin methods**: require `super_admin` role only

### `subscription_guard.go`
- Enforces subscription tier access per RPC
- Uses a `SubscriptionChecker` interface (injected post-init)
- Checks branch subscription status from context
- Returns `codes.FailedPrecondition` for expired subscriptions

## Auth Context Keys

After auth interceptor, these values are available via context:

```go
userID := ctx.Value(interceptors.UserIDKey).(string)
role   := ctx.Value(interceptors.RoleKey).(string)
email  := ctx.Value(interceptors.EmailKey).(string)
```
