# Backend Folder Structure

## Complete Tree

```
<appname>/
├── cmd/                                  # ── Application entrypoints
│   ├── server/
│   │   └── main.go                       # Server bootstrap (config → DB → utils → HTTP mux/h2c → Connect RPC → cron → shutdown)
│   ├── register.go                       # Module dependency wiring & ConnectRPC service handler registration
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
│   ├── interceptors/                     # ── ConnectRPC middleware chain
│   │   ├── chain.go                      # Interceptor chain wiring — Auth, RateLimit, Metrics, Recovery, Validate
│   │   ├── auth.go                       # JWT validation + token blacklist + public/admin procedure maps
│   │   ├── http.go                       # HTTP middleware (CORS, request ID, logging, security headers)
│   │   ├── logging.go                    # Structured request/response logging
│   │   ├── metrics.go                    # Prometheus counters + histograms
│   │   ├── ratelimit.go                  # Token bucket rate limiter
│   │   ├── recovery.go                   # Panic recovery → connect.CodeInternal error
│   │   ├── requestid.go                  # X-Request-ID generation/propagation
│   │   └── timeout.go                    # 30s request deadline
│   │
│   ├── modules/                          # ── Business domain modules
│   │   ├── auth/                         # Authentication & user management
│   │   │   ├── auth.go                   #   Types, constants, event names, feature flags
│   │   │   ├── auth_repo.go              #   MongoDB CRUD (users, sessions, trusted devices)
│   │   │   ├── auth_service.go           #   ConnectRPC handler implementation
│   │   │   └── audit.go                  #   Security audit logger
│   │   │
│   │   ├── billing/                      # Payment processing
│   │   │   ├── billing.go                #   Payment model, status constants, KHQR data
│   │   │   ├── billing_repo.go           #   Insert, FindByID, ListByCompany, CompletePayment
│   │   │   └── billing_service.go        #   KHQR generation, Bakong polling, WebSocket broadcast
│   │   │
│   │   ├── company/                      # Multi-tenant company/branch
│   │   │   ├── company.go                #   Company, Branch, Member models
│   │   │   ├── company_repo.go           #   CRUD + member invitation + branch management
│   │   │   └── company_service.go        #   Onboarding, branch creation, member roles
│   │   │
│   │   ├── health/                       # Health probes
│   │   │   └── health_service.go         #   Health, Ready, Live checks
│   │   └── ...                           # Other modules (businesstype, subscription, coupon, role, notification, activity)
│   │
│   └── utils/                            # ── Shared infrastructure (32 packages)
│       ├── alerts.go                     # Alert helpers (nil-safe)
│       ├── cron.go                       # CronScheduler: named background jobs
│       ├── jwt.go                        # JWT access/refresh token pair
│       ├── metrics.go                    # Application metrics tracker
│       ├── slog.go                       # Custom structured logger
│       └── ...                           # Other utilities
│
├── proto/                                # ── Protocol Buffer definitions (source of truth)
│   └── greet/v1/greet.proto              #   Proto service schemas
│
├── gen/                                  # ── Generated Go code (DO NOT EDIT)
│   └── greet/v1/
│       ├── greet.pb.go                   #   Message types (protoc-gen-go)
│       └── greetv1connect/
│           └── greet.connect.go          #   ConnectRPC handlers & clients (protoc-gen-connect-go)
│
├── buf.yaml                              # Buf module config (deps: protovalidate)
├── buf.gen.yaml                          # Buf code generation config (protoc-gen-go, protoc-gen-connect-go)
├── go.mod                                # Go module
├── Makefile                              # Build, run, proto, seed commands
├── .air.toml                             # Air hot-reload configuration
└── .env                                  # Environment variables
```

## Key Directories

### `cmd/` — Application Entry

Entrypoint flow for server bootstrap:

```
main.go ──→ Config → DB → Utils → http.ServeMux + h2c → Connect Handlers → Cron → Shutdown
                                         ↓
register.go ──→ For each module: InitIndexes → NewRepository → NewServer → xxxv1connect.NewXxxServiceHandler → mux.Handle
```

### `internal/modules/` — Business Logic

Each module is a self-contained package following the 3-file pattern:
1. `<module>.go` — Domain models and constants
2. `<module>_repo.go` — Data access layer (MongoDB / PostgreSQL)
3. `<module>_service.go` — ConnectRPC service handler implementation

### `proto/` → `gen/`

Proto files are the **source of truth**. Generated code goes to `gen/`:
```bash
make proto  # rm -rf gen/ → buf generate
```

Generates:
- `*.pb.go` — Message types and serialization
- `*v1connect/*.connect.go` — ConnectRPC handler interfaces, client stubs, and HTTP route patterns

