# 常见问题

**🌐 Language: [English](FAQ) | 中文**

---

## 架构相关

### Q: COLA 和 DDD 是什么关系？

A: COLA 是 DDD 的一种落地实现。DDD 是方法论，COLA 是具体的代码架构。

| DDD 概念 | COLA 实现 |
|----------|----------|
| 限界上下文 | 按业务划分的包结构 |
| 聚合根 | Domain 层的 Entity |
| 防腐层 | Gateway 接口 |
| 领域服务 | DomainService |
| 应用服务 | App 层的 Executor |

### Q: 简单 CRUD 项目需要用 COLA 吗？

A: 不建议。COLA 适合业务复杂、长期维护的项目。简单项目用传统三层架构更高效。

### Q: COLA 的学习曲线如何？

A: 中等。需要理解：
- 分层架构（1-2 天）
- DDD 基础概念（3-5 天）
- CQRS 模式（1-2 天）

建议先跑通示例项目，再逐步理解原理。

---

## 分层相关

### Q: App 层和 Domain 层的区别？

| 层 | 职责 | 示例 |
|---|------|------|
| App | 用例编排、事务、DTO 转换 | 注册流程：校验→创建→保存→发事件 |
| Domain | 业务规则、领域逻辑 | 用户状态流转、密码校验规则 |

```java
// App 层：编排
public class UserRegisterCmdExe {
    public void execute(UserRegisterCmd cmd) {
        User user = User.create(...);  // 调用 Domain
        userGateway.save(user);        // 调用 Infrastructure
        publishEvents(user);           // 发布事件
    }
}

// Domain 层：业务规则
public class User {
    public static User create(Login login, Email email, Password password) {
        if (password.isWeak()) {
            throw new BusinessException("密码强度不足");
        }
        return new User(login, email, password);
    }
}
```

### Q: 查询可以绕过 Domain 层吗？

A: 可以，这是 CQRS 的设计。

- **命令（写）**：必须经过 Domain 层，保证业务规则
- **查询（读）**：可以直接访问 Infrastructure 层，提升性能

### Q: Gateway 和 Repository 的区别？

A: 本质相同，都是数据访问抽象。COLA 使用 Gateway 命名，强调"防腐层"的含义。

---

## 代码相关

### Q: DTO、Entity、DO 如何转换？

```mermaid
flowchart LR
    REQ["Request"] -->|Assembler| DTO
    DTO -->|Assembler| Entity
    Entity -->|Converter| DO
    DO -->|Database| DB[("数据库")]
    
    DB -->|Database| DO2["DO"]
    DO2 -->|Converter| Entity2["Entity"]
    Entity2 -->|Assembler| DTO2["DTO"]
    DTO2 -->|Response| RES["Response"]
```

| 对象 | 所属层 | 用途 |
|------|--------|------|
| DTO | Client/App | 跨层传输 |
| Entity | Domain | 业务逻辑载体 |
| DO | Infrastructure | 数据库映射 |

### Q: 值对象必须用吗？

A: 不是必须，但强烈建议。值对象的好处：

```java
// ❌ 原始类型：无法保证有效性
public class User {
    private String email;  // 可能是无效邮箱
}

// ✅ 值对象：创建时校验
public class Email {
    private final String value;
    
    public static Email of(String value) {
        if (!isValid(value)) {
            throw new IllegalArgumentException("邮箱格式错误");
        }
        return new Email(value);
    }
}
```

### Q: 领域事件必须用吗？

A: 不是必须。适用场景：
- 需要解耦的后续操作（发邮件、记日志）
- 跨上下文通信
- 需要异步处理

简单场景直接调用即可。

---

## 实践相关

### Q: 如何处理跨聚合事务？

A: 优先使用最终一致性：

```java
// ❌ 分布式事务（复杂、性能差）
@Transactional
public void transfer(Long fromId, Long toId, BigDecimal amount) {
    accountA.debit(amount);
    accountB.credit(amount);  // 可能在不同数据库
}

// ✅ 最终一致性（领域事件）
public void transfer(Long fromId, BigDecimal amount) {
    Account account = accountGateway.getById(fromId);
    account.debit(amount);
    account.registerEvent(new MoneyDebitedEvent(fromId, toId, amount));
    accountGateway.save(account);
}
```

### Q: 如何测试 Domain 层？

A: Domain 层可独立测试，无需 Spring 容器：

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

### Q: 如何处理复杂查询？

A: 复杂查询建议：
1. 使用专门的 Query 对象
2. 直接在 Infrastructure 层实现
3. 可以使用原生 SQL 或 QueryDSL

---

## 性能相关

### Q: COLA 会影响性能吗？

A: 几乎不会。主要开销：
- 对象转换（DTO ↔ Entity ↔ DO）：微秒级
- 分层调用：方法调用开销可忽略

真正的性能瓶颈在 IO（数据库、网络），不在架构。

### Q: 如何优化查询性能？

A: 
1. 查询绕过 Domain 层（CQRS）
2. 使用缓存（Redis）
3. 读写分离
4. 必要时使用原生 SQL

---

## 下一步

- [[为什么选择 COLA|Why-COLA-zh-CN]] - 理解 COLA 解决的问题
- [[COLA 架构概述|COLA-Architecture-zh-CN]] - 深入架构细节

