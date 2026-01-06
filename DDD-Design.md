# DDD 领域驱动设计

本项目以 RBAC（基于角色的访问控制）为例，展示如何在 COLA 架构中落地 DDD。

## 战略设计

### 限界上下文划分

将 RBAC 系统划分为四个限界上下文：

```mermaid
flowchart TB
    subgraph RBAC["RBAC 上下文"]
        RBAC_SERVICE["跨上下文业务协调"]
    end

    subgraph User["用户上下文"]
        USER_AGG["User 聚合根"]
    end

    subgraph Role["角色上下文"]
        ROLE_AGG["Role 聚合根"]
    end

    subgraph Permission["权限上下文"]
        PERM_AGG["Permission 聚合根"]
    end

    subgraph Menu["菜单上下文"]
        MENU_AGG["Menu 聚合根"]
    end

    RBAC_SERVICE --> User
    RBAC_SERVICE --> Role
    RBAC_SERVICE --> Permission
    RBAC_SERVICE --> Menu
    USER_AGG -.->|分配| ROLE_AGG
    ROLE_AGG -.->|关联| PERM_AGG
    ROLE_AGG -.->|关联| MENU_AGG

    style RBAC fill:#FFB6C1
    style User fill:#90EE90
    style Role fill:#87CEEB
    style Permission fill:#F0E68C
    style Menu fill:#DDA0DD
```

### 上下文关系

| 上下文 | 聚合根 | 关系 |
|--------|--------|------|
| 用户上下文 | User | 分配角色 |
| 角色上下文 | Role | 关联权限、菜单 |
| 权限上下文 | Permission | 被角色关联 |
| 菜单上下文 | Menu | 被角色关联 |
| RBAC 上下文 | - | 协调各上下文 |

## 战术设计

### 领域模型

#### 聚合根设计

```java
// 用户聚合根
public class User {
    private Long id;
    private Login login;           // 值对象
    private Email email;           // 值对象
    private Password password;     // 值对象
    private UserStatus status;     // 枚举
    
    // 工厂方法
    public static User create(Login login, Email email, Password password) {
        User user = new User();
        user.login = login;
        user.email = email;
        user.password = password;
        user.status = UserStatus.PENDING;
        user.registerEvent(new UserCreatedEvent(user));
        return user;
    }
    
    // 业务行为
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

#### 值对象设计

```java
// 邮箱值对象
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
    
    // equals 和 hashCode 基于 value 实现
}
```

#### 领域事件

```java
// 用户创建事件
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

### 防腐层（Gateway）

领域层定义接口，基础设施层实现：

```java
// 领域层定义接口
public interface UserGateway {
    User getById(Long id);
    void save(User user);
    void update(User user);
    boolean existsByLogin(Login login);
    boolean existsByEmail(Email email);
}

// 基础设施层实现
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

### 领域服务

处理跨聚合的业务逻辑：

```java
@DomainService
public class UserDomainService {
    
    @Autowired
    private UserGateway userGateway;
    
    public User createUser(Login login, Email email, Password password) {
        // 业务规则校验
        if (userGateway.existsByLogin(login)) {
            throw new BusinessException("登录名已存在");
        }
        if (userGateway.existsByEmail(email)) {
            throw new BusinessException("邮箱已被使用");
        }
        
        // 创建用户
        User user = User.create(login, email, password);
        userGateway.save(user);
        
        return user;
    }
}
```

### 状态机

管理实体状态转换：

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

## 代码结构

```
eden-demo-cola-domain/
├── user/                          # 用户限界上下文
│   ├── entity/
│   │   ├── User.java              # 聚合根
│   │   └── UserStatus.java        # 状态枚举
│   ├── valueobject/
│   │   ├── Login.java             # 登录账号
│   │   ├── Email.java             # 邮箱
│   │   └── Password.java          # 密码
│   ├── event/
│   │   ├── UserCreatedEvent.java
│   │   └── UserEmailChangedEvent.java
│   ├── domainservice/
│   │   └── UserDomainService.java
│   ├── gateway/
│   │   └── UserGateway.java       # 防腐层接口
│   ├── ability/
│   │   └── UserAbility.java       # 领域能力
│   └── statemachine/
│       └── UserStateMachine.java
├── role/                          # 角色限界上下文
├── permission/                    # 权限限界上下文
├── menu/                          # 菜单限界上下文
└── rbac/                          # RBAC 协调上下文
    └── domainservice/
        └── RbacDomainService.java
```

## 设计原则总结

| 原则 | 说明 | 示例 |
|------|------|------|
| 聚合根 | 聚合的入口，保证一致性 | User、Role、Permission、Menu |
| 值对象 | 无唯一标识，不可变 | Login、Email、Password |
| 领域事件 | 记录重要业务事件 | UserCreatedEvent |
| 领域服务 | 跨聚合业务逻辑 | UserDomainService |
| 防腐层 | 隔离领域与基础设施 | UserGateway |
| 依赖倒置 | 领域定义接口，基础设施实现 | Gateway 接口与实现 |

## 充血模型 vs 贫血模型

本项目采用**充血模型**：

| 特性 | 贫血模型 | 充血模型 |
|------|----------|----------|
| 业务逻辑位置 | Service 层 | 实体内部 |
| 实体职责 | 仅数据载体 | 数据 + 行为 |
| 可测试性 | 依赖 Service | 实体可独立测试 |
| 代码组织 | 按技术分层 | 按业务领域 |

## 下一步

- [[COLA 架构概述|COLA-Architecture]] - 理解整体架构
- [[组件集成指南|Component-Integration]] - 集成中间件
