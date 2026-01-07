# DDD Tactical Design

**🌐 Language: English | [中文](DDD-Design-zh-CN)**

This project uses RBAC (Role-Based Access Control) as an example to demonstrate DDD tactical patterns in COLA.

---

## Core Concepts

| Concept | Description | Project Example |
|---------|-------------|-----------------|
| Aggregate Root | Entry point of aggregate, ensures consistency boundary | User, Role, Permission, Menu |
| Entity | Has unique identity, mutable | User (has ID) |
| Value Object | No unique identity, immutable | Email, Password, Login |
| Domain Event | Important business event | UserCreatedEvent |
| Domain Service | Cross-aggregate business logic | UserDomainService |
| Anti-Corruption Layer | Isolates domain from technical implementation | UserGateway |

---

## Aggregate Root Design

```java
// User aggregate root
public class User {
    private Long id;
    private Login login;           // Value object
    private Email email;           // Value object
    private Password password;     // Value object
    private UserStatus status;     // Enum
    
    // Factory method
    public static User create(Login login, Email email, Password password) {
        User user = new User();
        user.login = login;
        user.email = email;
        user.password = password;
        user.status = UserStatus.PENDING;
        user.registerEvent(new UserCreatedEvent(user));
        return user;
    }
    
    // Business behavior
    public void activate() {
        this.status = UserStatus.ACTIVE;
    }
    
    public void changeEmail(Email newEmail) {
        Email oldEmail = this.email;
        this.email = newEmail;
        this.registerEvent(new UserEmailChangedEvent(this, oldEmail, newEmail));
    }
    
    public boolean verifyPassword(String plainPassword) {
        return this.password.matches(plainPassword);
    }
}
```

### Value Object Design

```java
// Email value object
public class Email {
    private final String value;
    
    private Email(String value) {
        if (!isValidEmail(value)) {
            throw new IllegalArgumentException("Invalid email format");
        }
        this.value = value;
    }
    
    public static Email of(String value) {
        return new Email(value);
    }
    
    private boolean isValidEmail(String email) {
        return email != null && email.matches("^[\\w.-]+@[\\w.-]+\\.[a-zA-Z]{2,}$");
    }
    
    // equals and hashCode based on value
}
```

### Domain Events

```java
// User created event
public class UserCreatedEvent extends BaseDomainEvent {
    private final Long userId;
    private final String login;
    private final String email;
    
    public UserCreatedEvent(User user) {
        this.userId = user.getId();
        this.login = user.getLogin().getValue();
        this.email = user.getEmail().getValue();
    }
}
```

### Anti-Corruption Layer (Gateway)

Domain layer defines interface, Infrastructure layer implements:

```java
// Domain layer defines interface
public interface UserGateway {
    User getById(Long id);
    void save(User user);
    void update(User user);
    boolean existsByLogin(Login login);
    boolean existsByEmail(Email email);
}

// Infrastructure layer implements
@Component
public class UserGatewayImpl implements UserGateway {
    
    @Autowired
    private UserMapper userMapper;
    
    @Override
    public User getById(Long id) {
        UserDO userDO = userMapper.selectById(id);
        return UserConverter.toEntity(userDO);
    }
    
    @Override
    public void save(User user) {
        UserDO userDO = UserConverter.toDataObject(user);
        userMapper.insert(userDO);
    }
}
```

### Domain Service

Handles cross-aggregate business logic:

```java
@DomainService
public class UserDomainService {
    
    @Autowired
    private UserGateway userGateway;
    
    public User createUser(Login login, Email email, Password password) {
        // Business rule validation
        if (userGateway.existsByLogin(login)) {
            throw new BusinessException("Login name already exists");
        }
        if (userGateway.existsByEmail(email)) {
            throw new BusinessException("Email already in use");
        }
        
        // Create user
        User user = User.create(login, email, password);
        userGateway.save(user);
        
        return user;
    }
}
```

### State Machine

Manages entity state transitions:

```java
public class UserStateMachine {
    
    private static final Map<UserStatus, Set<UserStatus>> TRANSITIONS = Map.of(
        UserStatus.PENDING, Set.of(UserStatus.ACTIVE, UserStatus.DISABLED),
        UserStatus.ACTIVE, Set.of(UserStatus.LOCKED, UserStatus.DISABLED),
        UserStatus.LOCKED, Set.of(UserStatus.ACTIVE, UserStatus.DISABLED),
        UserStatus.DISABLED, Set.of()
    );
    
    public static boolean canTransition(UserStatus from, UserStatus to) {
        return TRANSITIONS.getOrDefault(from, Set.of()).contains(to);
    }
}
```

## Code Structure

```
eden-demo-cola-domain/
├── user/                          # User bounded context
│   ├── entity/
│   │   ├── User.java              # Aggregate root
│   │   └── UserStatus.java        # Status enum
│   ├── valueobject/
│   │   ├── Login.java             # Login account
│   │   ├── Email.java             # Email
│   │   └── Password.java          # Password
│   ├── event/
│   │   ├── UserCreatedEvent.java
│   │   └── UserEmailChangedEvent.java
│   ├── domainservice/
│   │   └── UserDomainService.java
│   ├── gateway/
│   │   └── UserGateway.java       # Anti-corruption layer interface
│   ├── ability/
│   │   └── UserAbility.java       # Domain ability
│   └── statemachine/
│       └── UserStateMachine.java
├── role/                          # Role bounded context
├── permission/                    # Permission bounded context
├── menu/                          # Menu bounded context
└── rbac/                          # RBAC coordinator context
    └── domainservice/
        └── RbacDomainService.java
```

## Design Principles Summary

| Principle | Description | Example |
|-----------|-------------|---------|
| Aggregate Root | Entry point of aggregate, ensures consistency | User, Role, Permission, Menu |
| Value Object | No unique identity, immutable | Login, Email, Password |
| Domain Event | Records important business events | UserCreatedEvent |
| Domain Service | Cross-aggregate business logic | UserDomainService |
| Anti-Corruption Layer | Isolates domain from infrastructure | UserGateway |
| Dependency Inversion | Domain defines interface, infrastructure implements | Gateway interface and implementation |

## Rich Model vs Anemic Model

This project uses **Rich Model**:

| Feature | Anemic Model | Rich Model |
|---------|--------------|------------|
| Business logic location | Service layer | Inside entity |
| Entity responsibility | Data carrier only | Data + behavior |
| Testability | Depends on Service | Entity can be tested independently |
| Code organization | By technical layer | By business domain |

## Next Steps

- [[COLA Architecture Overview|COLA-Architecture]] - Understand overall architecture
- [[Bounded Context|Bounded-Context]] - Context boundary design

