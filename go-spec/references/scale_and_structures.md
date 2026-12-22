# Go Project Scale & Directory Structures

## 1. Scale Decision Matrix

| Scale | Size / Scope | Typical Scenarios | Layout |
| :--- | :--- | :--- | :--- |
| **Small** | < 1,000 LoC / single focus | CLIs, scripts, single-purpose SDKs, prototypes | Root `main.go` + `internal/` |
| **Medium** | 1,000–15,000 LoC | Backend APIs, microservices, CRUD apps, workers | `cmd/`, `internal/`, `pkg/` |
| **Large** | > 15,000 LoC / multi-domain | Transactional cores, modular monoliths, DDD systems | Clean / Hexagonal / DDD |

## 2. Small Project Specification: Root Main + Internal Layout

Keep only a thin `main.go` at the repo root and place all implementation details and co-located tests under `internal/`:

```text
my-cli/
├── go.mod
├── go.sum
├── main.go          # Parses flags, loads config, calls internal/app
├── internal/
│   ├── app/         # Runner and commands (+ app_test.go)
│   ├── config/      # Config schema and loading
│   └── client/      # External clients / adapters (+ client_test.go)
├── README.md
└── Makefile
```

## 3. Medium Project Specification: Standard Go Project Layout

Keep `cmd/<app>/main.go` thin (config loading, manual DI, server startup, OS signals). Default everything to `internal/`; put code in `pkg/` only when intentionally designed for external import.

```text
my-service/
├── cmd/server/main.go
├── internal/
│   ├── app/         # Assembly, startup, graceful shutdown
│   ├── config/
│   ├── handler/     # HTTP/gRPC transport (+ *_test.go)
│   ├── service/     # Business use cases (+ *_test.go)
│   ├── repository/  # DB / Redis / RPC adapters (+ *_test.go)
│   └── model/       # Internal entities
├── pkg/httpx/       # Generic, externally importable packages only
├── api/proto/v1/    # OpenAPI / Protobuf schemas
├── configs/
├── scripts/migrations/
├── .golangci.yml
├── Dockerfile
├── Makefile
├── go.mod
└── go.sum
```

## 4. Large Project Specification: Clean / Hexagonal / DDD Architecture

Use when deep domain logic must stay decoupled from frameworks, ORMs, and transports:

```text
enterprise-service/
├── cmd/enterprise-server/main.go
├── internal/
│   ├── domain/
│   │   ├── order/
│   │   │   ├── entity.go         # Entities & aggregate roots
│   │   │   ├── value_objects.go
│   │   │   ├── repository.go     # Outbound port interface (consumer-defined)
│   │   │   └── events.go
│   │   └── customer/
│   ├── usecase/order/
│   │   ├── create_order.go       # Flow orchestration & tx boundaries (+ *_test.go)
│   │   └── query_order.go
│   ├── adapter/
│   │   ├── inbound/              # http/, grpc/, event_sub/
│   │   └── outbound/             # repository/, cache/, event_pub/
│   └── infrastructure/           # database/, telemetry/, config/
├── api/
├── deployments/
├── Makefile
├── go.mod
└── go.sum
```

### Dependency Flow
```text
Inbound Adapters (HTTP/gRPC) ──> Use Cases ──> Domain (Entities)
                                     │
                                     └──> Outbound Ports (defined in Domain/UseCase)
                                                ▲
                                                │ (implements)
                                  Outbound Adapters (Postgres/Redis)
```
- `domain/` must not import adapters or external frameworks (`gin`, `gorm`, `sqlx`).
- Defining outbound port interfaces (`order.Repository`, `payment.Gateway`) in `domain/` or `usecase/` follows consumer-defined interfaces—the domain dictates what it needs.

## 5. Multi-Module Workspaces (`go.work`)

```text
monorepo/
├── go.work
├── go.work.sum
├── services/{order-service,user-service}/go.mod
└── shared/contracts/go.mod
```

```go
go 1.26

use (
	./services/order-service
	./services/user-service
	./shared/contracts
)
```
