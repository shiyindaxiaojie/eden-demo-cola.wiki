# Design Principles

**🌐 Language: English | [中文](Design-Principles-zh-CN)**

The core of COLA architecture is implementing various design principles into code structure.

---

## SOLID Principles

### Single Responsibility Principle (SRP)

> A class should have only one reason to change

**COLA Practice**:

| Layer | Responsibility |
|-------|----------------|
| Adapter | Protocol adaptation (HTTP/RPC/MQ) |
| App | Use case orchestration, transaction boundaries |
| Domain | Business rules |
| Infrastructure | Technical implementation |

```java
// ❌ Violates SRP: one class does too much
public class UserService {
    public void register(UserDTO dto) {
        // Parameter validation
        // Business rules
        // Data persistence
        // Send email
        // Log recording
    }
}

// ✅ Follows SRP: separation of concerns
public class UserController {           // Parameter validation, protocol adaptation
public class UserRegisterCmdExe {       // Use case orchestration
public class User {                     // Business rules
public class UserGatewayImpl {          // Data persistence
public class UserCreatedEventHandler {  // Send email
```

### Open-Closed Principle (OCP)

> Open for extension, closed for modification

**COLA Practice**: Extension Point mechanism

```java
// Define extension point
@ExtensionPoint
public interface UserValidatorExtPt {
    void validate(User user);
}

// Default implementation
@Extension
public class DefaultUserValidator implements UserValidatorExtPt {
    public void validate(User user) {
        // Common validation
    }
}

// VIP user extension (no modification to original code)
@Extension(bizId = "vip")
public class VipUserValidator implements UserValidatorExtPt {
    public void validate(User user) {
        // VIP-specific validation
    }
}
```

### Liskov Substitution Principle (LSP)

> Subtypes must be substitutable for their base types

**COLA Practice**: Gateway interface and implementation

```java
// Domain layer depends on abstraction
public class UserDomainService {
    private final UserGateway userGateway;  // Depends on interface
    
    public User getUser(Long id) {
        return userGateway.getById(id);  // Any implementation can be substituted
    }
}

// Can be MySQL implementation
public class MysqlUserGateway implements UserGateway { }

// Or MongoDB implementation
public class MongoUserGateway implements UserGateway { }
```

### Interface Segregation Principle (ISP)

> Clients should not be forced to depend on interfaces they don't use

**COLA Practice**: Fine-grained Gateway

```java
// ❌ Violates ISP: large monolithic interface
public interface UserRepository {
    User getById(Long id);
    void save(User user);
    void delete(Long id);
    List<User> findByRole(String role);
    Page<User> search(UserQuery query);
    void batchUpdate(List<User> users);
}

// ✅ Follows ISP: split by responsibility
public interface UserGateway {
    User getById(Long id);
    void save(User user);
}

public interface UserQueryGateway {
    Page<User> search(UserQuery query);
}
```

### Dependency Inversion Principle (DIP)

> High-level modules should not depend on low-level modules. Both should depend on abstractions.

**COLA Practice**: This is COLA's most core principle

```mermaid
flowchart LR
    subgraph Traditional["Traditional Dependency"]
        D1["Domain"] --> I1["Infrastructure"]
    end
    
    subgraph COLA["COLA Dependency Inversion"]
        D2["Domain<br/>Defines Gateway interface"]
        I2["Infrastructure<br/>Implements Gateway interface"]
        I2 -.->|implements| D2
    end
    
    style D1 fill:#90EE90
    style I1 fill:#FFB6C1
    style D2 fill:#90EE90
    style I2 fill:#FFB6C1
```

```java
// Domain layer (no technology framework dependency)
package domain.user.gateway;

public interface UserGateway {
    User getById(Long id);
}

// Infrastructure layer (depends on Domain layer)
package infrastructure.user.gateway;

import domain.user.gateway.UserGateway;  // Depends on domain interface

@Component
public class UserGatewayImpl implements UserGateway {
    @Autowired
    private UserMapper userMapper;  // Technical detail
}
```

---

## Separation of Concerns

### Business Complexity vs Technical Complexity

| Type | Handling Layer | Examples |
|------|----------------|----------|
| Business Complexity | Domain | User state transitions, permission validation rules |
| Technical Complexity | Infrastructure | Database access, caching, message queues |

```java
// Domain layer: pure business logic, no technical dependencies
public class User {
    public void activate() {
        if (this.status != UserStatus.PENDING) {
            throw new BusinessException("Only pending users can be activated");
        }
        this.status = UserStatus.ACTIVE;
        this.registerEvent(new UserActivatedEvent(this));
    }
}

// Infrastructure layer: technical implementation
@Component
public class UserGatewayImpl implements UserGateway {
    @Autowired
    private UserMapper userMapper;
    
    @Autowired
    private RedisTemplate<String, User> redisTemplate;
    
    @Override
    public User getById(Long id) {
        // Check cache first
        User user = redisTemplate.opsForValue().get("user:" + id);
        if (user != null) {
            return user;
        }
        // Then query database
        UserDO userDO = userMapper.selectById(id);
        user = UserConverter.toEntity(userDO);
        // Write to cache
        redisTemplate.opsForValue().set("user:" + id, user, 1, TimeUnit.HOURS);
        return user;
    }
}
```

### Command vs Query (CQRS)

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
| Command (Write) | App → Domain → Gateway | Goes through Domain layer, ensures business rules |
| Query (Read) | App → Mapper | Bypasses Domain layer, improves performance |

---

## Layer Boundaries

```mermaid
flowchart TB
    subgraph Adapter["Adapter Layer"]
        A1["Input: HTTP Request / RPC Request"]
        A2["Output: HTTP Response / RPC Response"]
    end
    
    subgraph App["App Layer"]
        B1["Input: Command / Query"]
        B2["Output: DTO / Result"]
    end
    
    subgraph Domain["Domain Layer"]
        C1["Input: Entity / Value Object"]
        C2["Output: Entity / Domain Event"]
    end
    
    subgraph Infra["Infrastructure Layer"]
        D1["Input: Entity"]
        D2["Output: Entity / DO"]
    end
    
    Adapter -->|DTO| App
    App -->|Entity| Domain
    Domain -->|Entity| Infra
    
    style Adapter fill:#87CEEB
    style App fill:#90EE90
    style Domain fill:#90EE90
    style Infra fill:#FFB6C1
```

### Data Object Conversion

| Object | Layer | Purpose |
|--------|-------|---------|
| DTO | Client/App | Cross-layer transfer |
| Entity | Domain | Business logic carrier |
| DO | Infrastructure | Database mapping |

---

## Next Steps

- [[COLA Architecture Overview|COLA-Architecture]] - Architecture component details
- [[Extension Points|Extension-Points]] - Business extension implementation

