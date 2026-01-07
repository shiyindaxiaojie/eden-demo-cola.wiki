# 设计原则

**🌐 Language: [English](Design-Principles) | 中文**

COLA 架构的核心是将多种设计原则落地到代码结构中。

---

## SOLID 原则

### 单一职责原则（SRP）

> 一个类只有一个变化的原因

**COLA 实践**：

| 层 | 职责 |
|---|------|
| Adapter | 协议适配（HTTP/RPC/MQ） |
| App | 用例编排、事务边界 |
| Domain | 业务规则 |
| Infrastructure | 技术实现 |

```java
// ❌ 违反 SRP：一个类做太多事
public class UserService {
    public void register(UserDTO dto) {
        // 参数校验
        // 业务规则
        // 数据持久化
        // 发送邮件
        // 记录日志
    }
}

// ✅ 遵循 SRP：职责分离
public class UserController {           // 参数校验、协议适配
public class UserRegisterCmdExe {       // 用例编排
public class User {                     // 业务规则
public class UserGatewayImpl {          // 数据持久化
public class UserCreatedEventHandler {  // 发送邮件
```

### 开闭原则（OCP）

> 对扩展开放，对修改关闭

**COLA 实践**：扩展点机制

```java
// 定义扩展点
@ExtensionPoint
public interface UserValidatorExtPt {
    void validate(User user);
}

// 默认实现
@Extension
public class DefaultUserValidator implements UserValidatorExtPt {
    public void validate(User user) {
        // 通用校验
    }
}

// VIP 用户扩展（无需修改原有代码）
@Extension(bizId = "vip")
public class VipUserValidator implements UserValidatorExtPt {
    public void validate(User user) {
        // VIP 特殊校验
    }
}
```

### 里氏替换原则（LSP）

> 子类可以替换父类

**COLA 实践**：Gateway 接口与实现

```java
// 领域层依赖抽象
public class UserDomainService {
    private final UserGateway userGateway;  // 依赖接口
    
    public User getUser(Long id) {
        return userGateway.getById(id);  // 任何实现都可替换
    }
}

// 可以是 MySQL 实现
public class MysqlUserGateway implements UserGateway { }

// 也可以是 MongoDB 实现
public class MongoUserGateway implements UserGateway { }
```

### 接口隔离原则（ISP）

> 客户端不应依赖它不需要的接口

**COLA 实践**：细粒度 Gateway

```java
// ❌ 违反 ISP：大而全的接口
public interface UserRepository {
    User getById(Long id);
    void save(User user);
    void delete(Long id);
    List<User> findByRole(String role);
    Page<User> search(UserQuery query);
    void batchUpdate(List<User> users);
}

// ✅ 遵循 ISP：按职责拆分
public interface UserGateway {
    User getById(Long id);
    void save(User user);
}

public interface UserQueryGateway {
    Page<User> search(UserQuery query);
}
```

### 依赖倒置原则（DIP）

> 高层模块不依赖低层模块，两者都依赖抽象

**COLA 实践**：这是 COLA 最核心的原则

```mermaid
flowchart LR
    subgraph Traditional["传统依赖"]
        D1["Domain"] --> I1["Infrastructure"]
    end
    
    subgraph COLA["COLA 依赖倒置"]
        D2["Domain<br/>定义 Gateway 接口"]
        I2["Infrastructure<br/>实现 Gateway 接口"]
        I2 -.->|实现| D2
    end
    
    style D1 fill:#90EE90
    style I1 fill:#FFB6C1
    style D2 fill:#90EE90
    style I2 fill:#FFB6C1
```

```java
// Domain 层（不依赖任何技术框架）
package domain.user.gateway;

public interface UserGateway {
    User getById(Long id);
}

// Infrastructure 层（依赖 Domain 层）
package infrastructure.user.gateway;

import domain.user.gateway.UserGateway;  // 依赖领域层接口

@Component
public class UserGatewayImpl implements UserGateway {
    @Autowired
    private UserMapper userMapper;  // 技术细节
}
```

---

## 关注点分离

### 业务复杂度 vs 技术复杂度

| 类型 | 处理层 | 示例 |
|------|--------|------|
| 业务复杂度 | Domain | 用户状态流转、权限校验规则 |
| 技术复杂度 | Infrastructure | 数据库访问、缓存、消息队列 |

```java
// Domain 层：纯业务逻辑，无技术依赖
public class User {
    public void activate() {
        if (this.status != UserStatus.PENDING) {
            throw new BusinessException("只有待激活用户可以激活");
        }
        this.status = UserStatus.ACTIVE;
        this.registerEvent(new UserActivatedEvent(this));
    }
}

// Infrastructure 层：技术实现
@Component
public class UserGatewayImpl implements UserGateway {
    @Autowired
    private UserMapper userMapper;
    
    @Autowired
    private RedisTemplate<String, User> redisTemplate;
    
    @Override
    public User getById(Long id) {
        // 先查缓存
        User user = redisTemplate.opsForValue().get("user:" + id);
        if (user != null) {
            return user;
        }
        // 再查数据库
        UserDO userDO = userMapper.selectById(id);
        user = UserConverter.toEntity(userDO);
        // 写入缓存
        redisTemplate.opsForValue().set("user:" + id, user, 1, TimeUnit.HOURS);
        return user;
    }
}
```

### 命令 vs 查询（CQRS）

```mermaid
flowchart TB
    subgraph Command["命令流程（写操作）"]
        C1["Controller"] --> C2["CmdExecutor"] --> C3["Domain"] --> C4["Gateway"] --> C5[("Database")]
    end
    
    subgraph Query["查询流程（读操作）"]
        Q1["Controller"] --> Q2["QryExecutor"] --> Q3["Mapper"] --> Q4[("Database")]
    end
    
    style C3 fill:#90EE90
    style Q3 fill:#FFB6C1
```

| 类型 | 路径 | 特点 |
|------|------|------|
| 命令（写） | App → Domain → Gateway | 经过领域层，保证业务规则 |
| 查询（读） | App → Mapper | 绕过领域层，提升性能 |

---

## 层间边界

```mermaid
flowchart TB
    subgraph Adapter["Adapter 层"]
        A1["输入：HTTP Request / RPC Request"]
        A2["输出：HTTP Response / RPC Response"]
    end
    
    subgraph App["App 层"]
        B1["输入：Command / Query"]
        B2["输出：DTO / Result"]
    end
    
    subgraph Domain["Domain 层"]
        C1["输入：Entity / Value Object"]
        C2["输出：Entity / Domain Event"]
    end
    
    subgraph Infra["Infrastructure 层"]
        D1["输入：Entity"]
        D2["输出：Entity / DO"]
    end
    
    Adapter -->|DTO| App
    App -->|Entity| Domain
    Domain -->|Entity| Infra
    
    style Adapter fill:#87CEEB
    style App fill:#90EE90
    style Domain fill:#90EE90
    style Infra fill:#FFB6C1
```

### 数据对象转换

| 对象 | 所属层 | 用途 |
|------|--------|------|
| DTO | Client/App | 跨层传输 |
| Entity | Domain | 业务逻辑载体 |
| DO | Infrastructure | 数据库映射 |

---

## 下一步

- [[COLA 架构概述|COLA-Architecture-zh-CN]] - 架构组件详解
- [[扩展点机制|Extension-Points-zh-CN]] - 业务扩展实现

