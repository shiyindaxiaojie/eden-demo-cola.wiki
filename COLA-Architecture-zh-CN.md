# COLA 架构概述

**🌐 语言: [English](COLA-Architecture) | 中文**

## 什么是 COLA

COLA（Clean Object-oriented Layered Architecture）是阿里巴巴开源的应用架构，融合了多种架构思想：

| 架构思想 | COLA 中的体现 |
|----------|---------------|
| 整洁架构 | 业务逻辑在中心，不依赖外部 |
| 六边形架构 | Adapter（入站）+ Infrastructure（出站） |
| 洋葱架构 | 由外向内依赖，核心不依赖外层 |
| DDD | 聚合根、值对象、领域事件、防腐层 |
| CQRS | 命令和查询分离处理 |

## 核心理念

### 1. 以业务为核心

业务逻辑位于架构中心（Domain 层），不依赖任何技术框架。

```
外部请求 → Adapter → App → Domain ← Infrastructure ← 外部资源
                            ↑
                       业务逻辑在这里
```

### 2. 依赖倒置

传统架构：`业务层 → 数据层`（业务依赖技术）

COLA 架构：`数据层 → 业务层`（技术依赖业务）

```java
// Domain 层定义接口（不依赖任何技术）
public interface UserGateway {
    User getById(Long id);
}

// Infrastructure 层实现接口（依赖 Domain 层）
public class UserGatewayImpl implements UserGateway {
    @Autowired
    private UserMapper userMapper;  // 技术细节
}
```

### 3. 分离关注点

| 复杂度类型 | 处理层 | 示例 |
|-----------|--------|------|
| 业务复杂度 | Domain | 用户状态流转规则、权限校验 |
| 技术复杂度 | Infrastructure | 数据库访问、缓存、消息队列 |

---

## 架构组件图

```mermaid
flowchart TB
    subgraph Adapters["主动适配器"]
        direction LR
        REST["REST API"]
        RPC["RPC Provider"]
        MQ["MQ Consumer"]
        JOB["Job Scheduler"]
    end

    subgraph Adapter["Adapter 层"]
        AL["eden-demo-cola-adapter<br/>协议适配、参数校验"]
    end

    subgraph App["App 层"]
        APL["eden-demo-cola-app<br/>CQRS: Command / Query"]
    end

    subgraph Domain["Domain 层"]
        DL["eden-demo-cola-domain<br/>聚合根、实体、值对象<br/>领域服务、Gateway 接口"]
    end

    subgraph Infra["Infrastructure 层"]
        IL["eden-demo-cola-infrastructure<br/>数据库、缓存、MQ、RPC Client<br/>Gateway 实现"]
    end

    subgraph Drivers["被动驱动器"]
        direction LR
        MYSQL[("MySQL")]
        REDIS[("Redis")]
        MQP[("MQ")]
        ES[("Elasticsearch")]
    end

    Adapters --> Adapter
    Adapter --> App
    App --> Domain
    App --> Infra
    IL -.->|依赖倒置| DL
    Infra --> Drivers

    style AL fill:#90EE90
    style APL fill:#90EE90
    style DL fill:#90EE90
    style IL fill:#FFB6C1
```

---

## 六边形架构映射

| 六边形架构 | COLA 架构 | 说明 |
|-----------|----------|------|
| 入站适配器 | Adapter 层 | 接收外部请求（HTTP/RPC/MQ） |
| 应用核心 | App + Domain 层 | 业务逻辑 |
| 出站适配器 | Infrastructure 层 | 调用外部服务 |
| 端口 | Gateway 接口 | 抽象定义（在 Domain 层） |

---

## CQRS 模式

COLA 采用 CQRS（Command Query Responsibility Segregation）模式，命令和查询走不同路径：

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
| 命令 | App → Domain → Infrastructure | 经过领域层，保证业务规则 |
| 查询 | App → Infrastructure | 绕过领域层，提升性能 |

### 为什么查询可以绕过 Domain？

- 查询不改变状态，无需业务规则校验
- 复杂查询（多表关联、聚合统计）在 Domain 层难以表达
- 直接查询性能更好

---

## 模块职责

| 模块 | 职责 | 依赖 |
|------|------|------|
| **Adapter** | 入站适配（REST/RPC/MQ/Job） | App |
| **App** | 用例编排、CQRS、事务边界 | Domain, Infrastructure |
| **Domain** | 核心业务逻辑、聚合根、领域服务 | Client（仅 DTO） |
| **Infrastructure** | 技术实现、Gateway 实现 | Domain |
| **Client** | 对外 API 定义、DTO | 无 |
| **Start** | 启动入口、配置管理 | 全部 |

### 关键依赖原则

```
Infrastructure → Domain（依赖倒置）
Domain 不依赖 Infrastructure
```

---

## 下一步

- [[为什么选择 COLA|Why-COLA-zh-CN]] - 理解 COLA 解决的问题
- [[设计原则|Design-Principles-zh-CN]] - SOLID 原则在 COLA 中的体现
- [[DDD 战术设计|DDD-Design-zh-CN]] - 聚合根、值对象、领域事件
