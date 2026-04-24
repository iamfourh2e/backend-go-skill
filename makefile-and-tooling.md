# Makefile & Dev Tooling

Build, run, test, and proto commands for the Go gRPC backend.

## Makefile Commands

```makefile
.PHONY: proto build run dev test stop restart clean deps tidy seed docker-build docker-up docker-down
```

### Development

| Command | Action | Details |
|---|---|---|
| `make dev` | Start full dev environment | tmux split: Air (backend) + bun dev (frontend) |
| `make stop` | Stop all services | Kills tmux session + processes on ports 50050, 8080, 5173 |
| `make restart` | Restart dev | `stop` + `dev` |

`make dev` creates a tmux split-pane session (`backend-dev`):
- **Top pane**: `air` (Go hot-reload on `:8080` + `:50050`)
- **Bottom pane**: `cd web && bun install && bun dev` (Vite on `:5173`)

Navigate panes: `Ctrl+B` then arrow keys. Kill: `make stop`.

### Build & Run

| Command | Action | Details |
|---|---|---|
| `make build` | Compile binary | `go build -o bin/server ./cmd` |
| `make run` | Build + run | `build` then `./bin/server` |
| `make tidy` | Tidy deps | `go mod tidy` |
| `make clean` | Remove artifacts | `rm -rf bin/ pb/ gen/` |

### Proto Generation

| Command | Action | Details |
|---|---|---|
| `make proto` | Full proto regen | Clean `pb/` + `docs/swagger/`, then `buf dep update` + `buf generate` |
| `make deps` | Install protoc plugins | `protoc-gen-go` + `protoc-gen-go-grpc` |

`make proto` flow:
```bash
rm -rf pb docs/swagger        # 1. Clean generated code
mkdir -p pb docs/swagger       # 2. Create output dirs
buf dep update                 # 3. Update dependency lock
buf generate                   # 4. Generate Go, gRPC, gateway, OpenAPI
```

### Database

| Command | Action | Details |
|---|---|---|
| `make seed` | Seed database | `go run ./cmd/seed` (standalone seeder) |

Note: Migrations run automatically on server startup via `MigrationRunner`.

### Testing

| Command | Action | Details |
|---|---|---|
| `make test` | Run all tests | `ruby test/all.rb` (integration tests) |
| `make test-health` | Health tests | `ruby test/health.rb` |
| `make test-auth` | Auth tests | `ruby test/auth.rb` |

### Docker

| Command | Action |
|---|---|
| `make docker-build` | `docker compose build` |
| `make docker-up` | `docker compose up -d` |
| `make docker-down` | `docker compose down` |

---

## Air (Hot Reload)

Config: `.air.toml`

```toml
[build]
  cmd = "go build -o ./tmp/main ./cmd"   # Build command
  entrypoint = ["./tmp/main"]            # Run binary
  delay = 1000                           # Wait 1s before rebuild
  kill_delay = "2s"                      # Wait 2s before killing old process
  include_ext = ["go", "toml", "yaml", "yml", "proto"]
  include_file = [".env"]
  exclude_dir = ["assets", "tmp", "vendor", "testdata", "node_modules", ".git", "pb", "docs", "web/node_modules"]
  exclude_regex = ["_test.go"]
```

**Key behaviors:**
- Watches: `.go`, `.toml`, `.yaml`, `.proto`, `.env` files
- Ignores: `pb/` (generated), `web/` (frontend), `node_modules/`, `_test.go`
- Rebuilds 1s after file change
- Clears screen on rebuild
- Sends interrupt (graceful shutdown) before kill

---

## Common Dev Workflows

### Starting fresh

```bash
# First time setup
go mod download
make deps          # Install protoc plugins
make proto         # Generate pb/ code
cp .env.example .env
# Edit .env with your values
make seed          # Seed database
make dev           # Start all services
```

### After proto changes

```bash
# 1. Edit proto file in proto/
# 2. Regenerate
make proto

# 3. Implement new RPCs in internal/modules/<module>/
# 4. Register in cmd/register.go + cmd/gateway.go
# 5. Air auto-reloads the Go server
```

### Adding a dependency

```bash
go get github.com/some/package
go mod tidy
# Air auto-rebuilds
```

### Debugging

```bash
# gRPC reflection (list services)
grpcurl -plaintext localhost:50050 list

# Describe a service
grpcurl -plaintext localhost:50050 describe <app>.<Service>

# Call an RPC
grpcurl -plaintext -d '{"email":"admin@example.com","password":"Pass!123"}' \
  localhost:50050 auth.AuthService/Login

# HTTP gateway
curl http://localhost:8080/health | jq
curl -H "Authorization: Bearer $TOKEN" http://localhost:8080/v1/resources | jq

# Check Swagger docs
# Open: http://localhost:8080/docs/swagger/<service>.swagger.json
```

---

## Ports Summary

| Service | Port | Started By |
|---|---|---|
| Go HTTP Gateway | `:8080` | Air (`make dev`) |
| Go gRPC Server | `:50050` | Air (`make dev`) |
| Prometheus Metrics | `:9090` | Air (`make dev`) |
| Vue Frontend (Vite) | `:5173` | `bun dev` (`make dev`) |
