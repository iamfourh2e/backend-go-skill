# Backend Folder Structure

## Complete Tree

```
<appname>/
├── cmd/                                  # ── Application entrypoints
│   ├── main.go                           # Server bootstrap (config → DB → utils → gRPC → HTTP → cron → shutdown)
│   ├── register.go                       # Module dependency wiring & gRPC service registration
│   ├── gateway.go                        # HTTP gateway (gRPC-Gateway mux, CORS, OAuth, WebSocket, health)
│   └── seed/
│       └── main.go                       # Standalone database seeder
│
├── internal/                             # ── Private application code (Go convention: not importable by external packages)
│   ├── config/
│   │   └── config.go                     # Environment config struct + Load() + Validate()
│   │
│   ├── database/
│   │   ├── mongodb.go                    # MongoDB client (Connect, Disconnect, Collection, Ping)
│   │   ├── migration.go                  # MigrationRunner: versioned migration engine
│   │   ├── migrations.go                 # RegisterMigrations(): all migration definitions (indexes, seeds)
│   │   ├── cleanup.go                    # Cron cleanup jobs (sessions, unverified, soft-delete, audit)
│   │   └── paginate.go                   # Generic Paginate[T]() helper with PaginateResult
│   │
│   ├── errors/
│   │   └── errors.go                     # AppError type + factory functions (BadRequest, NotFound, etc.)
│   │
│   ├── interceptors/                     # ── gRPC middleware chain
│   │   ├── chain.go                      # NewServerWithInterceptors() — wires all interceptors
│   │   ├── auth.go                       # JWT validation + token blacklist + public/admin method maps
│   │   ├── http.go                       # HTTP middleware (CORS, request ID, logging, rate limit)
│   │   ├── logging.go                    # Structured request/response logging
│   │   ├── metrics.go                    # Prometheus counters + histograms
│   │   ├── ratelimit.go                  # Token bucket rate limiter (per-IP for HTTP, global for gRPC)
│   │   ├── recovery.go                   # Panic recovery → gRPC Internal error
│   │   ├── requestid.go                  # X-Request-ID generation/propagation
│   │   ├── subscription_guard.go         # Subscription tier enforcement per RPC
│   │   └── timeout.go                    # 30s request deadline
│   │
│   ├── modules/                          # ── Business domain modules
│   │   ├── auth/                         # Authentication & user management (32 RPCs)
│   │   │   ├── auth.go                   #   Types, constants, event names, feature flags
│   │   │   ├── auth_repo.go              #   MongoDB CRUD (users, sessions, trusted devices)
│   │   │   ├── auth_service.go           #   gRPC service implementation (74KB, 50+ methods)
│   │   │   └── audit.go                  #   Security audit logger (auth_audit_logs collection)
│   │   │
│   │   ├── billing/                      # Payment processing (7 RPCs)
│   │   │   ├── billing.go                #   Payment model, status constants, KHQR data
│   │   │   ├── billing_repo.go           #   Insert, FindByID, ListByCompany, CompletePayment
│   │   │   └── billing_service.go        #   KHQR generation, Bakong polling, WebSocket broadcast
│   │   │
│   │   ├── company/                      # Multi-tenant company/branch (21 RPCs)
│   │   │   ├── company.go                #   Company, Branch, Member models + UserLookup interface
│   │   │   ├── company_repo.go           #   CRUD + member invitation + branch management
│   │   │   └── company_service.go        #   Onboarding, branch creation, member roles
│   │   │
│   │   ├── businesstype/                 # Industry presets (9 RPCs)
│   │   │   ├── businesstype.go           #   28 industry types with pricing + module presets
│   │   │   ├── businesstype_repo.go      #   CRUD + SeedDefaults (idempotent)
│   │   │   └── businesstype_service.go   #   List, Get, Create, Update, Delete
│   │   │
│   │   ├── subscription/                 # Plan lifecycle (4 RPCs)
│   │   │   ├── subscription.go           #   Subscription model, plan durations, status calc
│   │   │   ├── subscription_repo.go      #   FindByBranch, Upsert, UpdateExpiry
│   │   │   └── subscription_service.go   #   Get, activate, check status
│   │   │
│   │   ├── coupon/                       # Coupon system (7 RPCs)
│   │   │   ├── coupon.go                 #   Coupon + Redemption models, types, validation
│   │   │   ├── coupon_repo.go            #   CRUD + FindByCode + usage tracking
│   │   │   └── coupon_service.go         #   Create, validate, redeem, list
│   │   │
│   │   ├── role/                         # RBAC (6 RPCs)
│   │   │   ├── role.go                   #   Role + Permission models
│   │   │   ├── role_repo.go              #   CRUD + permission management
│   │   │   └── role_service.go           #   Create, assign, check permissions
│   │   │
│   │   ├── currency/                     # Exchange rates (3 RPCs)
│   │   │   ├── currency.go               #   Currency + ExchangeRate models
│   │   │   ├── currency_repo.go          #   CRUD operations
│   │   │   └── currency_service.go       #   List, convert, update rates
│   │   │
│   │   ├── notification/                 # In-app notifications (4 RPCs)
│   │   │   ├── notification.go           #   Notification model + types
│   │   │   ├── notification_repo.go      #   Insert, List, MarkRead, Delete
│   │   │   └── notification_service.go   #   Send, list, mark read
│   │   │
│   │   ├── activity/                     # Activity logging (1 RPC)
│   │   │   ├── activity.go               #   ActivityLog model
│   │   │   ├── activity_repo.go          #   Insert, List
│   │   │   └── activity_service.go       #   List activities
│   │   │
│   │   └── health/                       # Health probes (3 RPCs)
│   │       └── health_service.go         #   Health, Ready, Live checks
│   │
│   └── utils/                            # ── Shared infrastructure (32 packages)
│       ├── alerts.go                     # Alert helpers (nil-safe)
│       ├── cache.go                      # In-memory TTL cache
│       ├── circuitbreaker.go             # Circuit breaker for external APIs
│       ├── cron.go                       # CronScheduler: named background jobs
│       ├── email.go                      # Email client (verification, reset, alerts)
│       ├── errors.go                     # Structured gRPC error helpers
│       ├── eventbus.go                   # In-process pub/sub
│       ├── featureflags.go               # DB-backed feature flags (30s refresh)
│       ├── geoip.go                      # IP geolocation
│       ├── hibp.go                       # Have I Been Pwned password check (k-Anonymity)
│       ├── jwt.go                        # JWT access/refresh token pair
│       ├── metrics.go                    # Application metrics tracker
│       ├── oauth.go                      # Google OAuth2 (Goth-based)
│       ├── pagination.go                 # Cursor-based pagination helpers
│       ├── password.go                   # bcrypt hashing + verification
│       ├── ratelimit.go                  # Token bucket rate limiter
│       ├── response.go                   # Standardized API responses
│       ├── retry.go                      # Exponential backoff retry
│       ├── shutdown.go                   # Graceful shutdown coordinator
│       ├── slog.go                       # Custom structured logger (color output)
│       ├── totp.go                       # TOTP 2FA with backup codes
│       ├── ulid.go                       # ULID generation for document IDs
│       ├── validators.go                 # Phone, email, custom validators
│       ├── webhook.go                    # Outbound webhook dispatch + circuit breaker
│       └── websocket.go                  # Real-time WebSocket hub
│
├── proto/                                # ── Protocol Buffer definitions (source of truth)
│   ├── auth.proto                        #   Auth & session RPCs
│   ├── company.proto                     #   Org/branch/member RPCs
│   ├── billing.proto                     #   Payment & billing RPCs
│   ├── role.proto                        #   RBAC RPCs
│   ├── subscription.proto                #   Plan/subscription RPCs
│   ├── notification.proto                #   Notification RPCs
│   ├── health.proto                      #   Health probe RPCs
│   └── activity.proto                    #   Audit activity RPCs
│
├── pb/                                   # ── Generated Go code (DO NOT EDIT)
│   └── *.pb.go, *_grpc.pb.go, *.gw.go   #   Generated by `buf generate`
│
├── docs/
│   └── swagger/                          # Generated OpenAPI v2 specs
│
├── test/                                 # Integration tests (Ruby scripts)
│
├── scripts/                              # Utility scripts
│
├── buf.yaml                              # Buf module config (deps: googleapis, protovalidate)
├── buf.gen.yaml                          # Buf code generation config (Go, gRPC, gateway, OpenAPI)
├── go.mod                                # Go module: "<appname>"
├── Makefile                              # Build, run, proto, seed, docker commands
├── .air.toml                             # Air hot-reload configuration
└── .env                                  # Environment variables
```

