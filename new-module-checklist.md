# New Module Checklist

Step-by-step guide to adding a new backend module.

## Prerequisites

- Module name chosen (lowercase, single word, e.g., `inventory`)
- Proto service and RPCs designed
- **Database chosen** — MongoDB *or* PostgreSQL (mention which; default is MongoDB)
  - MongoDB: collection name(s) identified
  - PostgreSQL: table name(s) and schema designed

---

## Step 1: Define Proto

Create `proto/<module>.proto`:

```protobuf
syntax = "proto3";

package <module>;

option go_package = "<appname>/pb";

import "google/api/annotations.proto";
import "google/protobuf/timestamp.proto";

service InventoryService {
  rpc CreateItem(CreateItemRequest) returns (CreateItemResponse) {
    option (google.api.http) = {
      post: "/v1/inventory/items"
      body: "*"
    };
  }

  rpc GetItem(GetItemRequest) returns (GetItemResponse) {
    option (google.api.http) = {
      get: "/v1/inventory/items/{item_id}"
    };
  }
}

message CreateItemRequest {
  string name = 1;
  string branch_id = 2;
  int64 price = 3;
}

message CreateItemResponse {
  ItemInfo item = 1;
  string message = 2;
}

// ... more messages
```

## Step 2: Generate Code

```bash
make proto
# Generates: pb/inventory.pb.go, pb/inventory_grpc.pb.go, pb/inventory.pb.gw.go
```

## Step 3: Create Module Package

Create `internal/modules/inventory/`:

### 3a. Domain File — `inventory.go`

The domain file is **identical regardless of database**. Use `bson` tags for MongoDB, `db` tags for PostgreSQL, or both:

```go
package inventory

import "time"

// MongoDB: collection constant
const ItemsCollection = "items"
// PostgreSQL: table constant
const ItemsTable = "items"

const (
    ItemActive   = "active"
    ItemInactive = "inactive"
)

type Item struct {
    ID        string    `bson:"_id"   db:"id"`
    TenantID  string    `bson:"tenantId" db:"tenant_id"`
    Name      string    `bson:"name"  db:"name"`
    Price     int64     `bson:"price" db:"price"`
    Status    string    `bson:"status" db:"status"`
    CreatedAt time.Time `bson:"createdAt" db:"created_at"`
    UpdatedAt time.Time `bson:"updatedAt" db:"updated_at"`
}
```

> If you are only using one database, include only the relevant struct tags.

### 3b. Repository — `inventory_repo.go`

> **Choose the variant that matches your database.** See [database-patterns.md](./database-patterns.md) for full pattern details.

#### Option A — MongoDB

```go
package inventory

import (
    "context"
    "time"

    "<appname>/internal/database"
    "<appname>/internal/utils"

    "go.mongodb.org/mongo-driver/bson"
    "go.mongodb.org/mongo-driver/mongo"
)

type Repository struct {
    col *mongo.Collection
}

func NewRepository(db *database.MongoDB) *Repository {
    return &Repository{col: db.Database.Collection(ItemsCollection)}
}

// InitIndexes — called in register.go before NewRepository
func InitIndexes(ctx context.Context, db *database.MongoDB) error {
    col := db.Database.Collection(ItemsCollection)
    indexes := []mongo.IndexModel{
        {Keys: bson.D{{Key: "tenantId", Value: 1}, {Key: "createdAt", Value: -1}}},
    }
    _, err := col.Indexes().CreateMany(ctx, indexes)
    return err
}

func (r *Repository) Insert(ctx context.Context, item *Item) error {
    if item.ID == "" {
        item.ID = utils.NewULID()
    }
    now := time.Now()
    if item.CreatedAt.IsZero() {
        item.CreatedAt = now
    }
    item.UpdatedAt = now
    _, err := r.col.InsertOne(ctx, item)
    return err
}

func (r *Repository) FindByID(ctx context.Context, id string) (*Item, error) {
    var item Item
    err := r.col.FindOne(ctx, bson.M{"_id": id}).Decode(&item)
    if err != nil {
        if err == mongo.ErrNoDocuments {
            return nil, nil
        }
        return nil, err
    }
    return &item, nil
}
```

