# Makefile & Dev Tooling

Build, run, test, and proto commands for the Go ConnectRPC backend.

## Makefile Commands

```makefile
.PHONY: proto build run dev test stop restart clean deps tidy seed docker-build docker-up docker-down
```

### Development

| Command | Action | Details |
|---|---|---|
| `make dev` | Start full dev environment | tmux split: Air (backend) + bun dev (frontend) |
| `make stop` | Stop all services | Kills tmux session + processes on ports 8080, 5173 |
| `make restart` | Restart dev | `stop` + `dev` |

`make dev` creates a tmux split-pane session (`backend-dev`):
- **Top pane**: `air` (Go hot-reload on `:8080`)
- **Bottom pane**: `cd web && bun install && bun dev` (Vite on `:5173`)

Navigate panes: `Ctrl+B` then arrow keys. Kill: `make stop`.

### Build & Run

| Command | Action | Details |
|---|---|---|
| `make build` | Compile binary | `go build -o bin/server ./cmd/server` |
| `make run` | Build + run | `build` then `./bin/server` |
| `make tidy` | Tidy deps | `go mod tidy` |
| `make clean` | Remove artifacts | `rm -rf bin/ gen/` |

### Proto Generation

| Command | Action | Details |
|---|---|---|
| `make proto` | Full proto regen | Clean `gen/`, then `buf dep update` + `buf generate` |
| `make deps` | Install protoc plugins | `protoc-gen-go` + `protoc-gen-connect-go` |

`make proto` flow:
```bash
rm -rf gen                    # 1. Clean generated code
mkdir -p gen                  # 2. Create output dir
buf dep update                # 3. Update dependency lock
buf generate                  # 4. Generate Go ConnectRPC handlers & models
```

### Database

| Command | Action | Details |
|---|---|---|
| `make seed` | Seed database | `go run ./cmd/seed` (standalone seeder) |

Note: Migrations run automatically on server startup via `MigrationRunner`.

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
  cmd = "go build -o ./tmp/main ./cmd/server"   # Build command
  entrypoint = ["./tmp/main"]                  # Run binary
  delay = 1000                                 # Wait 1s before rebuild
  kill_delay = "2s"                            # Wait 2s before killing old process
  include_ext = ["go", "toml", "yaml", "yml", "proto"]
  include_file = [".env"]
  exclude_dir = ["assets", "tmp", "vendor", "testdata", "node_modules", ".git", "gen", "docs", "web/node_modules"]
  exclude_regex = ["_test.go"]
```

---

## Common Dev Workflows

### Starting fresh

```bash
# First time setup
go mod download
make deps          # Install protoc plugins (protoc-gen-go, protoc-gen-connect-go)
make proto         # Generate gen/ code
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
# 4. Register in cmd/register.go
# 5. Air auto-reloads the Go server
```

### Debugging & Verification

```bash
# Connect Protocol (JSON POST) via cURL
curl --header "Content-Type: application/json" \
  --data '{"name": "Jane"}' \
  http://localhost:8080/greet.v1.GreetService/Greet

# Connect RPC via buf curl
buf curl --schema ./greet/v1/greet.proto \
  --data '{"name": "Jane"}' \
  http://localhost:8080/greet.v1.GreetService/Greet

# gRPC Protocol via buf curl
buf curl --schema ./greet/v1/greet.proto \
  --protocol grpc --http2-prior-knowledge \
  --data '{"name": "Jane"}' \
  http://localhost:8080/greet.v1.GreetService/Greet
```

---

## Ports Summary

| Service | Port | Protocol | Started By |
|---|---|---|---|
| Go ConnectRPC Server | `:8080` | HTTP / HTTP/2 (h2c) | Air (`make dev`) |
| Prometheus Metrics | `:9090` | HTTP | Air (`make dev`) |
| Web Frontend (Vite) | `:5173` | HTTP | `bun dev` (`make dev`) |

