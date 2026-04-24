# Module Anatomy

Every backend module follows the **Repository-Service** pattern with 3 files (4 for auth which adds `audit.go`).

## File Structure

```
internal/modules/<module>/
├── <module>.go            # Domain layer: types, constants, models
├── <module>_repo.go       # Data layer: MongoDB CRUD operations
└── <module>_service.go    # Business layer: gRPC handlers (implements pb.<Service>Server)
```

## 1. Domain File — `<module>.go`

Defines the module's domain — types, constants, and models.

```go
package billing

import "time"

// ── Collection name ──────────────────────────────────────────────────────────
const PaymentsCollection = "payments"

// ── Status constants ─────────────────────────────────────────────────────────
const (
    PaymentPending   = "pending"
    PaymentCompleted = "completed"
    PaymentFailed    = "failed"
    PaymentExpired   = "expired"
    PaymentCancelled = "cancelled"
)

// ── Domain models ────────────────────────────────────────────────────────────
type Payment struct {
    ID        string    `bson:"_id"`
    TenantID  string    `bson:"tenantId"`
    UserID    string    `bson:"userId"`
    Status    string    `bson:"status"`
    Amount    int64     `bson:"amount"`
    CreatedAt time.Time `bson:"createdAt"`
    UpdatedAt time.Time `bson:"updatedAt"`
}
```

### Conventions:
- Collection names: `const XxxCollection = "xxx"` (snake_case string)
- Status values: `const XxxPending = "pending"` (plain strings, not enums)
- Models: BSON tags with `camelCase` field names
- IDs: Always `string` with `bson:"_id"`, generated via `utils.NewULID()`
- Timestamps: `time.Time` with `bson:"createdAt"` / `bson:"updatedAt"`

---

## 2. Repository File — `<module>_repo.go`

Handles all MongoDB data access. Pure CRUD — no business logic.

```go
package billing

import (
    "context"
    "time"
    "<appname>/internal/database"
    "<appname>/internal/utils"
    "go.mongodb.org/mongo-driver/bson"
    "go.mongodb.org/mongo-driver/mongo"
)

// Repository handles persistence for billing payments.
type Repository struct {
    col *mongo.Collection
}

// NewRepository creates a new billing repository.
func NewRepository(db *database.MongoDB) *Repository {
    return &Repository{col: db.Database.Collection(PaymentsCollection)}
}

// InitIndexes creates indexes for the collection.
func InitIndexes(ctx context.Context, db *database.MongoDB) error {
    col := db.Database.Collection(PaymentsCollection)
    indexes := []mongo.IndexModel{
        {Keys: bson.D{{Key: "companyId", Value: 1}, {Key: "createdAt", Value: -1}}},
        {Keys: bson.D{{Key: "status", Value: 1}}},
    }
    _, err := col.Indexes().CreateMany(ctx, indexes)
    return err
}

// Insert creates a new record (auto-generates ID + timestamps).
func (r *Repository) Insert(ctx context.Context, p *Payment) error {
    if p.ID == "" {
        p.ID = utils.NewULID()
    }
    now := time.Now()
    if p.CreatedAt.IsZero() {
        p.CreatedAt = now
    }
    p.UpdatedAt = now
    _, err := r.col.InsertOne(ctx, p)
    return err
}

// FindByID returns a record by ID, or nil if not found.
func (r *Repository) FindByID(ctx context.Context, id string) (*Payment, error) {
    var p Payment
    err := r.col.FindOne(ctx, bson.M{"_id": id}).Decode(&p)
    if err != nil {
        if err == mongo.ErrNoDocuments {
            return nil, nil  // ← Convention: nil, nil means "not found"
        }
        return nil, err
    }
    return &p, nil
}
```

### Conventions:
- `Repository` struct with private `col *mongo.Collection`
- `NewRepository(db *database.MongoDB)` constructor
- `InitIndexes(ctx, db)` — standalone function (called in `register.go` before repo creation)
- **Not found → `return nil, nil`** (not an error)
- Auto-generate ID with `utils.NewULID()` if empty
- Auto-set `CreatedAt`/`UpdatedAt` timestamps
- Use `bson.M{}` for filters, `bson.D{}` for ordered operations (indexes, sort)

---

## 3. Service File — `<module>_service.go`

Implements the gRPC server interface. Contains all business logic.

