# FAQ

**🌐 Language: English | [中文](FAQ-zh-CN)**

---

## Architecture Related

### Q: What's the relationship between COLA and DDD?

A: COLA is an implementation of DDD. DDD is the methodology, COLA is the concrete code architecture.

| DDD Concept | COLA Implementation |
|-------------|---------------------|
| Bounded Context | Package structure divided by business |
| Aggregate Root | Entity in Domain layer |
| Anti-Corruption Layer | Gateway interface |
| Domain Service | DomainService |
| Application Service | Executor in App layer |

### Q: Do simple CRUD projects need COLA?

A: Not recommended. COLA is suitable for complex business, long-term maintained projects. Simple projects are more efficient with traditional three-tier architecture.

### Q: What's the learning curve for COLA?

A: Medium. You need to understand:
- Layered architecture (1-2 days)
- DDD basic concepts (3-5 days)
- CQRS pattern (1-2 days)

Suggest running through the sample project first, then gradually understanding the principles.

---

## Layer Related

### Q: What's the difference between App layer and Domain layer?

| Layer | Responsibility | Example |
|-------|----------------|---------|
| App | Use case orchestration, transactions, DTO conversion | Registration flow: validate→create→save→publish event |
| Domain | Business rules, domain logic | User state transitions, password validation rules |

```java
// App layer: orchestration
public class UserRegisterCmdExe {
    public void execute(UserRegisterCmd cmd) {
        User user = User.create(...);  // Call Domain
        userGateway.save(user);        // Call Infrastructure
        publishEvents(user);           // Publish events
    }
}

// Domain layer: business rules
public class User {
    public static User create(Login login, Email email, Password password) {
        if (password.isWeak()) {
            throw new BusinessException("Password strength insufficient");
        }
        return new User(login, email, password);
    }
}
```

### Q: Can queries bypass the Domain layer?

A: Yes, this is CQRS design.

- **Command (write)**: Must go through Domain layer to ensure business rules
- **Query (read)**: Can directly access Infrastructure layer for better performance

### Q: What's the difference between Gateway and Repository?

A: Essentially the same, both are data access abstractions. COLA uses Gateway naming to emphasize the "anti-corruption layer" meaning.

---

## Code Related

### Q: How to convert between DTO, Entity, and DO?

```mermaid
flowchart LR
    REQ["Request"] -->|Assembler| DTO
    DTO -->|Assembler| Entity
    Entity -->|Converter| DO
    DO -->|Database| DB[("Database")]
    
    DB -->|Database| DO2["DO"]
    DO2 -->|Converter| Entity2["Entity"]
    Entity2 -->|Assembler| DTO2["DTO"]
    DTO2 -->|Response| RES["Response"]
```

| Object | Layer | Purpose |
|--------|-------|---------|
| DTO | Client/App | Cross-layer transfer |
| Entity | Domain | Business logic carrier |
| DO | Infrastructure | Database mapping |

### Q: Are value objects mandatory?

A: Not mandatory, but strongly recommended. Benefits of value objects:

```java
// ❌ Primitive type: cannot guarantee validity
public class User {
    private String email;  // Could be invalid email
}

// ✅ Value object: validated on creation
public class Email {
    private final String value;
    
    public static Email of(String value) {
        if (!isValid(value)) {
            throw new IllegalArgumentException("Invalid email format");
        }
        return new Email(value);
    }
}
```

### Q: Are domain events mandatory?

A: Not mandatory. Applicable scenarios:
- Follow-up operations that need decoupling (send email, log)
- Cross-context communication
- Need asynchronous processing

For simple scenarios, direct calls are fine.

---

## Practice Related

### Q: How to handle cross-aggregate transactions?

A: Prefer eventual consistency:

```java
// ❌ Distributed transaction (complex, poor performance)
@Transactional
public void transfer(Long fromId, Long toId, BigDecimal amount) {
    accountA.debit(amount);
    accountB.credit(amount);  // Might be in different database
}

// ✅ Eventual consistency (domain events)
public void transfer(Long fromId, BigDecimal amount) {
    Account account = accountGateway.getById(fromId);
    account.debit(amount);
    account.registerEvent(new MoneyDebitedEvent(fromId, toId, amount));
    accountGateway.save(account);
}
```

### Q: How to test the Domain layer?

A: Domain layer can be tested independently, no Spring container needed:

```java
class UserTest {
    
    @Test
    void should_create_user_with_pending_status() {
        User user = User.create(
            Login.of("test"),
            Email.of("test@example.com"),
            Password.of("password123")
        );
        
        assertEquals(UserStatus.PENDING, user.getStatus());
    }
}
```

### Q: How to handle complex queries?

A: For complex queries, suggest:
1. Use dedicated Query objects
2. Implement directly in Infrastructure layer
3. Can use native SQL or QueryDSL

---

## Performance Related

### Q: Does COLA affect performance?

A: Almost not. Main overhead:
- Object conversion (DTO ↔ Entity ↔ DO): microsecond level
- Layer calls: method call overhead is negligible

Real performance bottlenecks are in IO (database, network), not architecture.

### Q: How to optimize query performance?

A: 
1. Queries bypass Domain layer (CQRS)
2. Use caching (Redis)
3. Read-write separation
4. Use native SQL when necessary

---

## Next Steps

- [[Why COLA|Why-COLA]] - Understand problems COLA solves
- [[COLA Architecture Overview|COLA-Architecture]] - Deep dive into architecture details

