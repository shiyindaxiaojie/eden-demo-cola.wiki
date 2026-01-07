# Bounded Context

**🌐 Language: English | [中文](Bounded-Context-zh-CN)**

Bounded Context is a core concept in DDD strategic design, used to define business boundaries.

---

## What is Bounded Context

> A clear boundary within which a domain model's terms have explicit and consistent meanings.

### Why Boundaries Are Needed

The same word has different meanings in different contexts:

| Term | E-commerce Context | Logistics Context | Finance Context |
|------|-------------------|-------------------|-----------------|
| Order | Products, price, discounts | Package, route, delivery time | Receivables, invoice, reconciliation |
| User | Buyer, shipping address | Recipient, signature | Payer, billing info |
| Product | SKU, inventory, price | Weight, volume, fragile | Cost, tax rate |

Using one model for all scenarios leads to:
- Bloated models with exploding fields
- Changes in one place affect multiple places
- Team collaboration conflicts

---

## Context Division in This Project

Using RBAC (Role-Based Access Control) as an example:

```mermaid
flowchart TB
    subgraph RBAC["RBAC System"]
        subgraph User["User Context"]
            USER["User Aggregate Root<br/>Login / Email / Password"]
        end
        
        subgraph Role["Role Context"]
            ROLE["Role Aggregate Root<br/>RoleCode / RoleName"]
        end
        
        subgraph Permission["Permission Context"]
            PERM["Permission Aggregate Root<br/>PermCode / PermType"]
        end
        
        subgraph Menu["Menu Context"]
            MENU["Menu Aggregate Root<br/>MenuPath / MenuStatus"]
        end
        
        subgraph Coordinator["RBAC Coordinator Context"]
            COORD["Cross-context business<br/>Assign roles to users<br/>Associate permissions with roles"]
        end
    end
    
    COORD --> User
    COORD --> Role
    COORD --> Permission
    COORD --> Menu
    USER -.->|assign| ROLE
    ROLE -.->|associate| PERM
    ROLE -.->|associate| MENU
    
    style User fill:#90EE90
    style Role fill:#87CEEB
    style Permission fill:#F0E68C
    style Menu fill:#DDA0DD
    style Coordinator fill:#FFB6C1
```

### Context Responsibilities

| Context | Aggregate Root | Core Responsibility |
|---------|----------------|---------------------|
| User Context | User | User lifecycle management (create, activate, lock) |
| Role Context | Role | Role definition and state management |
| Permission Context | Permission | Permission definition and hierarchy management |
| Menu Context | Menu | Menu structure and visibility |
| RBAC Context | - | Cross-context coordination (assignment, association) |

---

## Context Relationships

### Relationship Types

| Relationship | Description | Example |
|--------------|-------------|---------|
| Partnership | Two contexts collaborate closely | User ↔ Role |
| Customer-Supplier | Downstream depends on upstream | Order → Product |
| Anti-Corruption Layer | Isolate external systems | Our system → Third-party payment |
| Shared Kernel | Share partial models | Multiple contexts share base types |

---

## Code Organization

### Directory Structure by Context

```
eden-demo-cola-domain/
├── user/                          # User context
│   ├── entity/
│   │   ├── User.java              # Aggregate root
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
├── role/                          # Role context
├── permission/                    # Permission context
├── menu/                          # Menu context
└── rbac/                          # RBAC coordinator context
    └── domainservice/
        └── RbacDomainService.java
```

### Inter-Context Communication

**Method 1: Domain Service Coordination**

```java
@DomainService
public class RbacDomainService {
    
    private final UserGateway userGateway;
    private final RoleGateway roleGateway;
    
    public void assignRole(Long userId, Long roleId) {
        User user = userGateway.getById(userId);
        Role role = roleGateway.getById(roleId);
        
        // Business rule validation
        if (!user.canAssignRole()) {
            throw new BusinessException("User status does not allow role assignment");
        }
        if (!role.isEnabled()) {
            throw new BusinessException("Role is disabled");
        }
        
        // Execute assignment
        user.assignRole(role.getId());
        userGateway.update(user);
    }
}
```

**Method 2: Domain Event Decoupling**

```java
// User context publishes event
public class User {
    public void disable() {
        this.status = UserStatus.DISABLED;
        this.registerEvent(new UserDisabledEvent(this.id));
    }
}

// RBAC context listens to event
@Component
public class UserDisabledEventHandler {
    
    @EventListener
    public void handle(UserDisabledEvent event) {
        // Clean up user's role associations
        rbacDomainService.revokeAllRoles(event.getUserId());
    }
}
```

---

## Division Principles

### 1. Language Boundary

When the same term has different meanings in different scenarios, boundaries are needed.

### 2. Business Capability

Divide by business capability, not technical function.

```
❌ Divided by technology:
├── controller/
├── service/
├── dao/
└── entity/

✅ Divided by business:
├── user/           # User capability
├── order/          # Order capability
├── payment/        # Payment capability
└── inventory/      # Inventory capability
```

### 3. Team Boundary

Conway's Law: System design reflects organizational structure. Context boundaries should align with team boundaries.

### 4. Change Frequency

Business with different change frequencies should be separated to avoid mutual impact.

---

## Common Questions

### Q: How to share data between contexts?

A: Through ID references, not object references:

```java
// ❌ Direct reference to other context's entity
public class User {
    private List<Role> roles;  // Cross-context reference
}

// ✅ Reference by ID
public class User {
    private List<Long> roleIds;  // Only store IDs
}
```

### Q: Can contexts share database tables?

A: Not recommended. Each context should have independent data storage, communicating through APIs or events.

### Q: How to handle cross-context transactions?

A: Prefer eventual consistency (domain events), avoid distributed transactions.

---

## Next Steps

- [[DDD Tactical Design|DDD-Design]] - Design patterns within contexts
- [[Domain Events|Domain-Events]] - Decoupled communication between contexts

