# Extension Points

**🌐 Language: English | [中文](Extension-Points-zh-CN)**

COLA provides an Extension Point mechanism to support business customization without modifying core code.

---

## Why Extension Points Are Needed

### Scenario: Different registration logic for different user types

```java
// ❌ Traditional approach: if-else accumulation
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
        // Adding new user types requires modifying here...
        
        userRepository.save(user);
    }
}
```

Problems:
- Violates Open-Closed Principle (OCP)
- Code bloat, hard to maintain
- Adding new types requires modifying core code

---

## Extension Point Design

```mermaid
flowchart TB
    subgraph Core["Core Code"]
        EXT["Extension Point Interface<br/>UserRegisterExtPt"]
        EXEC["Extension Executor<br/>ExtensionExecutor"]
    end
    
    subgraph Extensions["Extension Implementations"]
        DEFAULT["Default Implementation<br/>@Extension"]
        VIP["VIP Extension<br/>@Extension(bizId='vip')"]
        ENT["Enterprise Extension<br/>@Extension(bizId='enterprise')"]
    end
    
    EXEC --> EXT
    EXT -.-> DEFAULT
    EXT -.-> VIP
    EXT -.-> ENT
    
    style Core fill:#90EE90
    style Extensions fill:#87CEEB
```

### 1. Define Extension Point Interface

```java
@ExtensionPoint
public interface UserRegisterExtPt {
    void validateBeforeRegister(User user);
    void afterRegister(User user);
}
```

### 2. Implement Default Extension

```java
@Extension
public class DefaultUserRegisterExt implements UserRegisterExtPt {
    
    @Override
    public void validateBeforeRegister(User user) {
        if (user.getEmail() == null) {
            throw new BusinessException("Email cannot be empty");
        }
    }
    
    @Override
    public void afterRegister(User user) {
        emailService.sendWelcomeEmail(user);
    }
}
```

### 3. Implement Business Extension

```java
@Extension(bizId = "vip")
public class VipUserRegisterExt implements UserRegisterExtPt {
    
    @Override
    public void validateBeforeRegister(User user) {
        if (user.getInviteCode() == null) {
            throw new BusinessException("VIP users require an invite code");
        }
    }
    
    @Override
    public void afterRegister(User user) {
        privilegeService.grantVipPrivileges(user);
        emailService.sendVipWelcomeEmail(user);
    }
}
```

### 4. Use Extension Point

```java
@Service
public class UserRegisterCmdExe {
    
    @Autowired
    private ExtensionExecutor extensionExecutor;
    
    public void execute(UserRegisterCmd cmd) {
        User user = UserAssembler.toEntity(cmd);
        
        // Execute extension point: pre-registration validation
        extensionExecutor.executeVoid(
            UserRegisterExtPt.class,
            cmd.getBizId(),  // "vip" / "enterprise" / null
            ext -> ext.validateBeforeRegister(user)
        );
        
        // Core logic
        userGateway.save(user);
        
        // Execute extension point: post-registration processing
        extensionExecutor.executeVoid(
            UserRegisterExtPt.class,
            cmd.getBizId(),
            ext -> ext.afterRegister(user)
        );
    }
}
```

---

## Extension Coordinates

COLA uses three-dimensional coordinates to locate extension implementations:

| Dimension | Description | Example |
|-----------|-------------|---------|
| bizId | Business identity | vip, enterprise, trial |
| useCase | Use case | register, login, pay |
| scenario | Scenario | mobile, web, api |

```java
@Extension(bizId = "vip", useCase = "register", scenario = "mobile")
public class VipMobileRegisterExt implements UserRegisterExtPt {
    // Special logic for VIP user registration on mobile
}
```

### Matching Priority

```mermaid
flowchart TB
    A["bizId + useCase + scenario"] -->|Exact match| FOUND
    A -->|Not found| B
    B["bizId + useCase"] -->|Scenario default| FOUND
    B -->|Not found| C
    C["bizId"] -->|Use case default| FOUND
    C -->|Not found| D
    D["Default implementation"] -->|No bizId| FOUND
    
    FOUND["Return extension implementation"]
    
    style FOUND fill:#90EE90
```

---

## Extension Points vs Strategy Pattern

| Feature | Strategy Pattern | COLA Extension Points |
|---------|------------------|----------------------|
| Selection method | Manual injection/factory | Automatic routing |
| Dimensions | Single dimension | Multi-dimensional (bizId/useCase/scenario) |
| Default implementation | Manual handling | Automatic fallback |
| Registration method | Code configuration | Annotation declaration |

---

## Practical Applications

### Order Price Calculation

```java
@ExtensionPoint
public interface OrderPriceExtPt {
    BigDecimal calculatePrice(Order order);
}

@Extension(bizId = "normal")
public class NormalOrderPriceExt implements OrderPriceExtPt {
    public BigDecimal calculatePrice(Order order) {
        return order.getOriginalPrice();  // Original price
    }
}

@Extension(bizId = "vip")
public class VipOrderPriceExt implements OrderPriceExtPt {
    public BigDecimal calculatePrice(Order order) {
        return order.getOriginalPrice()
            .multiply(new BigDecimal("0.9"));  // 10% discount
    }
}
```

---

## Best Practices

### 1. Extension Point Granularity

```java
// ❌ Too coarse-grained
public interface UserExtPt {
    void beforeRegister(User user);
    void afterRegister(User user);
    void beforeLogin(User user);
    void afterLogin(User user);
}

// ✅ Appropriate granularity: split by use case
public interface UserRegisterExtPt { }
public interface UserLoginExtPt { }
```

### 2. Always Provide Default Implementation

```java
@Extension  // No bizId, serves as default
public class DefaultUserRegisterExt implements UserRegisterExtPt {
    // Default behavior
}
```

### 3. Extension Point Naming

Use `ExtPt` suffix:

```java
UserRegisterExtPt      // ✅
UserRegisterExtension  // ❌
UserRegisterHandler    // ❌
```

---

## Next Steps

- [[Design Principles|Design-Principles]] - Understand Open-Closed Principle
- [[COLA Architecture Overview|COLA-Architecture]] - Overall architecture design

