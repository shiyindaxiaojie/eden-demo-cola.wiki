# 限界上下文

**🌐 Language: [English](Bounded-Context) | 中文**

限界上下文（Bounded Context）是 DDD 战略设计的核心概念，用于划分业务边界。

---

## 什么是限界上下文

> 一个明确的边界，在这个边界内，领域模型的术语有明确且一致的含义。

### 为什么需要边界

同一个词在不同场景下含义不同：

| 术语 | 电商上下文 | 物流上下文 | 财务上下文 |
|------|-----------|-----------|-----------|
| 订单 | 商品、价格、优惠 | 包裹、路线、时效 | 应收、发票、对账 |
| 用户 | 买家、收货地址 | 收件人、签收 | 付款方、开票信息 |
| 商品 | SKU、库存、价格 | 重量、体积、易碎 | 成本、税率 |

如果用一个模型表示所有场景，会导致：
- 模型臃肿，字段爆炸
- 修改一处影响多处
- 团队协作冲突

---

## 本项目的上下文划分

以 RBAC（基于角色的访问控制）为例：

```mermaid
flowchart TB
    subgraph RBAC["RBAC 系统"]
        subgraph User["用户上下文"]
            USER["User 聚合根<br/>Login / Email / Password"]
        end
        
        subgraph Role["角色上下文"]
            ROLE["Role 聚合根<br/>RoleCode / RoleName"]
        end
        
        subgraph Permission["权限上下文"]
            PERM["Permission 聚合根<br/>PermCode / PermType"]
        end
        
        subgraph Menu["菜单上下文"]
            MENU["Menu 聚合根<br/>MenuPath / MenuStatus"]
        end
        
        subgraph Coordinator["RBAC 协调上下文"]
            COORD["跨上下文业务<br/>用户分配角色<br/>角色关联权限"]
        end
    end
    
    COORD --> User
    COORD --> Role
    COORD --> Permission
    COORD --> Menu
    USER -.->|分配| ROLE
    ROLE -.->|关联| PERM
    ROLE -.->|关联| MENU
    
    style User fill:#90EE90
    style Role fill:#87CEEB
    style Permission fill:#F0E68C
    style Menu fill:#DDA0DD
    style Coordinator fill:#FFB6C1
```

### 上下文职责

| 上下文 | 聚合根 | 核心职责 |
|--------|--------|----------|
| 用户上下文 | User | 用户生命周期管理（创建、激活、锁定） |
| 角色上下文 | Role | 角色定义与状态管理 |
| 权限上下文 | Permission | 权限定义与层级管理 |
| 菜单上下文 | Menu | 菜单结构与可见性 |
| RBAC 上下文 | - | 跨上下文协调（分配、关联） |

---

## 上下文关系

### 关系类型

| 关系 | 说明 | 示例 |
|------|------|------|
| 合作关系 | 两个上下文紧密协作 | 用户 ↔ 角色 |
| 客户-供应商 | 下游依赖上游 | 订单 → 商品 |
| 防腐层 | 隔离外部系统 | 本系统 → 第三方支付 |
| 共享内核 | 共享部分模型 | 多个上下文共享基础类型 |

---

## 代码组织

### 按上下文划分目录

```
eden-demo-cola-domain/
├── user/                          # 用户上下文
│   ├── entity/
│   │   ├── User.java              # 聚合根
│   │   └── UserStatus.java
│   ├── valueobject/
│   │   ├── Login.java
│   │   ├── Email.java
│   │   └── Password.java
│   ├── event/
│   │   └── UserCreatedEvent.java
│   ├── gateway/
│   │   └── UserGateway.java
│   └── domainservice/
│       └── UserDomainService.java
│
├── role/                          # 角色上下文
├── permission/                    # 权限上下文
├── menu/                          # 菜单上下文
└── rbac/                          # RBAC 协调上下文
    └── domainservice/
        └── RbacDomainService.java
```

### 上下文间通信

**方式一：领域服务协调**

```java
@DomainService
public class RbacDomainService {
    
    private final UserGateway userGateway;
    private final RoleGateway roleGateway;
    
    public void assignRole(Long userId, Long roleId) {
        User user = userGateway.getById(userId);
        Role role = roleGateway.getById(roleId);
        
        // 业务规则校验
        if (!user.canAssignRole()) {
            throw new BusinessException("用户状态不允许分配角色");
        }
        if (!role.isEnabled()) {
            throw new BusinessException("角色已禁用");
        }
        
        // 执行分配
        user.assignRole(role.getId());
        userGateway.update(user);
    }
}
```

**方式二：领域事件解耦**

```java
// 用户上下文发布事件
public class User {
    public void disable() {
        this.status = UserStatus.DISABLED;
        this.registerEvent(new UserDisabledEvent(this.id));
    }
}

// RBAC 上下文监听事件
@Component
public class UserDisabledEventHandler {
    
    @EventListener
    public void handle(UserDisabledEvent event) {
        // 清理用户的角色关联
        rbacDomainService.revokeAllRoles(event.getUserId());
    }
}
```

---

## 划分原则

### 1. 语言边界

当同一术语在不同场景有不同含义时，需要划分边界。

### 2. 业务能力

按业务能力（Business Capability）划分，而非技术功能。

```
❌ 按技术划分：
├── controller/
├── service/
├── dao/
└── entity/

✅ 按业务划分：
├── user/           # 用户能力
├── order/          # 订单能力
├── payment/        # 支付能力
└── inventory/      # 库存能力
```

### 3. 团队边界

康威定律：系统设计反映组织结构。上下文边界应与团队边界对齐。

### 4. 变化频率

变化频率不同的业务应分开，避免相互影响。

---

## 常见问题

### Q: 上下文之间如何共享数据？

A: 通过 ID 引用，而非对象引用：

```java
// ❌ 直接引用其他上下文的实体
public class User {
    private List<Role> roles;  // 跨上下文引用
}

// ✅ 通过 ID 引用
public class User {
    private List<Long> roleIds;  // 只存 ID
}
```

### Q: 上下文可以共享数据库表吗？

A: 不建议。每个上下文应有独立的数据存储，通过 API 或事件通信。

### Q: 如何处理跨上下文事务？

A: 优先使用最终一致性（领域事件），避免分布式事务。

---

## 下一步

- [[DDD 战术设计|DDD-Design-zh-CN]] - 上下文内部的设计模式
- [[领域事件|Domain-Events-zh-CN]] - 上下文间的解耦通信