#### Option B — PostgreSQL

> No `InitIndexes()` needed — indexes live in SQL migration files.

```go
package inventory

import (
    "context"
    "errors"
    "time"

    "<appname>/internal/database"
    "<appname>/internal/utils"

    "github.com/jackc/pgx/v5"
)

type Repository struct {
    db *database.PostgresDB
}

func NewRepository(db *database.PostgresDB) *Repository {
    return &Repository{db: db}
}

func (r *Repository) Insert(ctx context.Context, item *Item) error {
    if item.ID == "" {
        item.ID = utils.NewULID()
    }
    now := time.Now()
    if item.CreatedAt.IsZero() {
        item.CreatedAt = now
    }
    item.UpdatedAt = now
    _, err := r.db.Pool.Exec(ctx,
        `INSERT INTO items (id, tenant_id, name, price, status, created_at, updated_at)
         VALUES ($1, $2, $3, $4, $5, $6, $7)`,
        item.ID, item.TenantID, item.Name, item.Price, item.Status, item.CreatedAt, item.UpdatedAt,
    )
    return err
}

func (r *Repository) FindByID(ctx context.Context, id string) (*Item, error) {
    var item Item
    err := r.db.Pool.QueryRow(ctx,
        `SELECT id, tenant_id, name, price, status, created_at, updated_at FROM items WHERE id = $1`, id,
    ).Scan(&item.ID, &item.TenantID, &item.Name, &item.Price, &item.Status, &item.CreatedAt, &item.UpdatedAt)
    if err != nil {
        if errors.Is(err, pgx.ErrNoRows) {
            return nil, nil  // Convention: nil, nil = not found
        }
        return nil, err
    }
    return &item, nil
}

### 3c. Service — `inventory_service.go`

```go
package inventory

import (
    "context"

    "<appname>/internal/utils"
    pb "<appname>/pb"

    "google.golang.org/grpc/codes"
    "google.golang.org/grpc/status"
    "google.golang.org/protobuf/types/known/timestamppb"
)

type InventoryServiceServer struct {
    pb.UnimplementedInventoryServiceServer
    repo   *Repository
    logger *utils.SlogLogger
}

func NewInventoryServiceServer(repo *Repository, logger *utils.SlogLogger) *InventoryServiceServer {
    return &InventoryServiceServer{repo: repo, logger: logger}
}

func (s *InventoryServiceServer) CreateItem(ctx context.Context, req *pb.CreateItemRequest) (*pb.CreateItemResponse, error) {
    if req.Name == "" {
        return nil, status.Errorf(codes.InvalidArgument, "name is required")
    }

    item := &Item{
        BranchID: req.BranchId,
        Name:     req.Name,
        Price:    req.Price,
        Status:   ItemActive,
    }

    if err := s.repo.Insert(ctx, item); err != nil {
        s.logger.Errorf("Failed to create item: %v", err)
        return nil, status.Errorf(codes.Internal, "failed to create item")
    }

    return &pb.CreateItemResponse{
        Item:    s.itemToProto(item),
        Message: "Item created",
    }, nil
}

func (s *InventoryServiceServer) GetItem(ctx context.Context, req *pb.GetItemRequest) (*pb.GetItemResponse, error) {
    if req.ItemId == "" {
        return nil, status.Errorf(codes.InvalidArgument, "itemId is required")
    }

    item, err := s.repo.FindByID(ctx, req.ItemId)
    if err != nil {
        s.logger.Errorf("Failed to get item: %v", err)
        return nil, status.Errorf(codes.Internal, "failed to get item")
    }
    if item == nil {
        return nil, status.Errorf(codes.NotFound, "item not found")
    }

    return &pb.GetItemResponse{
        Item: s.itemToProto(item),
    }, nil
}

