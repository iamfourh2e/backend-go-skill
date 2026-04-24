# Database Patterns

MongoDB patterns used across all modules in the backend.

## Connection

```go
// internal/database/mongodb.go
db, err := database.Connect(cfg.MongoURI, cfg.MongoDB)
// Pool: max 50, min 5, idle 30s
```

The `MongoDB` struct exposes:
- `db.Database` — `*mongo.Database` for direct collection access
- `db.Collection(name)` — shortcut for `db.Database.Collection(name)`
- `db.Ping()` — health check
- `db.Disconnect()` — graceful close

## Index Initialization

Every module defines `InitIndexes()` as a standalone function (not a method on Repository):

```go
func InitIndexes(ctx context.Context, db *database.MongoDB) error {
    col := db.Database.Collection(PaymentsCollection)
    indexes := []mongo.IndexModel{
        {Keys: bson.D{{Key: "tenantId", Value: 1}, {Key: "createdAt", Value: -1}}},
        {Keys: bson.D{{Key: "referenceId", Value: 1}}, Options: options.Index().SetUnique(true)},
        {Keys: bson.D{{Key: "externalRef", Value: 1}}, Options: options.Index().SetSparse(true)},
    }
    _, err := col.Indexes().CreateMany(ctx, indexes)
    return err
}
```

Called in `cmd/register.go` **before** creating the repository:
```go
if err := billing.InitIndexes(ctx, db); err != nil {
    logger.Fatalf("Failed to initialize billing indexes: %v", err)
}
billingRepo := billing.NewRepository(db)
```

## Versioned Migrations

```go
// internal/database/migration.go
runner := database.NewMigrationRunner(db.Database)
database.RegisterMigrations(runner)
runner.Run(ctx)
```

Migrations are registered in `internal/database/migrations.go`:

```go
runner.Register(1, "create auth collection indexes", func(ctx context.Context, db *mongo.Database) error {
    // Create indexes, seed data, etc.
    return nil
})
```

- Version numbers are sequential integers
- Each migration runs exactly once (tracked in `migrations` collection)
- Migrations are applied in order on startup
- Failed migrations panic the server (fail-fast)

Current migrations (project-specific — typical examples):
1. Auth collection indexes (users, sessions)
2. Audit log indexes (with TTL)
3. Seed default admin user
4. Seed initial reference data

## Generic Pagination

```go
// internal/database/paginate.go
result, err := database.Paginate[User](ctx, usersCollection, bson.M{"isActive": true}, database.PaginateOptions{
    Page:     1,
    PageSize: 20,
    Sort:     bson.D{{Key: "createdAt", Value: -1}},
})

// result.Items      []User
// result.TotalCount int64
// result.Page       int
// result.PageSize   int
// result.TotalPages int
```

- Generic function: `Paginate[T any](...)`
- Max page size capped at 200
- Auto-normalizes page < 1 and pageSize < 1
- Returns empty slice (not nil) when no results

## CRUD Conventions

### Insert
```go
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
```

### FindByID
```go
func (r *Repository) FindByID(ctx context.Context, id string) (*Payment, error) {
    var p Payment
    err := r.col.FindOne(ctx, bson.M{"_id": id}).Decode(&p)
    if err != nil {
        if err == mongo.ErrNoDocuments {
            return nil, nil  // Not found = nil, nil
        }
        return nil, err
    }
    return &p, nil
}
```

### Update (atomic $set)
```go
func (r *Repository) UpdateStatus(ctx context.Context, id, status string) error {
    _, err := r.col.UpdateOne(ctx,
        bson.M{"_id": id},
        bson.M{"$set": bson.M{
            "status":    status,
            "updatedAt": time.Now(),
        }},
    )
    return err
}
```

