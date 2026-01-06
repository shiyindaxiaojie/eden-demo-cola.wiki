# Domain Events

**🌐 Language: English | [中文](Domain-Events-zh-CN)**

Domain Events are a core mechanism in DDD for achieving decoupling and eventual consistency.

---

## What are Domain Events

> Something that happened in the domain that business experts care about.

Characteristics:
- **Already happened**: Events describe facts that occurred in the past, immutable
- **Business meaning**: Named in business language, e.g., `UserCreated`, `OrderPaid`
- **Decoupling**: Publishers don't care who subscribes, subscribers don't care who publishes

---

## Why Domain Events Are Needed

### Scenario: Send welcome email after user registration

**Method 1: Direct call (tight coupling)**

```java
public class UserService {
    public void register(User user) {
        userRepository.save(user);
        emailService.sendWelcomeEmail(user);  // Direct dependency
        smsService.sendVerificationCode(user); // Another dependency
        pointService.grantNewUserPoints(user); // And more...
    }
}
```

Problems:
- Registration logic coupled with email, SMS, points
- Adding new follow-up operations requires modifying registration code
- Any service failure affects the entire registration flow

**Method 2: Domain Events (decoupled)**

```java
// User aggregate root publishes event
public class User {
    public static User create(Login login, Email email, Password password) {
        User user = new User(login, email, password);
        user.registerEvent(new UserCreatedEvent(user));  // Register event
        return user;
    }
}

// Each service subscribes independently
@Component
public class WelcomeEmailHandler {
    @EventListener
    public void handle(UserCreatedEvent event) {
        emailService.sendWelcomeEmail(event.getEmail());
    }
}

@Component
public class NewUserPointsHandler {
    @EventListener
    public void handle(UserCreatedEvent event) {
        pointService.grantPoints(event.getUserId(), 100);
    }
}
```

Advantages:
- Registration logic is pure, only cares about user creation
- Adding new follow-up operations only requires adding new Handlers
- Each Handler is independent, no mutual impact

---

## Event Design

### Event Structure

```java
public abstract class BaseDomainEvent {
    private final String eventId;            // Event unique identifier
    private final LocalDateTime occurredOn;  // Occurrence time
    private final String aggregateId;        // Aggregate root ID
    private final String aggregateType;      // Aggregate root type
}
```

### Event Naming

Use **past tense** to indicate something that has happened:

| ✅ Correct | ❌ Wrong |
|-----------|----------|
| UserCreated | CreateUser |
| OrderPaid | PayOrder |
| PasswordChanged | ChangePassword |

### Event Content

Include enough information so subscribers don't need to query back:

```java
// ❌ Insufficient information
public class UserCreatedEvent {
    private Long userId;  // Subscriber needs to query user info
}

// ✅ Sufficient information
public class UserCreatedEvent {
    private Long userId;
    private String login;
    private String email;
    private LocalDateTime createdAt;
}
```

---

## Event Flow

```mermaid
sequenceDiagram
    participant App as Application Layer
    participant Entity as Aggregate Root
    participant Gateway as Gateway
    participant Publisher as Event Publisher
    participant Handler as Event Handler
    
    App->>Entity: Execute business operation
    Entity->>Entity: registerEvent(event)
    App->>Gateway: save(entity)
    Gateway-->>App: Save successful
    App->>Entity: getDomainEvents()
    Entity-->>App: [events]
    App->>Publisher: publishEvent(event)
    Publisher->>Handler: handle(event)
    Handler-->>Publisher: Processing complete
    App->>Entity: clearDomainEvents()
```

---

## Event Handling

### Synchronous Handling

```java
@Component
public class UserCreatedEventHandler {
    
    @EventListener
    public void handle(UserCreatedEvent event) {
        // Executes synchronously, same transaction as publisher
        log.info("User created: {}", event.getUserId());
    }
}
```

### Asynchronous Handling

```java
@Component
public class WelcomeEmailHandler {
    
    @Async
    @EventListener
    public void handle(UserCreatedEvent event) {
        // Executes asynchronously, independent transaction
        emailService.sendWelcomeEmail(event.getEmail());
    }
}
```

### Transactional Handling

```java
@Component
public class UserCreatedTransactionalHandler {
    
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void handle(UserCreatedEvent event) {
        // Executes after main transaction commits
        // Suitable for sending messages to MQ
        mqProducer.send("user-created", event);
    }
}
```

---

## Cross-Service Events (MQ)

```mermaid
flowchart LR
    subgraph ServiceA["Service A"]
        A1["Aggregate Root"] --> A2["Event Publishing"]
    end
    
    subgraph MQ["Message Queue"]
        M["RocketMQ / Kafka"]
    end
    
    subgraph ServiceB["Service B"]
        B1["Event Consumption"] --> B2["Business Processing"]
    end
    
    A2 --> M
    M --> B1
    
    style MQ fill:#F0E68C
```

```java
// Publish to MQ
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
public void publishToMQ(UserCreatedEvent event) {
    rocketMQTemplate.send("user-events", event);
}

// Consume from MQ
@RocketMQMessageListener(topic = "user-events", consumerGroup = "rbac-service")
public class UserEventConsumer implements RocketMQListener<UserCreatedEvent> {
    @Override
    public void onMessage(UserCreatedEvent event) {
        // Handle event
    }
}
```

---

## Best Practices

### 1. Event Idempotency

Handlers should support duplicate consumption:

```java
@EventListener
public void handle(UserCreatedEvent event) {
    // Idempotency check
    if (processedEventRepository.exists(event.getEventId())) {
        return;
    }
    
    // Processing logic
    doHandle(event);
    
    // Record as processed
    processedEventRepository.save(event.getEventId());
}
```

### 2. Failure Retry

```java
@Async
@Retryable(maxAttempts = 3, backoff = @Backoff(delay = 1000))
@EventListener
public void handle(UserCreatedEvent event) {
    // Automatic retry on failure
}
```

---

## Next Steps

- [[Bounded Context|Bounded-Context]] - Context division
- [[DDD Tactical Design|DDD-Design]] - Aggregate root and entity design

