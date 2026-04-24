# Infrastructure Utilities

Shared packages in `internal/utils/` — stateless, nil-safe, constructor-injected.

## Utility Catalog

### Auth & Security

| Package | Constructor | Purpose |
|---|---|---|
| `jwt.go` | `NewJWT(JWTConfig)` | JWT access/refresh token pair (golang-jwt v5) |
| `password.go` | (functions) | bcrypt hashing + verification |
| `totp.go` | `NewTwoFactorAuth(issuer, logger)` | TOTP 2FA (Google Authenticator compatible) + backup codes |
| `oauth.go` | `NewOAuth(cfg, logger)` | Google OAuth2 via Goth (redirect + callback flow) |
| `hibp.go` | (functions) | Have I Been Pwned password breach check (k-Anonymity API) |
| `geoip.go` | (functions) | IP geolocation via ip-api.com |
| `validators.go` | `RegisterCustomValidators()` | Phone, email, and custom field validators |

### Communication

| Package | Constructor | Purpose |
|---|---|---|
| `email.go` | `NewEmail(EmailConfig, logger)` | Email client (verification, reset, security alerts) |
| `sms.go` | `NewSMS(SMSConfig, logger)` | SMS gateway for OTP delivery |
| `notifications.go` | `NewNotificationService(logger)` | Push/in-app notification delivery |
| `alerts.go` | `NewAlertHelpers(notifier, config)` | Nil-safe alert wrappers |
| `webhook.go` | `NewWebhookManager(db, logger)` | Outbound webhook dispatch + circuit breaker |

### Payments & Financial

| Package | Constructor | Purpose |
|---|---|---|
| `payment_client.go` | `NewPaymentClient(cfg, logger)` | External payment API client |
| `qr_builder.go` | `NewQRBuilder(logger)` | QR code generation for payments |
| `ledger.go` | `NewLedgerClient(addr, cluster, logger)` | Financial ledger client (transfers, balances) |
| `ledger_stub.go` | — | Stub implementation when ledger is disabled |

### Infrastructure

| Package | Constructor | Purpose |
|---|---|---|
| `cache.go` | `NewCache()` | In-memory TTL cache (used for token blacklist, rate data) |
| `eventbus.go` | `NewEventBus()` | In-process pub/sub (9 event types) |
| `featureflags.go` | `NewFeatureFlagManager(db, logger)` | MongoDB-backed feature flags (30s in-memory refresh) |
| `cron.go` | `NewCronScheduler(logger)` | Named background job scheduler |
| `shutdown.go` | `NewShutdownCoordinator(logger)` | Ordered graceful shutdown (8 components) |
| `websocket.go` | `NewWebSocketHub(logger)` | Real-time WebSocket hub (Gorilla) |
| `metrics.go` | (functions) | Prometheus metric helpers |
| `slog.go` | `NewSlogLogger(name, level, env)` | Structured logger with color output |

### Resilience

| Package | Constructor | Purpose |
|---|---|---|
| `circuitbreaker.go` | `NewCircuitBreaker(config)` | Circuit breaker for external API calls |
| `retry.go` | `WithRetry(fn, config)` | Exponential backoff retry logic |
| `ratelimit.go` | (used via interceptors) | Token bucket rate limiter |

### Data

| Package | Constructor | Purpose |
|---|---|---|
| `ulid.go` | `NewULID()` | ULID generation (sortable, unique IDs) |
| `pagination.go` | (functions) | Cursor-based pagination helpers |
| `response.go` | (functions) | Standardized API response builders |
| `errors.go` | (functions) | Structured gRPC error helpers |

## Nil-Safety Pattern

All optional services are nil-safe:

```go
// In register.go — only create if configured
var email *utils.Email
if cfg.ResendAPIKey != "" {
    email = utils.NewEmail(utils.EmailConfig{...}, logger)
}

// In service — always check before use
if s.email != nil {
    s.email.SendVerification(user.Email, token)
}
```

Services that follow this pattern: `email`, `sms`, `notificationService`, `ledgerClient`, `paymentClient`, `wsHub`.

## Event Bus Events

```go
const (
    EventUserRegistered    = "user.registered"
    EventUserLogin         = "user.login"
    EventUserLogout        = "user.logout"
    EventPasswordChanged   = "user.password_changed"
    EventPasswordReset     = "user.password_reset"
    EventEmailVerified     = "user.email_verified"
    EventAccountDeleted    = "user.account_deleted"
    EventAccountLocked     = "user.account_locked"
    EventOAuthLogin        = "user.oauth_login"
)
```

## Cron Jobs

| Job | Interval | Function |
|---|---|---|
| `expired-session-cleanup` | 1 hour | `database.CleanupExpiredSessions` |
| `unverified-account-cleanup` | 6 hours | `database.CleanupUnverifiedAccounts` (>7 days) |
| `soft-delete-cleanup` | 24 hours | `database.CleanupSoftDeletedAccounts` (>90 days) |
| `audit-log-cleanup` | 7 days | `database.CleanupOldAuditLogs` (>1 year) |

## Shutdown Components (ordered)

1. `http-gateway` (5s)
2. `metrics-server` (3s)
3. `grpc-server` (5s, GracefulStop)
4. `cache` (1s)
5. `feature-flags` (1s)
6. `rate-limiter` (1s)
7. `mongodb` (5s)

## Feature Flags

Seeded at startup (idempotent):
- `google_oauth` → Enable Google OAuth login
- `two_factor_auth` → Enable two-factor authentication

Managed via `FeatureFlagManager`:
```go
featureFlags.IsEnabled(ctx, "google_oauth")  // bool
featureFlags.Set(ctx, "key", true, "description")
featureFlags.List(ctx)  // []FeatureFlag
```