### List with Pagination
```go
func (r *Repository) ListByTenant(ctx context.Context, tenantID string, page, pageSize int32) ([]*Payment, int32, error) {
    filter := bson.M{"tenantId": tenantID}
    
    total, err := r.col.CountDocuments(ctx, filter)
    if err != nil {
        return nil, 0, err
    }

    opts := options.Find().
        SetSort(bson.D{{Key: "createdAt", Value: -1}}).
        SetSkip(int64((page - 1) * pageSize)).
        SetLimit(int64(pageSize))

    cursor, err := r.col.Find(ctx, filter, opts)
    if err != nil {
        return nil, 0, err
    }
    defer cursor.Close(ctx)

    var items []*Payment
    if err := cursor.All(ctx, &items); err != nil {
        return nil, 0, err
    }
    return items, int32(total), nil
}
```

## Cleanup Jobs

Defined in `internal/database/cleanup.go`, scheduled by `CronScheduler`:

```go
// Runs every 1 hour
func CleanupExpiredSessions(ctx context.Context, db *MongoDB) (int64, error)

// Runs every 6 hours — removes unverified accounts > 7 days old
func CleanupUnverifiedAccounts(ctx context.Context, db *MongoDB) (int64, error)

// Runs every 24 hours — permanently deletes soft-deleted accounts > 90 days
func CleanupSoftDeletedAccounts(ctx context.Context, db *MongoDB) (int64, error)

// Runs every 7 days — purges audit entries > 1 year old
func CleanupOldAuditLogs(ctx context.Context, db *MongoDB) (int64, error)
```

## BSON Tag Conventions

- Field names: `camelCase` — `bson:"tenantId"`
- Omitempty: used for optional fields — `bson:"externalRef,omitempty"`
- ID field: always `bson:"_id"` (string, not ObjectID)
- Embedded structs: pointer + omitempty — `Meta *MetaData \`bson:"meta,omitempty"\``

---

# PostgreSQL Patterns

> Use this section when the project uses **PostgreSQL** instead of (or alongside) MongoDB.
> The Repository-Service pattern and file layout are identical — only the driver and query style change.

## When to Use PostgreSQL

Prefer PostgreSQL when the project requires:
- Relational integrity (foreign keys, joins, constraints)
- ACID transactions across multiple tables
- Complex analytical queries (CTEs, window functions)
- Structured schemas with strict typing

## Driver Choice

| Driver | Package | When to use |
|---|---|---|
| **pgx v5** | `github.com/jackc/pgx/v5` | Preferred — native, high-performance, full feature set |
| **sqlx** | `github.com/jmoiron/sqlx` | If team prefers `database/sql` style with struct scanning |

## Connection

```go
// internal/database/postgres.go
func ConnectPostgres(dsn string) (*PostgresDB, error) {
    cfg, err := pgxpool.ParseConfig(dsn)
    if err != nil {
        return nil, err
    }
    cfg.MaxConns          = 50
    cfg.MinConns          = 5
    cfg.MaxConnIdleTime   = 30 * time.Minute
    cfg.HealthCheckPeriod = 1 * time.Minute

    pool, err := pgxpool.NewWithConfig(context.Background(), cfg)
    if err != nil {
        return nil, err
    }
    return &PostgresDB{Pool: pool}, nil
}
```

The `PostgresDB` struct exposes:
- `db.Pool` — `*pgxpool.Pool` for direct query access
- `db.Ping(ctx)` — health check
- `db.Close()` — graceful connection pool shutdown

DSN format:
```
postgres://user:password@host:5432/dbname?sslmode=disable
```

## Versioned Migrations

