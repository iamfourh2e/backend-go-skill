# Interceptor Chain

ConnectRPC applies interceptors in a fixed order. Each request passes through all interceptors before reaching the handler.

## Interceptor Chain

```
Request ──→ Timeout(30s) ──→ RateLimit ──→ Metrics ──→ RequestID
         ──→ Recovery ──→ Logging ──→ Auth(JWT+Blacklist) ──→ Validate ──→ Handler
```

```go
// cmd/register.go
interceptors := connect.WithInterceptors(
    UnaryTimeoutInterceptor(30*time.Second),
    UnaryRateLimitInterceptor(rl),
    MetricsUnaryInterceptor(),
    UnaryRequestIDInterceptor(),
    UnaryRecoveryInterceptor(logger),
    UnaryLoggingInterceptor(logger),
    UnaryAuthInterceptor(jwt, tokenBL),
    validate.NewInterceptor(), // connectrpc.com/validate
)

path, handler := greetv1connect.NewGreetServiceHandler(
    greeter,
    interceptors,
)
mux.Handle(path, handler)
```

## Security Headers & Middleware

Applied to the standard `net/http.ServeMux`:

```go
handler = HTTPLoggingMiddleware(logger)(mux)
handler = RateLimitMiddleware(rl)(handler)
handler = HTTPRequestIDMiddleware()(handler)
handler = CORSMiddleware(corsOrigins)(handler)
handler = securityHeadersMiddleware(handler)
```

Security headers added:
- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: DENY`
- `X-XSS-Protection: 1; mode=block`
- `Referrer-Policy: strict-origin-when-cross-origin`

## Connect Interceptor Details

### `validate` (`connectrpc.com/validate`)
- Runs Protovalidate evaluation on request messages
- Automatically rejects requests that fail `buf.validate` field rules with `invalid_argument` error code

### `timeout.go`
- Applies `context.WithTimeout(ctx, 30s)` to every request
- Prevents runaway handlers from blocking indefinitely

### `ratelimit.go`
- Token bucket algorithm: 100 RPS, burst 200 (configurable via env)
- Rate limiting per IP or token

### `metrics.go`
- Prometheus counters: `rpc_requests_total{procedure, code}`
- Prometheus histograms: `rpc_request_duration_seconds{procedure}`

### `requestid.go`
- Generates UUID if no `x-request-id` header
- Propagates via context and response headers

### `recovery.go`
- Catches panics in handlers
- Logs stack trace via logger
- Returns `connect.CodeInternal` to client

### `logging.go`
- Structured logging of procedure, duration, status code
- Skips health check procedures for noise reduction

### `auth.go`
- Extracts `Authorization: Bearer <token>` header from Connect request spec
- Validates JWT signature and expiration
- Checks token against blacklist
- Sets `UserIDKey`, `RoleKey`, `EmailKey` in context
- **Public procedures** (skip auth): Login, Register, ForgotPassword, etc.
- **Admin procedures**: require `admin` or `super_admin` role

## Auth Context Keys

After auth interceptor, these values are available via procedure context:

```go
userID := ctx.Value(interceptors.UserIDKey).(string)
role   := ctx.Value(interceptors.RoleKey).(string)
email  := ctx.Value(interceptors.EmailKey).(string)
```