```go
package billing

import (
    "context"
    "<appname>/internal/utils"
    pb "<appname>/pb"
    "google.golang.org/grpc/codes"
    "google.golang.org/grpc/status"
    "google.golang.org/protobuf/types/known/timestamppb"
)

// BillingServiceServer implements the gRPC BillingService.
type BillingServiceServer struct {
    pb.UnimplementedBillingServiceServer   // ← Embed unimplemented for forward compatibility
    repo   *Repository
    logger *utils.SlogLogger
    // ... other dependencies
}

// NewBillingServiceServer creates a new billing service.
func NewBillingServiceServer(
    repo *Repository,
    logger *utils.SlogLogger,
    // ... all dependencies passed explicitly
) *BillingServiceServer {
    return &BillingServiceServer{
        repo: repo, logger: logger,
    }
}

// GetPayment implements pb.BillingServiceServer.
func (s *BillingServiceServer) GetPayment(ctx context.Context, req *pb.GetPaymentRequest) (*pb.GetPaymentResponse, error) {
    // 1. Validate input
    if req.PaymentId == "" {
        return nil, status.Errorf(codes.InvalidArgument, "paymentId is required")
    }

    // 2. Call repository
    payment, err := s.repo.FindByID(ctx, req.PaymentId)
    if err != nil {
        s.logger.Errorf("Failed to get payment: %v", err)
        return nil, status.Errorf(codes.Internal, "failed to get payment")
    }
    if payment == nil {
        return nil, status.Errorf(codes.NotFound, "payment not found")
    }

    // 3. Convert to proto and return
    return &pb.GetPaymentResponse{
        Payment: s.paymentToProto(payment),
    }, nil
}

// paymentToProto converts a domain model to proto message.
func (s *BillingServiceServer) paymentToProto(p *Payment) *pb.PaymentInfo {
    return &pb.PaymentInfo{
        Id:        p.ID,
        Status:    p.Status,
        CreatedAt: timestamppb.New(p.CreatedAt),
    }
}
```

### Conventions:
- Struct name: `<Module>ServiceServer`
- Embeds `pb.Unimplemented<Service>Server` for forward compatibility
- Constructor: `New<Module>ServiceServer(repo, logger, ...)` with explicit dependency injection
- RPC handler pattern:
  1. **Validate** — Check required fields, return `codes.InvalidArgument`
  2. **Execute** — Call repo/business logic
  3. **Handle errors** — Log + return gRPC status error
  4. **Convert** — Domain model → proto via private `xxxToProto()` helper
- Error responses: Always use `status.Errorf(codes.XXX, ...)` (gRPC codes)
- Nil-safe dependency usage: `if s.email != nil { ... }`
- Log errors with `s.logger.Errorf(...)` before returning them

---

## Registration Flow

In `cmd/register.go`, each module is wired:

```go
// 1. Initialize indexes
if err := billing.InitIndexes(ctx, db); err != nil {
    logger.Fatalf("Failed to initialize billing indexes: %v", err)
}

// 2. Create repository
billingRepo := billing.NewRepository(db)

// 3. Create service with dependencies
billingServer := billing.NewBillingServiceServer(billingRepo, subRepo, cfg, logger)

// 4. Register with gRPC server
pb.RegisterBillingServiceServer(srv, billingServer)
logger.Info("registered gRPC service", "service", "BillingService")
```

In `cmd/gateway.go`, register the HTTP handler:

```go
if err := pb.RegisterBillingServiceHandlerFromEndpoint(ctx, mux, grpcEndpoint, opts); err != nil {
    return nil, fmt.Errorf("failed to register BillingService gateway: %w", err)
}
```

---

## Cross-Module Dependencies

Modules **never import each other directly**. Cross-module access is handled via:

### 1. Interface Injection
```go
// company.go defines an interface
type UserLookup interface {
    FindUsersByIDs(ctx context.Context, ids []string) (map[string]*UserInfo, error)
}

// register.go creates an adapter
type userLookupAdapter struct {
    authRepo *auth.Repository
}

// Injected into company service
companyServer := company.NewCompanyServiceServer(companyRepo, &userLookupAdapter{authRepo: authRepo}, ...)
```

### 2. Repository Injection
```go
// billing service receives subscription repo directly
billingServer := billing.NewBillingServiceServer(billingRepo, subRepo, btRepo, ...)
```

The wiring happens exclusively in `cmd/register.go` — the single composition root.