Use [`golang-migrate`](https://github.com/golang-migrate/migrate) with SQL files:

```go
// internal/database/migrate.go
import "github.com/golang-migrate/migrate/v4"
import _ "github.com/golang-migrate/migrate/v4/database/postgres"
import _ "github.com/golang-migrate/migrate/v4/source/file"

func RunMigrations(dsn, migrationsPath string) error {
    m, err := migrate.New("file://"+migrationsPath, dsn)
    if err != nil {
        return err
    }
    if err := m.Up(); err != nil && err != migrate.ErrNoChange {
        return err
    }
    return nil
}
```

Migration files in `internal/database/migrations/`:
```
migrations/
├── 000001_create_users_table.up.sql
├── 000001_create_users_table.down.sql
├── 000002_create_sessions_table.up.sql
├── 000002_create_sessions_table.down.sql
└── ...
```

Example migration file:
```sql
-- 000001_create_users_table.up.sql
CREATE TABLE IF NOT EXISTS users (
    id          TEXT        PRIMARY KEY,
    tenant_id   TEXT        NOT NULL,
    email       TEXT        NOT NULL UNIQUE,
    status      TEXT        NOT NULL DEFAULT 'active',
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_users_tenant_id ON users(tenant_id);
CREATE INDEX idx_users_email     ON users(email);
```

Called in `cmd/main.go` before starting the server:
```go
if err := database.RunMigrations(cfg.PostgresDSN, "internal/database/migrations"); err != nil {
    logger.Fatalf("Failed to run migrations: %v", err)
}
```

## Repository Pattern

Same 3-file structure as MongoDB. Only the repository file changes:

```go
// internal/modules/payment/payment_repo.go
package payment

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
```

> No `InitIndexes()` needed — indexes are defined in SQL migration files.

## CRUD Conventions

### Struct Tags

Use `db:` tags for sqlx, or plain structs with manual scanning for pgx:

```go
type Payment struct {
    ID          string    `db:"id"`
    TenantID    string    `db:"tenant_id"`
    UserID      string    `db:"user_id"`
    Status      string    `db:"status"`
    Amount      int64     `db:"amount"`
    ReferenceID string    `db:"reference_id"`
    CreatedAt   time.Time `db:"created_at"`
    UpdatedAt   time.Time `db:"updated_at"`
}
```

### Insert

```go
func (r *Repository) Insert(ctx context.Context, p *Payment) error {
    if p.ID == "" {
        p.ID = utils.NewULID()
    }
    now := time.Now()
    if p.CreatedAt.IsZero() {
        p.CreatedAt = now
    }
    p.UpdatedAt = now

    _, err := r.db.Pool.Exec(ctx, `
        INSERT INTO payments (id, tenant_id, user_id, status, amount, reference_id, created_at, updated_at)
        VALUES ($1, $2, $3, $4, $5, $6, $7, $8)
    `, p.ID, p.TenantID, p.UserID, p.Status, p.Amount, p.ReferenceID, p.CreatedAt, p.UpdatedAt)
    return err
}
```

### FindByID

```go
func (r *Repository) FindByID(ctx context.Context, id string) (*Payment, error) {
    var p Payment
    err := r.db.Pool.QueryRow(ctx,
        `SELECT id, tenant_id, user_id, status, amount, reference_id, created_at, updated_at
         FROM payments WHERE id = $1`, id,
    ).Scan(&p.ID, &p.TenantID, &p.UserID, &p.Status, &p.Amount, &p.ReferenceID, &p.CreatedAt, &p.UpdatedAt)

    if err != nil {
        if errors.Is(err, pgx.ErrNoRows) {
            return nil, nil  // Convention: nil, nil = not found
        }
        return nil, err
    }
    return &p, nil
}
```

> **Not found convention**: `pgx.ErrNoRows` → `return nil, nil` (same as MongoDB's `ErrNoDocuments`).

### Update

```go
func (r *Repository) UpdateStatus(ctx context.Context, id, status string) error {
    _, err := r.db.Pool.Exec(ctx,
        `UPDATE payments SET status = $1, updated_at = $2 WHERE id = $3`,
        status, time.Now(), id,
    )
    return err
}
```

### List with Pagination

```go
func (r *Repository) ListByTenant(ctx context.Context, tenantID string, page, pageSize int32) ([]*Payment, int32, error) {
    var total int32
    err := r.db.Pool.QueryRow(ctx,
        `SELECT COUNT(*) FROM payments WHERE tenant_id = $1`, tenantID,
    ).Scan(&total)
    if err != nil {
        return nil, 0, err
    }

    offset := (page - 1) * pageSize
    rows, err := r.db.Pool.Query(ctx, `
        SELECT id, tenant_id, user_id, status, amount, reference_id, created_at, updated_at
        FROM payments
        WHERE tenant_id = $1
        ORDER BY created_at DESC
        LIMIT $2 OFFSET $3
    `, tenantID, pageSize, offset)
    if err != nil {
        return nil, 0, err
    }
    defer rows.Close()

    var items []*Payment
    for rows.Next() {
        var p Payment
        if err := rows.Scan(&p.ID, &p.TenantID, &p.UserID, &p.Status, &p.Amount, &p.ReferenceID, &p.CreatedAt, &p.UpdatedAt); err != nil {
            return nil, 0, err
        }
        items = append(items, &p)
    }
    if items == nil {
        items = []*Payment{}  // Return empty slice, not nil
    }
    return items, total, rows.Err()
}
```

### Transactions

```go
func (r *Repository) TransferWithAudit(ctx context.Context, payment *Payment, log *AuditLog) error {
    tx, err := r.db.Pool.Begin(ctx)
    if err != nil {
        return err
    }
    defer tx.Rollback(ctx) // no-op if committed

    _, err = tx.Exec(ctx,
        `INSERT INTO payments (id, tenant_id, status, amount, created_at, updated_at)
         VALUES ($1, $2, $3, $4, $5, $6)`,
        payment.ID, payment.TenantID, payment.Status, payment.Amount, payment.CreatedAt, payment.UpdatedAt,
    )
    if err != nil {
        return err
    }

    _, err = tx.Exec(ctx,
        `INSERT INTO audit_logs (id, action, resource_id, created_at) VALUES ($1, $2, $3, $4)`,
        log.ID, log.Action, log.ResourceID, log.CreatedAt,
    )
    if err != nil {
        return err
    }

    return tx.Commit(ctx)
}
```

## Generic Pagination Helper

Equivalent to the MongoDB `Paginate[T]()` helper:

```go
// internal/database/paginate_pg.go
type PaginateOptions struct {
    Page     int32
    PageSize int32
    OrderBy  string // e.g. "created_at DESC"
}

type PaginateResult[T any] struct {
    Items      []T
    TotalCount int64
    Page       int32
    PageSize   int32
    TotalPages int32
}

// Usage in repository:
// result, err := database.PaginatePG[Payment](ctx, pool, "payments", "tenant_id = $1", []any{tenantID}, opts)
```

## Cleanup Jobs

Same `CronScheduler` pattern, but using SQL DELETE:

```go
// internal/database/cleanup_pg.go

// Runs every 1 hour
func CleanupExpiredSessions(ctx context.Context, db *PostgresDB) (int64, error) {
    result, err := db.Pool.Exec(ctx,
        `DELETE FROM sessions WHERE expires_at < NOW()`,
    )
    return result.RowsAffected(), err
}

// Runs every 24 hours — soft-delete cleanup
func CleanupSoftDeletedAccounts(ctx context.Context, db *PostgresDB) (int64, error) {
    result, err := db.Pool.Exec(ctx,
        `DELETE FROM users WHERE deleted_at IS NOT NULL AND deleted_at < NOW() - INTERVAL '90 days'`,
    )
    return result.RowsAffected(), err
}
```

## Struct Tag Conventions

- Column names: `snake_case` — `db:"tenant_id"`
- Nullable fields: use pointer types — `*string`, `*time.Time`
- ID field: `TEXT PRIMARY KEY` (ULID string, not `SERIAL`)
- Timestamps: `TIMESTAMPTZ` with `NOT NULL DEFAULT NOW()`
- Soft delete: `deleted_at TIMESTAMPTZ` (nullable, no default)

## Folder Structure Addition

When using PostgreSQL, add these files under `internal/database/`:

```
internal/database/
├── postgres.go          # pgxpool connect, PostgresDB struct
├── migrate.go           # golang-migrate runner
├── migrations/          # SQL migration files (up + down)
│   ├── 000001_*.up.sql
│   ├── 000001_*.down.sql
│   └── ...
├── cleanup_pg.go        # Cron cleanup jobs (SQL DELETE)
└── paginate_pg.go       # Generic PaginatePG[T]() helper
```

## Shutdown Registration

Register `PostgresDB.Close()` with `ShutdownCoordinator` in `cmd/main.go`:

```go
shutdown.Register("postgres", 5*time.Second, func(ctx context.Context) error {
    pgDB.Close()
    return nil
})
```
