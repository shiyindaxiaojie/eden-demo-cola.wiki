# 项目结构

**🌐 Language: [English](Project-Structure) | 中文**

## 模块概览

```
eden-demo-cola/
├── eden-demo-cola-adapter        # 适配层（入站适配器）
├── eden-demo-cola-app            # 应用层（CQRS 命令/查询处理）
├── eden-demo-cola-client         # API 层（对外接口定义）
├── eden-demo-cola-domain         # 领域层（核心业务逻辑）
├── eden-demo-cola-infrastructure # 基础设施层（出站适配器）
├── eden-demo-cola-start          # 启动模块（配置与引导）
├── docker/                       # Docker 配置
├── helm/                         # Kubernetes Helm Charts
└── docs/                         # 文档
    ├── zh-CN/                    # 中文文档
    └── en/                       # 英文文档
```

## 模块职责

### eden-demo-cola-adapter（适配层）

六边形架构中的**入站适配器**，负责接收外部请求并转换为内部调用。

```
adapter/
├── web/              # REST API 控制器
├── rpc/              # RPC 服务提供者（Dubbo）
├── job/              # 定时任务处理器
└── mq/               # 消息队列消费者
```

**职责**：
- 接收 HTTP/RPC 请求
- 参数校验和转换
- 调用应用层服务
- 响应结果封装

### eden-demo-cola-app（应用层）

负责**用例编排**，实现 CQRS 模式的命令和查询分离。

```
app/
├── command/          # 命令处理（增删改）
│   ├── cmd/          # 命令对象
│   └── executor/     # 命令执行器
├── query/            # 查询处理
│   ├── qry/          # 查询对象
│   └── executor/     # 查询执行器
├── service/          # 应用服务
└── assembler/        # DTO 装配器
```

**职责**：
- 用例流程编排
- 事务边界管理
- DTO 与领域对象转换
- 调用领域服务或基础设施层

### eden-demo-cola-client（API 层）

对外提供的**接口定义**，以 JAR 包形式供消费方引用。

```
client/
├── api/              # 服务接口定义
├── dto/              # 数据传输对象
│   ├── command/      # 命令 DTO
│   └── query/        # 查询 DTO
└── constant/         # 常量定义
```

**职责**：
- 定义服务接口契约
- 定义 DTO 数据结构
- 供 RPC 消费方引用

### eden-demo-cola-domain（领域层）

**核心业务逻辑**实现，采用 DDD 战术设计模式。

```
domain/
├── user/             # 用户限界上下文
│   ├── entity/       # 聚合根/实体
│   ├── valueobject/  # 值对象
│   ├── event/        # 领域事件
│   ├── domainservice/# 领域服务
│   ├── gateway/      # 防腐层接口
│   ├── ability/      # 领域能力
│   └── statemachine/ # 状态机
├── role/             # 角色限界上下文
├── permission/       # 权限限界上下文
├── menu/             # 菜单限界上下文
└── rbac/             # RBAC 协调上下文
```

**职责**：
- 封装核心业务规则
- 定义聚合根和实体
- 发布领域事件
- 定义防腐层接口（不依赖基础设施）

### eden-demo-cola-infrastructure（基础设施层）

六边形架构中的**出站适配器**，实现技术细节。

```
infrastructure/
├── database/         # 数据库访问
│   ├── dataobject/   # 数据对象（DO）
│   ├── mapper/       # MyBatis Mapper
│   └── gateway/      # Gateway 实现
├── cache/            # 缓存实现
├── mq/               # 消息队列生产者
├── rpc/              # RPC 客户端
└── config/           # 配置类
```

**职责**：
- 实现领域层定义的 Gateway 接口
- 数据持久化
- 外部服务调用
- 缓存、消息队列等技术实现

### eden-demo-cola-start（启动模块）

应用**启动入口**，统一管理配置。

```
start/
├── src/main/java/
│   └── ColaApplication.java  # 启动类
└── src/main/resources/
    └── config/
        ├── application.yml       # 主配置
        ├── application-dev.yml   # 开发环境
        ├── application-test.yml  # 测试环境
        └── application-prod.yml  # 生产环境
```

## 依赖关系

```mermaid
flowchart TB
    START["eden-demo-cola-start<br/>(启动入口)"]
    ADAPTER["eden-demo-cola-adapter<br/>(适配层/入站)"]
    APP["eden-demo-cola-app<br/>(应用层/CQRS)"]
    DOMAIN["eden-demo-cola-domain<br/>(领域层)"]
    INFRA["eden-demo-cola-infrastructure<br/>(基础设施层/出站)"]
    CLIENT["eden-demo-cola-client<br/>(API 层)"]

    START --> ADAPTER
    ADAPTER --> APP
    APP --> DOMAIN
    APP --> INFRA
    INFRA -.->|依赖倒置| DOMAIN
    DOMAIN --> CLIENT
    INFRA --> CLIENT

    style START fill:#87CEEB
    style ADAPTER fill:#90EE90
    style APP fill:#90EE90
    style DOMAIN fill:#90EE90
    style INFRA fill:#90EE90
    style CLIENT fill:#F0E68C
```

**关键依赖原则**：
- 基础设施层依赖领域层（依赖倒置）
- 领域层不依赖基础设施层
- 应用层协调领域层和基础设施层

## 下一步

- [[COLA 架构概述|COLA-Architecture-zh-CN]] - 深入理解架构设计
- [[DDD 战术设计|DDD-Design-zh-CN]] - 了解 DDD 实现细节