## Key Directories

### `cmd/` — Application Entry

Three main files that boot the server:

```
main.go ──→ Config → DB → Utils → gRPC Server → HTTP Gateway → Cron → Shutdown
                                        ↓
register.go ──→ For each module: InitIndexes → NewRepository → NewService → pb.Register*Server
                                        ↓
gateway.go ──→ gRPC-Gateway mux → CORS → OAuth routes → WebSocket → Health endpoints
```

### `internal/modules/` — Business Logic

Each module is a self-contained package. Modules **never import each other** — cross-module dependencies are resolved via:
- **Interface injection** (e.g., `company.UserLookup` interface bridged by `userLookupAdapter` in `register.go`)
- **Constructor parameters** (passing `*subscription.Repository` to `billing.NewBillingServiceServer`)

### `internal/utils/` — Shared Infrastructure

Stateless utilities and infrastructure clients. Every util follows:
- Constructor: `NewXxx(config, logger)` 
- Nil-safe: callers check `if s.email != nil` before use
- Zero external state: no globals, no init()

### `proto/` → `pb/`

Proto files are the **source of truth**. Generated code goes to `pb/`:
```bash
make proto  # rm -rf pb/ → buf generate
```

Generates:
- `*.pb.go` — Message types
- `*_grpc.pb.go` — gRPC server/client interfaces
- `*.pb.gw.go` — gRPC-Gateway HTTP handlers
- `docs/swagger/*.json` — OpenAPI specs

## Collection Names

Each module defines its MongoDB collection names as constants:

| Module | Collections |
|---|---|
| auth | `users`, `sessions`, `trusted_devices` |
| billing | `payments` |
| company | `companies`, `branches`, `members` |
| subscription | `subscriptions` |
| role | `roles` |
| notification | `notifications` |
| activity | `activities` |
| health | (none — stateless) |
| database | `migrations` (migration tracking) |
