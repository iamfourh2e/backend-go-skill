# Protocol Buffers & Buf

This backend uses **Buf CLI v2** for proto management — linting, dependency resolution, and code generation across Go and Dart.

## Config Files

```
<appname>/
├── buf.yaml              # Module config: deps, lint rules, breaking rules
├── buf.gen.yaml          # Go code generation (pb/, docs/swagger/)
├── buf.lock              # Locked dependency versions (DO NOT EDIT)
├── proto/                # Source proto files (11 services)
│   ├── auth.proto
│   ├── billing.proto
│   ├── businesstype.proto
│   ├── company.proto
│   ├── coupon.proto
│   ├── currency.proto
│   ├── health.proto
│   ├── notification.proto
│   ├── role.proto
│   ├── subscription.proto
│   └── activity.proto
├── pb/                   # Generated Go code (DO NOT EDIT)
│   ├── *.pb.go           # Message types
│   ├── *_grpc.pb.go      # gRPC server/client interfaces
│   └── *.pb.gw.go        # gRPC-Gateway HTTP handlers
└── docs/swagger/         # Generated OpenAPI v2 specs
```

### `buf.yaml` — Module Configuration

```yaml
version: v2
modules:
  - path: proto             # Proto source directory
deps:
  - buf.build/googleapis/googleapis       # google.api.http annotations
  - buf.build/grpc-ecosystem/grpc-gateway # openapiv2 swagger annotations
  - buf.build/bufbuild/protovalidate      # buf.validate field rules
lint:
  use:
    - STANDARD
  except:
    - FIELD_LOWER_SNAKE_CASE         # We use camelCase in some fields
    - PACKAGE_DIRECTORY_MATCH        # Package ≠ directory for flat layout
    - PACKAGE_VERSION_SUFFIX         # No v1/ versioning (yet)
    - RPC_REQUEST_STANDARD_NAME      # Shared request types across RPCs
    - RPC_RESPONSE_STANDARD_NAME     # Shared response types across RPCs
    - PACKAGE_SAME_DIRECTORY         # Multiple packages in proto/
    - RPC_REQUEST_RESPONSE_UNIQUE    # Some RPCs share message types
    - DIRECTORY_SAME_PACKAGE         # All protos in flat proto/ dir
breaking:
  use:
    - FILE                           # FILE-level breaking change detection
```

### `buf.gen.yaml` — Code Generation

```yaml
version: v2
plugins:
  # Go message types → pb/*.pb.go
  - remote: buf.build/protocolbuffers/go
    out: pb
    opt: paths=source_relative

  # gRPC server/client interfaces → pb/*_grpc.pb.go
  - remote: buf.build/grpc/go
    out: pb
    opt: paths=source_relative

  # gRPC-Gateway HTTP handlers → pb/*.pb.gw.go
  - remote: buf.build/grpc-ecosystem/gateway
    out: pb
    opt: paths=source_relative

  # OpenAPI v2 specs → docs/swagger/*.json
  - remote: buf.build/grpc-ecosystem/openapiv2
    out: docs/swagger
```

### Mobile — `mobile/buf.gen.dart.yaml`

Separate config for Dart proto generation:

```yaml
version: v2
plugins:
  - remote: buf.build/protocolbuffers/dart
    out: lib/pb
    opt:
      - grpc
```

## Generated Output

Per proto file, **3 Go files** are generated:

| File | Plugin | Contents |
|---|---|---|
| `<service>.pb.go` | `protocolbuffers/go` | Message types, enums, marshal/unmarshal |
| `<service>_grpc.pb.go` | `grpc/go` | Server interface, client stub, registration func |
| `<service>.pb.gw.go` | `grpc-ecosystem/gateway` | HTTP handler, path mapping, request/response conversion |

**Total**: 33 generated files in `pb/` (11 services × 3 files)

---

## Proto File Structure

Every proto file follows a consistent template:

