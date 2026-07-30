# Protocol Buffers & Buf

This backend uses **Buf CLI v2** for proto management — linting, dependency resolution, and ConnectRPC code generation across Go and web/mobile clients.

## Config Files

```
<appname>/
├── buf.yaml              # Module config: deps, lint rules, breaking rules
├── buf.gen.yaml          # Go ConnectRPC code generation (gen/)
├── buf.lock              # Locked dependency versions (DO NOT EDIT)
├── proto/                # Source proto files (11 services)
│   └── greet/v1/greet.proto
└── gen/                  # Generated Go code (DO NOT EDIT)
    └── greet/v1/
        ├── greet.pb.go               # Message types (protoc-gen-go)
        └── greetv1connect/
            └── greet.connect.go      # Handlers & clients (protoc-gen-connect-go)
```

### `buf.yaml` — Module Configuration

```yaml
version: v2
modules:
  - path: proto             # Proto source directory
deps:
  - buf.build/bufbuild/protovalidate      # buf.validate field rules
lint:
  use:
    - STANDARD
  except:
    - FIELD_LOWER_SNAKE_CASE         # We use camelCase in some fields
    - PACKAGE_DIRECTORY_MATCH        # Package ≠ directory for flat layout
    - RPC_REQUEST_STANDARD_NAME      # Shared request types across RPCs
    - RPC_RESPONSE_STANDARD_NAME     # Shared response types across RPCs
    - RPC_REQUEST_RESPONSE_UNIQUE    # Some RPCs share message types
breaking:
  use:
    - FILE                           # FILE-level breaking change detection
```

### `buf.gen.yaml` — Code Generation

```yaml
version: v2
plugins:
  # Go message types → gen/*.pb.go
  - local: [go, tool, protoc-gen-go]
    out: gen
    opt: paths=source_relative

  # ConnectRPC server handlers & clients → gen/*connect/*.connect.go
  - local: [go, tool, protoc-gen-connect-go]
    out: gen
    opt:
      - paths=source_relative
      - simple
managed:
  enabled: true
  override:
    - file_option: go_package_prefix
      value: <appname>/gen
  disable:
    - file_option: go_package
      module: buf.build/bufbuild/protovalidate
```

---

## Generated Output

Per proto file, **2 Go artifacts** are generated:

| File | Plugin | Contents |
|---|---|---|
| `<service>.pb.go` | `protoc-gen-go` | Message types, enums, marshal/unmarshal |
| `<service>v1connect/<service>.connect.go` | `protoc-gen-connect-go` | Handler interface, client stub, HTTP route path (`New<Service>Handler`, `New<Service>Client`) |

---

## Proto File Structure

Every proto file follows a consistent template with Protovalidate:

```protobuf
syntax = "proto3";

package greet.v1;

import "buf/validate/validate.proto";          // Field validation rules
import "google/protobuf/timestamp.proto";      // Timestamp type

// ── Service ─────────────────────────────────────────────────────────────
service GreetService {
  rpc Greet(GreetRequest) returns (GreetResponse) {}
}

// ── Request / Response Messages ─────────────────────────────────────────
message GreetRequest {
  string name = 1 [(buf.validate.field).string = {
    min_len: 1,
    max_len: 50
  }];
}

message GreetResponse {
  string greeting = 1;
}
```

---

## Conventions

### Field Validation (buf.validate)

```protobuf
// Required string (min length)
string id = 1 [(buf.validate.field).string.min_len = 1];

// String enum-like validation
string plan = 2 [(buf.validate.field).string = {in: ["monthly", "semi_annual", "annual"]}];

// Range validation
int32 page = 3 [(buf.validate.field).int32.gte = 0];
int32 pageSize = 4 [(buf.validate.field).int32 = {gte: 0, lte: 50}];
```

### Server Streaming

```protobuf
rpc WatchPaymentStatus(WatchPaymentStatusRequest) returns (stream PaymentStatusEvent) {}
```

Over ConnectRPC, streaming RPCs are natively handled over HTTP/1.1 or HTTP/2 using standard chunked responses or server-sent events.

### Pagination Pattern

```protobuf
message ListRequest {
  string parentId = 1 [(buf.validate.field).string.min_len = 1];
  int32 page = 2 [(buf.validate.field).int32.gte = 0];
  int32 pageSize = 3 [(buf.validate.field).int32 = {gte: 0, lte: 50}];
  string filter = 4;   // Optional filter
}

message ListResponse {
  repeated ResourceInfo items = 1;
  int32 totalCount = 2;
  int32 page = 3;
  int32 pageSize = 4;
}
```

### Message Naming

| Pattern | Example |
|---|---|
| Info message (shared) | `PaymentInfo`, `SubscriptionInfo`, `ActivityEntry` |
| Request | `CreatePaymentRequest`, `GetPaymentRequest` |
| Response | `CreatePaymentResponse`, `GetPaymentResponse` |
| Stream event | `PaymentStatusEvent` |

---

## Client Invocation (Connect vs Pure gRPC)

ConnectRPC generated clients (`New<Service>Client`) can make calls using either Connect protocol or pure gRPC protocol out of the box using standard Go `http.Client`:

```go
package main

import (
    "context"
    "log"
    "net/http"

    greetv1 "<appname>/gen/greet/v1"
    "<appname>/gen/greet/v1/greetv1connect"

    "connectrpc.com/connect"
)

func main() {
    ctx := context.Background()

    // ── 1. Default Connect Protocol Client ──────────────────────────────────
    connectClient := greetv1connect.NewGreetServiceClient(
        http.DefaultClient,
        "http://localhost:8080",
    )
    res, err := connectClient.Greet(ctx, &greetv1.GreetRequest{Name: "Jane"})
    if err != nil {
        log.Fatal(err)
    }
    log.Println("Connect Response:", res.Greeting)

    // ── 2. Pure gRPC Protocol Client ────────────────────────────────────────
    grpcClient := greetv1connect.NewGreetServiceClient(
        http.DefaultClient,
        "http://localhost:8080",
        connect.WithGRPC(), // Forces pure gRPC wire protocol
    )
    res, err = grpcClient.Greet(ctx, &greetv1.GreetRequest{Name: "Jane"})
    if err != nil {
        log.Fatal(err)
    }
    log.Println("Pure gRPC Response:", res.Greeting)
}
```

---

## Commands

```bash
# Install tool binaries in current Go module
go get -tool google.golang.org/protobuf/cmd/protoc-gen-go@latest
go get -tool connectrpc.com/connect/cmd/protoc-gen-connect-go@latest
go get connectrpc.com/connect
go get connectrpc.com/validate
go get buf.build/go/protovalidate

# Full regeneration (clean → generate)
make proto
# Equivalent to: rm -rf gen && buf dep update && buf generate

# Lint proto files
buf lint

# Check for breaking changes (against git HEAD)
buf breaking --against '.git#branch=main'

# Update deps lock file
buf dep update

# Test Connect protocol with buf curl
buf curl --schema ./greet/v1/greet.proto \
  --data '{"name": "Jane"}' \
  http://localhost:8080/greet.v1.GreetService/Greet

# Test pure gRPC protocol with buf curl
buf curl --schema ./greet/v1/greet.proto \
  --protocol grpc --http2-prior-knowledge \
  --data '{"name": "Jane"}' \
  http://localhost:8080/greet.v1.GreetService/Greet

# Test standard HTTP JSON client (cURL / Postman / fetch)
curl --header "Content-Type: application/json" \
  --data '{"name": "Jane"}' \
  http://localhost:8080/greet.v1.GreetService/Greet
```


