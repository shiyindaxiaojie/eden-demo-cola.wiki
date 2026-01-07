# Project Structure

**🌐 Language: English | [中文](Project-Structure-zh-CN)**

## Module Overview

```
eden-demo-cola/
├── eden-demo-cola-adapter        # Adapter layer (inbound adapters)
├── eden-demo-cola-app            # Application layer (CQRS command/query handling)
├── eden-demo-cola-client         # API layer (external interface definitions)
├── eden-demo-cola-domain         # Domain layer (core business logic)
├── eden-demo-cola-infrastructure # Infrastructure layer (outbound adapters)
├── eden-demo-cola-start          # Startup module (configuration & bootstrap)
├── docker/                       # Docker configuration
├── helm/                         # Kubernetes Helm Charts
└── docs/                         # Documentation
    ├── zh-CN/                    # Chinese documentation
    └── en/                       # English documentation
```

## Module Responsibilities

### eden-demo-cola-adapter (Adapter Layer)

**Inbound adapters** in hexagonal architecture, responsible for receiving external requests and converting them to internal calls.

```
adapter/
├── web/              # REST API controllers
├── rpc/              # RPC service providers (Dubbo)
├── job/              # Scheduled task handlers
└── mq/               # Message queue consumers
```

**Responsibilities**:
- Receive HTTP/RPC requests
- Parameter validation and conversion
- Call application layer services
- Response result packaging

### eden-demo-cola-app (Application Layer)

Responsible for **use case orchestration**, implementing CQRS pattern with command and query separation.

```
app/
├── command/          # Command handling (create/update/delete)
│   ├── cmd/          # Command objects
│   └── executor/     # Command executors
├── query/            # Query handling
│   ├── qry/          # Query objects
│   └── executor/     # Query executors
├── service/          # Application services
└── assembler/        # DTO assemblers
```

**Responsibilities**:
- Use case flow orchestration
- Transaction boundary management
- DTO and domain object conversion
- Call domain services or infrastructure layer

### eden-demo-cola-client (API Layer)

**Interface definitions** provided externally, referenced by consumers as JAR packages.

```
client/
├── api/              # Service interface definitions
├── dto/              # Data transfer objects
│   ├── command/      # Command DTOs
│   └── query/        # Query DTOs
└── constant/         # Constant definitions
```

**Responsibilities**:
- Define service interface contracts
- Define DTO data structures
- Referenced by RPC consumers

### eden-demo-cola-domain (Domain Layer)

**Core business logic** implementation using DDD tactical design patterns.

```
domain/
├── user/             # User bounded context
│   ├── entity/       # Aggregate roots/entities
│   ├── valueobject/  # Value objects
│   ├── event/        # Domain events
│   ├── domainservice/# Domain services
│   ├── gateway/      # Anti-corruption layer interfaces
│   ├── ability/      # Domain abilities
│   └── statemachine/ # State machines
├── role/             # Role bounded context
├── permission/       # Permission bounded context
├── menu/             # Menu bounded context
└── rbac/             # RBAC coordinator context
```

**Responsibilities**:
- Encapsulate core business rules
- Define aggregate roots and entities
- Publish domain events
- Define anti-corruption layer interfaces (no infrastructure dependency)

### eden-demo-cola-infrastructure (Infrastructure Layer)

**Outbound adapters** in hexagonal architecture, implementing technical details.

```
infrastructure/
├── database/         # Database access
│   ├── dataobject/   # Data objects (DO)
│   ├── mapper/       # MyBatis Mappers
│   └── gateway/      # Gateway implementations
├── cache/            # Cache implementation
├── mq/               # Message queue producers
├── rpc/              # RPC clients
└── config/           # Configuration classes
```

**Responsibilities**:
- Implement Gateway interfaces defined in domain layer
- Data persistence
- External service calls
- Cache, message queue, and other technical implementations

### eden-demo-cola-start (Startup Module)

Application **startup entry point**, unified configuration management.

```
start/
├── src/main/java/
│   └── ColaApplication.java  # Startup class
└── src/main/resources/
    └── config/
        ├── application.yml       # Main configuration
        ├── application-dev.yml   # Development environment
        ├── application-test.yml  # Test environment
        └── application-prod.yml  # Production environment
```

## Dependency Relationships

```mermaid
flowchart TB
    START["eden-demo-cola-start<br/>(Startup Entry)"]
    ADAPTER["eden-demo-cola-adapter<br/>(Adapter Layer/Inbound)"]
    APP["eden-demo-cola-app<br/>(Application Layer/CQRS)"]
    DOMAIN["eden-demo-cola-domain<br/>(Domain Layer)"]
    INFRA["eden-demo-cola-infrastructure<br/>(Infrastructure Layer/Outbound)"]
    CLIENT["eden-demo-cola-client<br/>(API Layer)"]

    START --> ADAPTER
    ADAPTER --> APP
    APP --> DOMAIN
    APP --> INFRA
    INFRA -.->|Dependency Inversion| DOMAIN
    DOMAIN --> CLIENT
    INFRA --> CLIENT

    style START fill:#87CEEB
    style ADAPTER fill:#90EE90
    style APP fill:#90EE90
    style DOMAIN fill:#90EE90
    style INFRA fill:#90EE90
    style CLIENT fill:#F0E68C
```

**Key Dependency Principles**:
- Infrastructure layer depends on Domain layer (Dependency Inversion)
- Domain layer does NOT depend on Infrastructure layer
- Application layer coordinates Domain layer and Infrastructure layer

## Next Steps

- [[COLA Architecture Overview|COLA-Architecture]] - Deep dive into architecture design
- [[DDD Tactical Design|DDD-Design]] - Learn DDD implementation details