```protobuf
syntax = "proto3";

package <module>;                              // Module-level package

option go_package = "<appname>/pb;pb";           // All Go code → pb package

// ── Imports ─────────────────────────────────────────────────────────────
import "buf/validate/validate.proto";          // Field validation rules
import "google/api/annotations.proto";         // HTTP route mapping
import "google/protobuf/timestamp.proto";      // Timestamp type
import "protoc-gen-openapiv2/options/annotations.proto";  // Swagger docs

// ── Swagger Metadata ────────────────────────────────────────────────────
option (grpc.gateway.protoc_gen_openapiv2.options.openapiv2_swagger) = {
  info: {
    title: "<Service> API";
    version: "1.0";
    description: "...";
    contact: { name: "<Team Name>"; email: "support@example.com"; };
  };
  tags: { name: "<Tag>"; description: "..."; };
  schemes: [HTTP, HTTPS];
  consumes: "application/json";
  produces: "application/json";
  security_definitions: {
    security: {
      key: "BearerAuth";
      value: { type: TYPE_API_KEY; in: IN_HEADER; name: "Authorization"; };
    }
  };
  security: { security_requirement: { key: "BearerAuth"; value: {}; } };
};

// ── Service ─────────────────────────────────────────────────────────────
service <Module>Service {
  rpc <Method>(<Request>) returns (<Response>) {
    option (google.api.http) = { get: "/v1/<resource>/{id}" };
    option (grpc.gateway.protoc_gen_openapiv2.options.openapiv2_operation) = {
      summary: "..."; description: "..."; tags: "<Tag>";
    };
  }
}

// ── Shared Messages (Info types) ────────────────────────────────────────
message <Resource>Info {
  string id = 1;
  // ... fields with swagger annotations
  google.protobuf.Timestamp createdAt = N;
}

// ── Request / Response Messages ─────────────────────────────────────────
message <Method>Request {
  string id = 1 [(buf.validate.field).string.min_len = 1];
}
message <Method>Response {
  <Resource>Info <resource> = 1;
  string message = 2;
}
```

---

## Conventions

### Package & Go Package

```protobuf
package billing;                        // Proto package = module name
option go_package = "<appname>/pb;pb";    // All services share one Go package
```

All 11 services generate into the **same `pb` package** — no sub-packages.

### HTTP Route Mapping

```protobuf
option (google.api.http) = {
  // GET with path params
  get: "/companies/{companyId}/branches/{branchId}/activities"

  // POST with body
  post: "/companies/{companyId}/branches/{branchId}/payments"
  body: "*"
};
```

Route patterns:
- Resource-based: `/companies/{companyId}/branches/{branchId}/...`
- Action-based: `/payments/{paymentId}/cancel`
- Nested: parent → child hierarchy in URL

### Field Validation (buf.validate)

```protobuf
// Required string (min length)
string id = 1 [(buf.validate.field).string.min_len = 1];

// Enum-like validation
string plan = 2 [(buf.validate.field).string = {in: ["monthly", "semi_annual", "annual"]}];

// Range validation
int32 page = 3 [(buf.validate.field).int32.gte = 0];
int32 pageSize = 4 [(buf.validate.field).int32 = {gte: 0, lte: 50}];
```

### Swagger Field Documentation

```protobuf
string status = 6 [(grpc.gateway.protoc_gen_openapiv2.options.openapiv2_field) = {
  description: "Status: pending, completed, failed, expired, cancelled"
}];
```

### Public Endpoints (no auth)

```protobuf
option (grpc.gateway.protoc_gen_openapiv2.options.openapiv2_operation) = {
  summary: "Health check";
  security: {};  // Empty security = public
};
```

### Server Streaming

```protobuf
rpc WatchPaymentStatus(WatchPaymentStatusRequest) returns (stream PaymentStatusEvent) {
  option (google.api.http) = { get: "/payments/{paymentId}/watch" };
};
```

Over HTTP gateway, streaming RPCs return **newline-delimited JSON chunks** (chunked transfer encoding).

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
| Embedded data | `KHQRData` (nested in PaymentInfo) |
| Stream event | `PaymentStatusEvent` |

---

## Commands

```bash
# Full regeneration (clean → generate)
make proto
# Equivalent to: rm -rf pb docs/swagger && mkdir -p pb docs/swagger && buf dep update && buf generate

# Lint proto files
buf lint

# Check for breaking changes (against git HEAD)
buf breaking --against '.git#branch=main'

# Update deps lock file
buf dep update

# Generate only (without clean)
buf generate

# Format proto files
buf format -w
```

## RPC Count Summary

| Proto File | Service | RPCs | Streaming |
|---|---|---|---|
| `auth.proto` | AuthService | 32 | — |
| `company.proto` | CompanyService | 21 | — |
| `businesstype.proto` | BusinessTypeService | 9 | — |
| `billing.proto` | BillingService | 7 | 1 (WatchPaymentStatus) |
| `coupon.proto` | CouponService | 7 | — |
| `role.proto` | RoleService | 6 | — |
| `subscription.proto` | SubscriptionService | 4 | — |
| `notification.proto` | NotificationService | 4 | — |
| `health.proto` | HealthService | 3 | — |
| `currency.proto` | CurrencyService | 3 | — |
| `activity.proto` | ActivityService | 1 | — |
| **Total** | **11 services** | **97** | **1** |