func (s *InventoryServiceServer) itemToProto(item *Item) *pb.ItemInfo {
    return &pb.ItemInfo{
        Id:        item.ID,
        BranchId:  item.BranchID,
        Name:      item.Name,
        Price:     item.Price,
        Status:    item.Status,
        CreatedAt: timestamppb.New(item.CreatedAt),
        UpdatedAt: timestamppb.New(item.UpdatedAt),
    }
}
```

## Step 4: Register in `cmd/register.go`

Add import and registration:

```go
import "<appname>/internal/modules/inventory"

// Inside registerServices():

// ── Inventory Module ──────────────────────────────────────────────────
```

#### MongoDB variant
```go
if err := inventory.InitIndexes(ctx, db); err != nil {   // db = *database.MongoDB
    logger.Fatalf("Failed to initialize inventory indexes: %v", err)
}
inventoryRepo := inventory.NewRepository(db)
inventoryServer := inventory.NewInventoryServiceServer(inventoryRepo, logger)
pb.RegisterInventoryServiceServer(srv, inventoryServer)
logger.Info("registered gRPC service", "service", "InventoryService")
```

#### PostgreSQL variant
```go
// No InitIndexes — indexes come from SQL migrations
inventoryRepo := inventory.NewRepository(pgDB)   // pgDB = *database.PostgresDB
inventoryServer := inventory.NewInventoryServiceServer(inventoryRepo, logger)
pb.RegisterInventoryServiceServer(srv, inventoryServer)
logger.Info("registered gRPC service", "service", "InventoryService")
```

## Step 5: Register Gateway in `cmd/gateway.go`

Add to `registerGatewayHandlers()`:

```go
if err := pb.RegisterInventoryServiceHandlerFromEndpoint(ctx, mux, grpcEndpoint, opts); err != nil {
    return nil, fmt.Errorf("failed to register InventoryService gateway: %w", err)
}
```

## Step 6: Configure Auth

In `internal/interceptors/auth.go`, add methods to the appropriate map:

```go
// Public (no auth required)
publicMethods["/<service>/PublicRPC"] = true

// Admin-only
adminMethods["/<service>/AdminRPC"] = true

// Super admin only
superAdminMethods["/<service>/SuperAdminRPC"] = true
```

## Step 7: Verify

```bash
# Rebuild and run
make dev

# Test via gRPC
grpcurl -plaintext localhost:50050 list
grpcurl -plaintext localhost:50050 describe <app>.InventoryService

# Test via HTTP
curl http://localhost:8080/v1/inventory/items -X POST -d '{"name":"Test","branch_id":"xxx"}'
```

## Checklist Summary

### Common (all databases)
- [ ] Proto file created in `proto/`
- [ ] `make proto` generates code in `pb/`
- [ ] `<module>.go` — types, constants, status values
- [ ] `<module>_service.go` — ServiceServer struct, constructor, RPC handlers, toProto helper
- [ ] `cmd/register.go` — NewRepository + NewService + pb.Register
- [ ] `cmd/gateway.go` — pb.RegisterXxxHandlerFromEndpoint
- [ ] `interceptors/auth.go` — public/admin/superadmin method maps updated
- [ ] Server starts without errors
- [ ] gRPC reflection shows new service
- [ ] HTTP gateway routes respond

### MongoDB-specific
- [ ] Collection name constant defined in `<module>.go`
- [ ] `<module>_repo.go` — `NewRepository(db *database.MongoDB)`, `InitIndexes`, CRUD with `bson` tags
- [ ] `cmd/register.go` — `InitIndexes` called **before** `NewRepository`

### PostgreSQL-specific
- [ ] SQL migration files created in `internal/database/migrations/` (up + down)
- [ ] Table name constant defined in `<module>.go`
- [ ] `<module>_repo.go` — `NewRepository(db *database.PostgresDB)`, CRUD with `$N` placeholders
- [ ] `cmd/register.go` — `database.RunMigrations` called in `cmd/main.go` (not per-module)
