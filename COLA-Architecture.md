# COLA Architecture Overview

**🌐 Language: English | [中文](COLA-Architecture-zh-CN)**

## What is COLA

COLA (Clean Object-oriented Layered Architecture) is an application architecture open-sourced by Alibaba, integrating multiple architectural concepts:

| Architectural Concept | Manifestation in COLA |
|-----------------------|----------------------|
| Clean Architecture | Business logic at center, no external dependencies |
| Hexagonal Architecture | Adapter (inbound) + Infrastructure (outbound) |
| Onion Architecture | Dependencies point inward, core doesn't depend on outer layers |
| DDD | Aggregate root, value objects, domain events, anti-corruption layer |
| CQRS | Command and query separation |

## Core Principles

### 1. Business at the Core

Business logic is at the center of the architecture (Domain layer), independent of any technical framework.

```
External Request → Adapter → App → Domain ← Infrastructure ← External Resources
                                    ↑
                              Business logic here
```

### 2. Dependency Inversion

Traditional: `Business Layer → Data Layer` (business depends on technology)

COLA: `Data Layer → Business Layer` (technology depends on business)

```java
// Domain layer defines interface (no technology dependency)
public interface UserGateway {
    User getById(Long id);
}

// Infrastructure layer implements interface (depends on Domain layer)
public class UserGatewayImpl implements UserGateway {
    @Autowired
    private UserMapper userMapper;  // Technical detail
}
```

### 3. Separation of Concerns

| Complexity Type | Handling Layer | Examples |
|-----------------|----------------|----------|
| Business Complexity | Domain | User state transitions, permission validation |
| Technical Complexity | Infrastructure | Database access, caching, message queues |

---

## Architecture Diagram

```mermaid
flowchart TB
    subgraph Adapters["Inbound Adapters"]
        direction LR
        REST["REST API"]
        RPC["RPC Provider"]
        MQ["MQ Consumer"]
        JOB["Job Scheduler"]
    end

    subgraph Adapter["Adapter Layer"]
        AL["eden-demo-cola-adapter<br/>Protocol adaptation, parameter validation"]
    end

    subgraph App["App Layer"]
        APL["eden-demo-cola-app<br/>CQRS: Command / Query"]
    end

    subgraph Domain["Domain Layer"]
        DL["eden-demo-cola-domain<br/>Aggregate roots, entities, value objects<br/>Domain services, Gateway interfaces"]
    end

    subgraph Infra["Infrastructure Layer"]
        IL["eden-demo-cola-infrastructure<br/>Database, cache, MQ, RPC client<br/>Gateway implementations"]
    end

    subgraph Drivers["Outbound Drivers"]
        direction LR
        MYSQL[("MySQL")]
        REDIS[("Redis")]
        MQP[("MQ")]
        ES[("Elasticsearch")]
    end

    Adapters --> Adapter
    Adapter --> App
    App --> Domain
    App --> Infra
    IL -.->|Dependency Inversion| DL
    Infra --> Drivers

    style AL fill:#90EE90
    style APL fill:#90EE90
    style DL fill:#90EE90
    style IL fill:#FFB6C1
```

---

## Hexagonal Architecture Mapping

| Hexagonal Architecture | COLA Architecture | Description |
|------------------------|-------------------|-------------|
| Inbound Adapter | Adapter Layer | Receives external requests (HTTP/RPC/MQ) |
| Application Core | App + Domain Layer | Business logic |
| Outbound Adapter | Infrastructure Layer | Calls external services |
| Port | Gateway Interface | Abstract definition (in Domain layer) |

---

## CQRS Pattern

COLA uses CQRS (Command Query Responsibility Segregation), with different paths for commands and queries:

```mermaid
flowchart TB
    subgraph Command["Command Flow (Write)"]
        C1["Controller"] --> C2["CmdExecutor"] --> C3["Domain"] --> C4["Gateway"] --> C5[("Database")]
    end
    
    subgraph Query["Query Flow (Read)"]
        Q1["Controller"] --> Q2["QryExecutor"] --> Q3["Mapper"] --> Q4[("Database")]
    end
    
    style C3 fill:#90EE90
    style Q3 fill:#FFB6C1
```

| Type | Path | Characteristics |
|------|------|-----------------|
| Command | App → Domain → Infrastructure | Goes through Domain layer, ensures business rules |
| Query | App → Infrastructure | Bypasses Domain layer, improves performance |

### Why Can Queries Bypass Domain?

- Queries don't change state, no need for business rule validation
- Complex queries (multi-table joins, aggregations) are hard to express in Domain layer
- Direct queries have better performance

---

## Module Responsibilities

| Module | Responsibility | Dependencies |
|--------|----------------|--------------|
| **Adapter** | Inbound adaptation (REST/RPC/MQ/Job) | App |
| **App** | Use case orchestration, CQRS, transaction boundaries | Domain, Infrastructure |
| **Domain** | Core business logic, aggregate roots, domain services | Client (DTO only) |
| **Infrastructure** | Technical implementation, Gateway implementation | Domain |
| **Client** | External API definition, DTOs | None |
| **Start** | Startup entry, configuration management | All |

### Key Dependency Principle

```
Infrastructure → Domain (Dependency Inversion)
Domain does NOT depend on Infrastructure
```

---

## Next Steps

- [[Why COLA|Why-COLA]] - Understand the problems COLA solves
- [[Design Principles|Design-Principles]] - SOLID principles in COLA
- [[DDD Tactical Design|DDD-Design]] - Aggregate roots, value objects, domain events
