# COLA 架构概述

## 什么是 COLA

COLA（Clean Object-oriented Layered Architecture）是阿里巴巴开源的应用架构，它融合了多种架构思想：

- **整洁架构**（Clean Architecture）
- **六边形架构**（Hexagonal Architecture）
- **洋葱架构**（Onion Architecture）
- **DDD 领域驱动设计**
- **CQRS 命令查询分离**
- **SOLID 设计原则**

## 核心理念

### 1. 以业务为核心

业务逻辑位于架构中心，不依赖外部技术实现。

### 2. 依赖倒置

高层模块不依赖低层模块，两者都依赖抽象。领域层定义接口，基础设施层实现接口。

### 3. 分离关注点

- **业务复杂度**：由领域层处理
- **技术复杂度**：由基础设施层处理

## 架构组件图

```mermaid
flowchart TB
    subgraph ActiveAdapters["主动适配器"]
        direction LR
        RPC_CLIENT(["RPC Client"])
        APP_TERMINAL(["APP Terminal"])
        MQ_CONSUMER(["MQ Consumer"])
        JOB(["Job Scheduler"])
    end

    subgraph Adapter["适配层 Adapter"]
        ADAPTER_LAYER["eden-demo-cola-adapter<br/>入站适配器：REST / RPC / Job / MQ"]
    end

    subgraph App["应用层 App"]
        APP_LAYER["eden-demo-cola-app<br/>CQRS: Command / Query"]
    end

    subgraph Domain["领域层 Domain"]
        DOMAIN_LAYER["eden-demo-cola-domain<br/>聚合根 / 实体 / 值对象 / 事件<br/>领域服务 / Gateway 接口"]
    end

    subgraph Infra["基础设施层 Infrastructure"]
        INFRA_LAYER["eden-demo-cola-infrastructure<br/>数据库 / 缓存 / MQ / RPC Client<br/>Gateway 实现"]
    end

    subgraph PassiveDrivers["被动驱动器"]
        direction LR
        MYSQL[("MySQL")]
        REDIS[("Redis")]
        MQ[("MQ")]
        ES[("Elasticsearch")]
    end

    ActiveAdapters --> Adapter
    Adapter --> App
    App --> Domain
    App --> Infra
    INFRA_LAYER -.->|依赖倒置| DOMAIN_LAYER
    Infra --> PassiveDrivers

    style ADAPTER_LAYER fill:#90EE90
    style APP_LAYER fill:#90EE90
    style DOMAIN_LAYER fill:#90EE90
    style INFRA_LAYER fill:#90EE90
```

## 六边形架构映射

| 六边形架构 | COLA 架构 | 说明 |
|-----------|----------|------|
| 入站适配器 | Adapter 层 | 接收外部请求 |
| 应用核心 | App + Domain 层 | 业务逻辑 |
| 出站适配器 | Infrastructure 层 | 调用外部服务 |
| 端口 | Gateway 接口 | 抽象定义 |

## CQRS 模式

COLA 架构采用 CQRS（Command Query Responsibility Segregation）模式：

### 命令流程（写操作）

```
Controller → CommandService → CmdExecutor → Domain → Gateway → Database
```

- 经过领域层处理业务逻辑
- 保证数据一致性

### 查询流程（读操作）

```
Controller → QueryService → QryExecutor → Mapper → Database
```

- 绕过领域层，直接查询
- 提升查询性能

## 运行时序图

### 场景一：HTTP 更新请求

```
1. 主动适配器 → Adapter: 发送写请求
2. Adapter → App: 组装 DTO
3. App: CQRS 解析命令参数
4. App → Domain: 调用领域层
5. Domain → Infrastructure: 通过防腐层执行写操作
6. Infrastructure → 被动驱动器: 调用底层组件
7. 返回结果
```

### 场景二：HTTP 查询请求

```
1. 主动适配器 → Adapter: 发送读请求
2. Adapter → App: 组装 DTO
3. App: CQRS 解析查询参数
4. App → Infrastructure: 直接执行读操作（绕过 Domain）
5. Infrastructure → 被动驱动器: 调用底层组件
6. 返回结果
```

## 设计原则

### 1. 单一职责原则（SRP）

每个类只有一个变化的原因。

### 2. 开闭原则（OCP）

对扩展开放，对修改关闭。通过扩展点机制实现。

### 3. 里氏替换原则（LSP）

子类可以替换父类。

### 4. 接口隔离原则（ISP）

客户端不应依赖它不需要的接口。

### 5. 依赖倒置原则（DIP）

依赖抽象而非具体实现。Gateway 接口定义在 Domain 层，实现在 Infrastructure 层。

## 扩展点机制

COLA 提供扩展点机制，支持业务定制：

```java
// 定义扩展点
@ExtensionPoint
public interface UserExtPt {
    void beforeCreate(User user);
}

// 实现扩展点
@Extension(bizId = "vip")
public class VipUserExtPt implements UserExtPt {
    @Override
    public void beforeCreate(User user) {
        // VIP 用户特殊处理
    }
}
```

## 下一步

- [[DDD 领域驱动设计|DDD-Design]] - 了解 DDD 战术设计
- [[项目结构|Project-Structure]] - 查看代码组织
