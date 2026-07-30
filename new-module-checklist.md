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

Create `proto/inventory/v1/inventory.proto`:

```protobuf
syntax = "proto3";

package inventory.v1;

import "buf/validate/validate.proto";

service InventoryService {
  rpc CreateItem(CreateItemRequest) returns (CreateItemResponse) {}
  rpc GetItem(GetItemRequest) returns (GetItemResponse) {}
}

message CreateItemRequest {
  string name = 1 [(buf.validate.field).string = {min_len: 1, max_len: 100}];
  string branch_id = 2 [(buf.validate.field).string.min_len = 1];
  int64 price = 3 [(buf.validate.field).int64.gte = 0];
}

message CreateItemResponse {
  ItemInfo item = 1;
  string message = 2;
}

message GetItemRequest {
  string item_id = 1 [(buf.validate.field).string.min_len = 1];
}

message GetItemResponse {
  ItemInfo item = 1;
}

message ItemInfo {
  string id = 1;
  string branch_id = 2;
  string name = 3;
  int64 price = 4;
  string status = 5;
}
```

## Step 2: Generate Code

```bash
make proto
# Generates: gen/inventory/v1/inventory.pb.go and gen/inventory/v1/inventoryv1connect/inventory.connect.go
```

## Step 3: Create Module Package

Create `internal/modules/inventory/`:

### 3a. Domain File — `inventory.go`

```go
package inventory

import "time"

const ItemsCollection = "items"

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

### 3b. Repository — `inventory_repo.go`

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

### 3c. Service — `inventory_service.go`

```go
package inventory

import (
    "context"
    "fmt"

    inventoryv1 "<appname>/gen/inventory/v1"
    "<appname>/internal/utils"

    "connectrpc.com/connect"
    "google.golang.org/protobuf/types/known/timestamppb"
)

type InventoryServer struct {
    repo   *Repository
    logger *utils.SlogLogger
}

func NewInventoryServer(repo *Repository, logger *utils.SlogLogger) *InventoryServer {
    return &InventoryServer{repo: repo, logger: logger}
}

func (s *InventoryServer) CreateItem(
    ctx context.Context,
    req *inventoryv1.CreateItemRequest,
) (*inventoryv1.CreateItemResponse, error) {
    item := &Item{
        TenantID: req.BranchId,
        Name:     req.Name,
        Price:    req.Price,
        Status:   ItemActive,
    }

    if err := s.repo.Insert(ctx, item); err != nil {
        s.logger.Errorf("Failed to create item: %v", err)
        return nil, connect.NewError(connect.CodeInternal, fmt.Errorf("failed to create item"))
    }

    return &inventoryv1.CreateItemResponse{
        Item:    s.itemToProto(item),
        Message: "Item created",
    }, nil
}

func (s *InventoryServer) GetItem(
    ctx context.Context,
    req *inventoryv1.GetItemRequest,
) (*inventoryv1.GetItemResponse, error) {
    item, err := s.repo.FindByID(ctx, req.ItemId)
    if err != nil {
        s.logger.Errorf("Failed to get item: %v", err)
        return nil, connect.NewError(connect.CodeInternal, fmt.Errorf("failed to get item"))
    }
    if item == nil {
        return nil, connect.NewError(connect.CodeNotFound, fmt.Errorf("item not found"))
    }

    return &inventoryv1.GetItemResponse{
        Item: s.itemToProto(item),
    }, nil
}

func (s *InventoryServer) itemToProto(item *Item) *inventoryv1.ItemInfo {
    return &inventoryv1.ItemInfo{
        Id:        item.ID,
        BranchId:  item.TenantID,
        Name:      item.Name,
        Price:     item.Price,
        Status:    item.Status,
    }
}
```

## Step 4: Register in `cmd/register.go`

```go
import (
    inventoryv1 "<appname>/gen/inventory/v1/inventoryv1connect"
    "<appname>/internal/modules/inventory"
    "connectrpc.com/validate"
)

// Inside registerServices(mux *http.ServeMux, ...):

if err := inventory.InitIndexes(ctx, db); err != nil {
    logger.Fatalf("Failed to initialize inventory indexes: %v", err)
}
inventoryRepo := inventory.NewRepository(db)
inventoryServer := inventory.NewInventoryServer(inventoryRepo, logger)

path, handler := inventoryv1.NewInventoryServiceHandler(
    inventoryServer,
    connect.WithInterceptors(validate.NewInterceptor()),
)
mux.Handle(path, handler)
logger.Info("registered ConnectRPC service", "service", "InventoryService", "path", path)
```

## Step 5: Verify

```bash
# Rebuild and run
make dev

# Test via Connect JSON POST
curl --header "Content-Type: application/json" \
  --data '{"name": "Laptop", "branch_id": "b1", "price": 1200}' \
  http://localhost:8080/inventory.v1.InventoryService/CreateItem

# Test via buf curl
buf curl --schema ./proto/inventory/v1/inventory.proto \
  --data '{"name": "Laptop", "branch_id": "b1", "price": 1200}' \
  http://localhost:8080/inventory.v1.InventoryService/CreateItem
```

## Checklist Summary

- [ ] Proto file created in `proto/` with `buf.validate` field rules
- [ ] `make proto` generates code in `gen/`
- [ ] `<module>.go` — types, constants, status values
- [ ] `<module>_service.go` — ConnectRPC server struct (`<Module>Server`), constructor, RPC handlers
- [ ] `cmd/register.go` — NewRepository + NewServer + `New<Service>Handler` registered with `mux.Handle`
- [ ] Server starts without errors on port `:8080`
- [ ] `buf curl` and `curl` JSON requests succeed

