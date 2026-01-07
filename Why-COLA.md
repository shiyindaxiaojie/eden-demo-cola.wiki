# 为什么选择 COLA

## 传统分层架构的问题

大多数 Java 项目采用经典的三层架构：

```
Controller → Service → DAO
```

随着业务复杂度增长，这种架构暴露出明显问题：

### 1. Service 层膨胀

所有业务逻辑堆积在 Service 层，导致：
- 单个 Service 类动辄上千行
- 业务规则散落各处，难以复用
- 修改一处影响多处，回归测试成本高

### 2. 贫血模型

实体类沦为纯数据载体（getter/setter），业务逻辑全在 Service：

```java
// 贫血模型：User 只是数据容器
public class User {
    private String email;
    // getter/setter...
}

// 业务逻辑在 Service
public class UserService {
    public void changeEmail(User user, String newEmail) {
        if (!isValidEmail(newEmail)) {
            throw new Exception("邮箱格式错误");
        }
        user.setEmail(newEmail);
        userDao.update(user);
        sendNotification(user);
    }
}
```

问题：
- User 对象可以被任意修改，无法保证数据一致性
- 业务规则（邮箱校验）无法复用
- 单元测试必须依赖 Service

### 3. 技术与业务耦合

Service 层同时处理：
- 业务规则
- 事务管理
- 缓存逻辑
- 外部调用

导致业务代码被技术细节淹没。

---

## COLA 如何解决

### 1. 充血模型

业务逻辑内聚到实体：

```java
// 充血模型：User 封装业务行为
public class User {
    private Email email;  // 值对象，自带校验
    
    public void changeEmail(Email newEmail) {
        Email oldEmail = this.email;
        this.email = newEmail;
        // 注册领域事件
        this.registerEvent(new UserEmailChangedEvent(this, oldEmail, newEmail));
    }
}

// 值对象保证数据有效性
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

优势：
- 实体可独立测试，不依赖 Service
- 业务规则集中，易于维护
- 值对象保证数据始终有效

### 2. 分离关注点

```mermaid
flowchart TB
    subgraph Adapter["Adapter 层"]
        A["入站适配：REST / RPC / MQ"]
    end
    
    subgraph App["App 层"]
        B["用例编排、CQRS 分发"]
    end
    
    subgraph Domain["Domain 层"]
        C["核心业务逻辑<br/>不依赖任何技术实现"]
    end
    
    subgraph Infra["Infrastructure 层"]
        D["技术实现、Gateway<br/>实现 Domain 定义的接口"]
    end
    
    Adapter --> App
    App --> Domain
    App --> Infra
    Infra -.->|依赖倒置| Domain
    
    style Adapter fill:#87CEEB
    style App fill:#90EE90
    style Domain fill:#90EE90
    style Infra fill:#FFB6C1
```

- **业务复杂度**：Domain 层处理
- **技术复杂度**：Infrastructure 层处理
- **用例编排**：App 层处理

### 3. 依赖倒置

Domain 层定义接口，Infrastructure 层实现：

```java
// Domain 层定义（不依赖任何技术）
public interface UserGateway {
    User getById(Long id);
    void save(User user);
}

// Infrastructure 层实现（依赖 MyBatis）
@Component
public class UserGatewayImpl implements UserGateway {
    @Autowired
    private UserMapper userMapper;
    
    @Override
    public User getById(Long id) {
        UserDO userDO = userMapper.selectById(id);
        return UserConverter.toEntity(userDO);
    }
}
```

优势：
- Domain 层可独立测试（Mock Gateway）
- 更换持久化技术不影响业务逻辑
- 清晰的边界和职责

---

## 架构对比

| 特性 | 传统三层 | COLA |
|------|----------|------|
| 业务逻辑位置 | Service 层 | Domain 层（实体内） |
| 实体模型 | 贫血模型 | 充血模型 |
| 技术依赖 | 业务代码依赖技术 | 技术依赖业务（倒置） |
| 可测试性 | 需要完整上下文 | 实体可独立测试 |
| 扩展性 | 修改 Service | 扩展点机制 |
| 学习曲线 | 低 | 中等 |

---

## 适用场景

### ✅ 适合使用 COLA

- 业务逻辑复杂，规则多变
- 团队规模较大，需要清晰边界
- 长期维护的核心系统
- 需要高可测试性

### ❌ 不适合使用 COLA

- 简单 CRUD 应用
- 短期项目或原型验证
- 团队对 DDD 不熟悉且无学习时间

---

## 下一步

- [[COLA 架构概述|COLA-Architecture]] - 深入了解架构细节
- [[DDD 战术设计|DDD-Design]] - 学习 DDD 实现模式
