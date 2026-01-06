# 扩展点机制

**🌐 Language: [English](Extension-Points) | 中文**

COLA 提供扩展点（Extension Point）机制，支持在不修改核心代码的情况下实现业务定制。

---

## 为什么需要扩展点

### 场景：不同类型用户的注册逻辑

```java
// ❌ 传统方式：if-else 堆积
public class UserService {
    public void register(User user, String userType) {
        validateBasicInfo(user);
        
        if ("vip".equals(userType)) {
            grantVipPrivileges(user);
            sendVipWelcomeEmail(user);
        } else if ("enterprise".equals(userType)) {
            verifyEnterpriseLicense(user);
            assignEnterpriseQuota(user);
        } else if ("trial".equals(userType)) {
            setTrialExpiration(user);
        }
        // 新增用户类型需要修改这里...
        
        userRepository.save(user);
    }
}
```

问题：
- 违反开闭原则（OCP）
- 代码膨胀，难以维护
- 新增类型需要修改核心代码

---

## 扩展点设计

```mermaid
flowchart TB
    subgraph Core["核心代码"]
        EXT["扩展点接口<br/>UserRegisterExtPt"]
        EXEC["扩展执行器<br/>ExtensionExecutor"]
    end
    
    subgraph Extensions["扩展实现"]
        DEFAULT["默认实现<br/>@Extension"]
        VIP["VIP 扩展<br/>@Extension(bizId='vip')"]
        ENT["企业扩展<br/>@Extension(bizId='enterprise')"]
    end
    
    EXEC --> EXT
    EXT -.-> DEFAULT
    EXT -.-> VIP
    EXT -.-> ENT
    
    style Core fill:#90EE90
    style Extensions fill:#87CEEB
```

### 1. 定义扩展点接口

```java
@ExtensionPoint
public interface UserRegisterExtPt {
    void validateBeforeRegister(User user);
    void afterRegister(User user);
}
```

### 2. 实现默认扩展

```java
@Extension
public class DefaultUserRegisterExt implements UserRegisterExtPt {
    
    @Override
    public void validateBeforeRegister(User user) {
        if (user.getEmail() == null) {
            throw new BusinessException("邮箱不能为空");
        }
    }
    
    @Override
    public void afterRegister(User user) {
        emailService.sendWelcomeEmail(user);
    }
}
```

### 3. 实现业务扩展

```java
@Extension(bizId = "vip")
public class VipUserRegisterExt implements UserRegisterExtPt {
    
    @Override
    public void validateBeforeRegister(User user) {
        if (user.getInviteCode() == null) {
            throw new BusinessException("VIP 用户需要邀请码");
        }
    }
    
    @Override
    public void afterRegister(User user) {
        privilegeService.grantVipPrivileges(user);
        emailService.sendVipWelcomeEmail(user);
    }
}
```

### 4. 使用扩展点

```java
@Service
public class UserRegisterCmdExe {
    
    @Autowired
    private ExtensionExecutor extensionExecutor;
    
    public void execute(UserRegisterCmd cmd) {
        User user = UserAssembler.toEntity(cmd);
        
        // 执行扩展点：注册前校验
        extensionExecutor.executeVoid(
            UserRegisterExtPt.class,
            cmd.getBizId(),  // "vip" / "enterprise" / null
            ext -> ext.validateBeforeRegister(user)
        );
        
        // 核心逻辑
        userGateway.save(user);
        
        // 执行扩展点：注册后处理
        extensionExecutor.executeVoid(
            UserRegisterExtPt.class,
            cmd.getBizId(),
            ext -> ext.afterRegister(user)
        );
    }
}
```

---

## 扩展坐标

COLA 使用三维坐标定位扩展实现：

| 维度 | 说明 | 示例 |
|------|------|------|
| bizId | 业务身份 | vip、enterprise、trial |
| useCase | 用例 | register、login、pay |
| scenario | 场景 | mobile、web、api |

```java
@Extension(bizId = "vip", useCase = "register", scenario = "mobile")
public class VipMobileRegisterExt implements UserRegisterExtPt {
    // VIP 用户在移动端注册的特殊逻辑
}
```

### 匹配优先级

```mermaid
flowchart TB
    A["bizId + useCase + scenario"] -->|完全匹配| FOUND
    A -->|未找到| B
    B["bizId + useCase"] -->|场景默认| FOUND
    B -->|未找到| C
    C["bizId"] -->|用例默认| FOUND
    C -->|未找到| D
    D["默认实现"] -->|无 bizId| FOUND
    
    FOUND["返回扩展实现"]
    
    style FOUND fill:#90EE90
```

---

## 扩展点 vs 策略模式

| 特性 | 策略模式 | COLA 扩展点 |
|------|----------|-------------|
| 选择方式 | 手动注入/工厂 | 自动路由 |
| 维度 | 单维度 | 多维度（bizId/useCase/scenario） |
| 默认实现 | 需手动处理 | 自动 fallback |
| 注册方式 | 代码配置 | 注解声明 |

---

## 实际应用

### 订单价格计算

```java
@ExtensionPoint
public interface OrderPriceExtPt {
    BigDecimal calculatePrice(Order order);
}

@Extension(bizId = "normal")
public class NormalOrderPriceExt implements OrderPriceExtPt {
    public BigDecimal calculatePrice(Order order) {
        return order.getOriginalPrice();  // 原价
    }
}

@Extension(bizId = "vip")
public class VipOrderPriceExt implements OrderPriceExtPt {
    public BigDecimal calculatePrice(Order order) {
        return order.getOriginalPrice()
            .multiply(new BigDecimal("0.9"));  // 9 折
    }
}
```

---

## 最佳实践

### 1. 扩展点粒度

```java
// ❌ 粒度太粗
public interface UserExtPt {
    void beforeRegister(User user);
    void afterRegister(User user);
    void beforeLogin(User user);
    void afterLogin(User user);
}

// ✅ 粒度适中：按用例拆分
public interface UserRegisterExtPt { }
public interface UserLoginExtPt { }
```

### 2. 始终提供默认实现

```java
@Extension  // 无 bizId，作为默认
public class DefaultUserRegisterExt implements UserRegisterExtPt {
    // 默认行为
}
```

### 3. 扩展点命名

使用 `ExtPt` 后缀：

```java
UserRegisterExtPt      // ✅
UserRegisterExtension  // ❌
UserRegisterHandler    // ❌
```

---

## 下一步

- [[设计原则|Design-Principles-zh-CN]] - 理解开闭原则
- [[COLA 架构概述|COLA-Architecture-zh-CN]] - 整体架构设计

