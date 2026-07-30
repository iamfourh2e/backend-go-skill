---
name: backend-go
description: Go ConnectRPC backend patterns for a multi-tenant SaaS platform. Supports MongoDB and PostgreSQL — detect which database the user mentions and apply the matching patterns from database-patterns.md. Default to MongoDB if unspecified.
---

# Backend Go Skill

Comprehensive guide for working with a **Go ConnectRPC backend** — a multi-tenant SaaS platform using the Repository-Service pattern with modular business domains, shared utility packages, and standard `net/http` routing supporting Connect, gRPC, and gRPC-Web protocols natively.

## Tech Stack

| Layer | Technology | Version |
|---|---|---|
| Language | Go | 1.22+ |
| Transport | ConnectRPC | connectrpc.com/connect v1.18+ |
| Database | MongoDB | Driver v1.17 |
| Database *(alt)* | PostgreSQL | pgx v5 / sqlx |
| Proto | Protocol Buffers v3 | Buf CLI v2 |
| Validation | Protovalidate | connectrpc.com/validate |
| Auth | JWT (golang-jwt v5) | Access + Refresh |
| Metrics | Prometheus | client_golang v1.20 |
| WebSocket | Gorilla WebSocket | v1.5 |
| OTP | TOTP (pquerna/otp) | Google Authenticator |
| Email | Resend | v2.13 |
| IDs | ULID (oklog/ulid v2) | Sortable, unique |
| OAuth | Goth | Google provider |
| Hot Reload | Air | `.air.toml` |

## Quick Reference

| Topic | File |
|---|---|
| Folder structure | [folder-structure.md](./folder-structure.md) |
| Module anatomy | [module-anatomy.md](./module-anatomy.md) |
| Infrastructure utils | [infrastructure.md](./infrastructure.md) |
| Interceptor chain | [interceptors.md](./interceptors.md) |
| Database patterns | [database-patterns.md](./database-patterns.md) |
| Proto & Buf | [proto-and-buf.md](./proto-and-buf.md) |
| Makefile & dev tooling | [makefile-and-tooling.md](./makefile-and-tooling.md) |
| Adding a new module | [new-module-checklist.md](./new-module-checklist.md) |

## Module Summary

Modules vary per project. Each module follows the same 3-file layout with an `InitIndexes` + `NewRepository` + `NewService` pattern. Common core modules include:

| Module | Responsibility |
|---|---|
| **auth** | User accounts, JWT, 2FA, OAuth, sessions, trusted devices |
| **company** | Multi-tenant organization/branch/member management |
| **billing** | Payment processing, webhooks, subscription billing |
| **role** | RBAC role/permission management |
| **subscription** | Plan lifecycle, branch-scoped subscriptions |
| **notification** | In-app notification delivery |
| **health** | Health/readiness/liveness probes |
| **activity** | Audit activity logging |

## Entrypoints

| File | Purpose |
|---|---|
| `cmd/main.go` | Server bootstrap — config, DB, utilities, Connect RPC server, HTTP mux, cron, shutdown |
| `cmd/register.go` | Module dependency wiring — creates repos, services, registers Connect handlers with `http.ServeMux` |
| `cmd/seed/main.go` | Database seeder (standalone) |

## Ports

| Port | Protocol | Purpose |
|---|---|---|
| `8080` | HTTP / HTTP/2 (h2c) | ConnectRPC API (Connect, gRPC, gRPC-Web, and JSON REST) |
| `9090` | HTTP | Prometheus metrics |

## Multi-Protocol Support

ConnectRPC handlers mounted on `http.ServeMux` automatically support three wire protocols on a single port (`:8080`):

| Protocol | Transport | Clients / Tools | Usage |
|---|---|---|---|
| **Connect Protocol** | HTTP/1.1 or HTTP/2 | Connect Go client, `buf curl`, Web browsers | Default lightweight protocol for web & microservices |
| **Pure gRPC** | HTTP/2 (h2c / TLS) | `grpc-go`, `grpcurl`, `buf curl --protocol grpc` | Interoperable with native gRPC backends and tools |
| **gRPC-Web** | HTTP/1.1 or HTTP/2 | `grpc-web` JS/TS frontends | Direct browser calls without Envoy proxy |
| **HTTP JSON REST** | HTTP/1.1 POST | `curl`, Postman, standard HTTP clients | Simple JSON payloads with `Content-Type: application/json` |

## Key Patterns

1. **Repository-Service** — Every module follows `<module>.go` (types) → `<module>_repo.go` (data access) → `<module>_service.go` (business logic + Connect RPC handlers)
2. **Constructor injection** — All dependencies passed explicitly, nil-safe
3. **Proto-first** — Proto is source of truth; Connect handlers and clients generated via `protoc-gen-connect-go`
4. **Single HTTP Multiplexer** — ConnectRPC handlers mount directly into Go stdlib `net/http.ServeMux` with h2c / `http.Protocols`
5. **Interceptor chain** — Connect interceptors for cross-cutting concerns (`connect.WithInterceptors`, `connectrpc.com/validate`)
6. **Graceful shutdown** — `ShutdownCoordinator` manages ordered teardown of components
7. **Versioned migrations** — `MigrationRunner` (MongoDB) or `golang-migrate` (PostgreSQL) with sequential version numbers
8. **Event-driven side effects** — `EventBus` for decoupled reactions to user actions
9. **Feature flags** — DB-backed with 30s in-memory refresh
10. **Generic pagination** — `database.Paginate[T]()` for typed paginated queries
11. **DB-agnostic repositories** — The Repository interface is the same regardless of whether the backing store is MongoDB or PostgreSQL; only the implementation changes


