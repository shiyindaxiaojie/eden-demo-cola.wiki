# 领域事件

**🌐 Language: [English](Domain-Events) | 中文**

领域事件（Domain Event）是 DDD 中实现解耦和最终一致性的核心机制。

---

## 什么是领域事件

> 领域中发生的、业务专家关心的事情。

特征：
- **已发生**：事件描述过去发生的事实，不可变
- **业务含义**：用业务语言命名，如 `UserCreated`、`OrderPaid`
- **解耦**：发布者不关心谁订阅，订阅者不关心谁发布

---

## 为什么需要领域事件

### 场景：用户注册后发送欢迎邮件

**方式一：直接调用（强耦合）**

```java
public class UserService {
    public void register(User user) {
        userRepository.save(user);
        emailService.sendWelcomeEmail(user);  // 直接依赖
        smsService.sendVerificationCode(user); // 又一个依赖
        pointService.grantNewUserPoints(user); // 还有...
    }
}
```

问题：
- 注册逻辑与邮件、短信、积分耦合
- 新增后续操作需要修改注册代码
- 任一服务失败影响整个注册流程

**方式二：领域事件（解耦）**

```java
// 用户聚合根发布事件
public class User {
    public static User create(Login login, Email email, Password password) {
        User user = new User(login, email, password);
        user.registerEvent(new UserCreatedEvent(user));  // 注册事件
        return user;
    }
}

// 各服务独立订阅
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

优势：
- 注册逻辑纯粹，只关心用户创建
- 新增后续操作只需添加新的 Handler
- 各 Handler 独立，互不影响

---

## 事件设计

### 事件结构

```java
public abstract class BaseDomainEvent {
    private final String eventId;            // 事件唯一标识
    private final LocalDateTime occurredOn;  // 发生时间
    private final String aggregateId;        // 聚合根 ID
    private final String aggregateType;      // 聚合根类型
}
```

### 事件命名

使用**过去式**，表示已发生的事实：

| ✅ 正确 | ❌ 错误 |
|---------|---------|
| UserCreated | CreateUser |
| OrderPaid | PayOrder |
| PasswordChanged | ChangePassword |

### 事件内容

包含足够的信息，让订阅者无需回查：

```java
// ❌ 信息不足
public class UserCreatedEvent {
    private Long userId;  // 订阅者需要查询用户信息
}

// ✅ 信息充足
public class UserCreatedEvent {
    private Long userId;
    private String login;
    private String email;
    private LocalDateTime createdAt;
}
```

---

## 事件流转

```mermaid
sequenceDiagram
    participant App as 应用层
    participant Entity as 聚合根
    participant Gateway as Gateway
    participant Publisher as 事件发布器
    participant Handler as 事件处理器
    
    App->>Entity: 执行业务操作
    Entity->>Entity: registerEvent(event)
    App->>Gateway: save(entity)
    Gateway-->>App: 保存成功
    App->>Entity: getDomainEvents()
    Entity-->>App: [events]
    App->>Publisher: publishEvent(event)
    Publisher->>Handler: handle(event)
    Handler-->>Publisher: 处理完成
    App->>Entity: clearDomainEvents()
```

---

## 事件处理

### 同步处理

```java
@Component
public class UserCreatedEventHandler {
    
    @EventListener
    public void handle(UserCreatedEvent event) {
        // 同步执行，与发布者在同一事务
        log.info("用户创建: {}", event.getUserId());
    }
}
```

### 异步处理

```java
@Component
public class WelcomeEmailHandler {
    
    @Async
    @EventListener
    public void handle(UserCreatedEvent event) {
        // 异步执行，独立事务
        emailService.sendWelcomeEmail(event.getEmail());
    }
}
```

### 事务性处理

```java
@Component
public class UserCreatedTransactionalHandler {
    
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void handle(UserCreatedEvent event) {
        // 主事务提交后执行
        // 适合发送消息到 MQ
        mqProducer.send("user-created", event);
    }
}
```

---

## 跨服务事件（MQ）

```mermaid
flowchart LR
    subgraph ServiceA["服务 A"]
        A1["聚合根"] --> A2["事件发布"]
    end
    
    subgraph MQ["消息队列"]
        M["RocketMQ / Kafka"]
    end
    
    subgraph ServiceB["服务 B"]
        B1["事件消费"] --> B2["业务处理"]
    end
    
    A2 --> M
    M --> B1
    
    style MQ fill:#F0E68C
```

```java
// 发布到 MQ
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
public void publishToMQ(UserCreatedEvent event) {
    rocketMQTemplate.send("user-events", event);
}

// 从 MQ 消费
@RocketMQMessageListener(topic = "user-events", consumerGroup = "rbac-service")
public class UserEventConsumer implements RocketMQListener<UserCreatedEvent> {
    @Override
    public void onMessage(UserCreatedEvent event) {
        // 处理事件
    }
}
```

---

## 最佳实践

### 1. 事件幂等

处理器应支持重复消费：

```java
@EventListener
public void handle(UserCreatedEvent event) {
    // 幂等检查
    if (processedEventRepository.exists(event.getEventId())) {
        return;
    }
    
    // 处理逻辑
    doHandle(event);
    
    // 记录已处理
    processedEventRepository.save(event.getEventId());
}
```

### 2. 失败重试

```java
@Async
@Retryable(maxAttempts = 3, backoff = @Backoff(delay = 1000))
@EventListener
public void handle(UserCreatedEvent event) {
    // 失败自动重试
}
```

---

## 下一步

- [[限界上下文|Bounded-Context-zh-CN]] - 上下文划分
- [[DDD 战术设计|DDD-Design-zh-CN]] - 聚合根与实体设计

