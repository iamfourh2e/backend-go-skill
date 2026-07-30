# 🚀 backend-go — Go ConnectRPC Backend Skill

> An agent skill for **Claude Code**, **Codex CLI**, and compatible AI coding assistants.  
> Teaches the AI your Go ConnectRPC backend patterns so it writes code that fits your architecture — not generic boilerplate.

[![Skill Format](https://img.shields.io/badge/format-SKILL.md-blueviolet)](https://agentskills.io)
[![Compatible With](https://img.shields.io/badge/works%20with-Claude%20Code%20%7C%20Codex%20CLI-blue)](https://code.claude.com/docs/en/skills)
[![Database](https://img.shields.io/badge/database-MongoDB%20%7C%20PostgreSQL-green)](#database-support)
[![Transport](https://img.shields.io/badge/transport-ConnectRPC-orange)](https://connectrpc.com)
[![Language](https://img.shields.io/badge/language-Go%201.22%2B-00ADD8?logo=go)](https://go.dev)

---

## What This Skill Does

Without this skill, AI assistants generate Go code that ignores your project's conventions — wrong folder layout, inconsistent error handling, missing interceptor wiring, wrong migration approach.

With this skill loaded, the AI knows:

- **Exactly where each file goes** and why (`cmd/`, `internal/modules/`, `internal/utils/`)
- **The correct 3-file module layout** — `<module>.go` → `<module>_repo.go` → `<module>_service.go`
- **Which database you're using** (MongoDB or PostgreSQL) and applies the matching patterns
- **How interceptors chain together** — auth, rate limiting, metrics, tracing, recovery, protovalidate
- **How to wire a new module** end-to-end — proto → codegen → repo → service → register with `http.ServeMux`

---

## Quick Install

### Claude Code

```bash
# From your project root
claude skill add https://github.com/<your-username>/backend-go-skill
```

### Codex CLI

```bash
codex skill add https://github.com/<your-username>/backend-go-skill
```

### Manual

Copy the files into your project's `.skills/backend-go/` directory or reference the raw `SKILL.md` URL in your AI assistant's skill configuration.

---

## Features

| Feature | Detail |
|---|---|
| 🗂 **Folder structure** | Full annotated project tree with purpose per file |
| 🧱 **Module anatomy** | 3-file Repository-Service pattern with ConnectRPC code examples |
| 🗄 **MongoDB patterns** | Connect, indexes, CRUD, pagination, migrations, cleanup |
| 🐘 **PostgreSQL patterns** | pgx v5, golang-migrate, transactions, SQL pagination |
| 🔀 **DB-aware routing** | Say "use MongoDB" or "use PostgreSQL" — AI picks the right patterns |
| ⛓ **Interceptor chain** | Connect interceptors — auth, rate limit, metrics, recovery, protovalidate |
| 📡 **Proto & Buf** | buf.yaml, buf.gen.yaml, code generation, lint rules, conventions |
| ✅ **New module checklist** | Step-by-step: proto → codegen → repo → service → register in mux |
| 🔧 **Makefile & tooling** | Dev workflows, Air hot-reload, buf curl, cURL JSON POST |
| 🏗 **Infrastructure utils** | JWT, OAuth, TOTP, email, SMS, webhooks, event bus, feature flags |

---

## Database Support

This skill supports **two databases** — tell the AI which one you're using:

```
"Create an inventory module using MongoDB"
"Create an inventory module using PostgreSQL"
```

The AI will automatically apply the correct:
- Struct tags (`bson:` vs `db:`)
- Driver (`mongo.Collection` vs `pgxpool.Pool`)
- Index approach (`InitIndexes()` vs SQL migration files)
- Not-found detection (`mongo.ErrNoDocuments` vs `pgx.ErrNoRows`)
- Registration pattern in `cmd/register.go`

> **Default**: MongoDB (if no database is specified)

---

## Tech Stack Covered

| Layer | Technology |
|---|---|
| Language | Go 1.22+ |
| Transport | ConnectRPC (`connectrpc.com/connect`) |
| Database (primary) | MongoDB (Driver v1.17) |
| Database (alt) | PostgreSQL (pgx v5) |
| Proto tooling | Protocol Buffers v3, Buf CLI v2 |
| Validation | Protovalidate (`connectrpc.com/validate`) |
| Auth | JWT (golang-jwt v5) — access + refresh |
| OTP / 2FA | TOTP (pquerna/otp) |
| OAuth | Goth — Google provider |
| Metrics | Prometheus (client_golang) |
| WebSocket | Gorilla WebSocket |
| IDs | ULID (oklog/ulid v2) |
| Hot Reload | Air |
| Migrations (Mongo) | Custom `MigrationRunner` |
| Migrations (PG) | golang-migrate |

---

## Reference Docs

The skill lazy-loads these reference files on demand — the AI reads them only when relevant to your request:

| File | Contents |
|---|---|
| [`SKILL.md`](./SKILL.md) | Skill entry point — tech stack, module summary, key patterns |
| [`folder-structure.md`](./folder-structure.md) | Full annotated project tree |
| [`module-anatomy.md`](./module-anatomy.md) | 3-file module layout with complete code examples |
| [`database-patterns.md`](./database-patterns.md) | MongoDB + PostgreSQL CRUD, migrations, pagination, cleanup |
| [`infrastructure.md`](./infrastructure.md) | All shared utilities — auth, comms, resilience, data |
| [`interceptors.md`](./interceptors.md) | Full ConnectRPC interceptor chain |
| [`proto-and-buf.md`](./proto-and-buf.md) | Proto file conventions, Buf config, code generation |
| [`makefile-and-tooling.md`](./makefile-and-tooling.md) | Makefile commands, Air config, dev workflows |
| [`new-module-checklist.md`](./new-module-checklist.md) | End-to-end checklist for adding a new module |

---

## Example Usage

Once the skill is loaded, you can ask the AI things like:

```
"Add a new products module with MongoDB — CreateProduct, GetProduct, ListProducts RPCs"

"Create the PostgreSQL repository for the orders module following the project patterns"

"What interceptors does a new RPC go through before reaching my handler?"

"Show me how to wire the reports module into cmd/register.go using ConnectRPC"

"Write the proto file for a notifications service following this project's conventions"
```

---

## Key Patterns

1. **Repository-Service** — `<module>.go` (types) → `<module>_repo.go` (data) → `<module>_service.go` (ConnectRPC handlers)
2. **Constructor injection** — all dependencies passed explicitly, nil-safe optional services
3. **Proto-first** — proto is the source of truth; handlers and clients auto-generated via `protoc-gen-connect-go`
4. **Single HTTP Multiplexer** — ConnectRPC handlers mount directly into Go stdlib `net/http.ServeMux` on port `:8080`
5. **Interceptor chain** — cross-cutting concerns (auth, logging, metrics, validate) handled outside handlers
6. **Graceful shutdown** — `ShutdownCoordinator` with ordered component teardown
7. **Versioned migrations** — sequential, run-once, applied on startup
8. **Event-driven side effects** — `EventBus` decouples reactions from user actions
9. **Feature flags** — DB-backed with 30s in-memory refresh cache
10. **Generic pagination** — `database.Paginate[T]()` with typed results
11. **DB-agnostic repos** — same `Repository` interface regardless of backing database

---

## License

MIT — use freely, adapt to your project's conventions.

