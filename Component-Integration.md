# 组件集成指南

本项目集成了企业级开发常用的中间件组件，所有组件默认关闭，可按需开启。

## 组件索引

### 注册配置中心

| 组件 | 说明 | 文档 |
|------|------|------|
| Nacos | 服务注册发现和动态配置管理 | [中文](https://github.com/shiyindaxiaojie/eden-demo-cola/blob/main/docs/zh-CN/nacos.md) / [English](https://github.com/shiyindaxiaojie/eden-demo-cola/blob/main/docs/en/nacos.md) |

### 缓存组件

| 组件 | 说明 | 文档 |
|------|------|------|
| Redis | 数据缓存和分布式锁 | [中文](https://github.com/shiyindaxiaojie/eden-demo-cola/blob/main/docs/zh-CN/redis.md) / [English](https://github.com/shiyindaxiaojie/eden-demo-cola/blob/main/docs/en/redis.md) |

### 数据源组件

| 组件 | 说明 | 文档 |
|------|------|------|
| Datasource | H2、MySQL 数据源和连接池配置 | [中文](https://github.com/shiyindaxiaojie/eden-demo-cola/blob/main/docs/zh-CN/datasource.md) / [English](https://github.com/shiyindaxiaojie/eden-demo-cola/blob/main/docs/en/datasource.md) |
| Liquibase | 数据库变更管理和迁移脚本 | [中文](https://github.com/shiyindaxiaojie/eden-demo-cola/blob/main/docs/zh-CN/liquibase.md) / [English](https://github.com/shiyindaxiaojie/eden-demo-cola/blob/main/docs/en/liquibase.md) |
| ShardingSphere | 读写分离和分库分表 | [中文](https://github.com/shiyindaxiaojie/eden-demo-cola/blob/main/docs/zh-CN/sharding-sphere.md) / [English](https://github.com/shiyindaxiaojie/eden-demo-cola/blob/main/docs/en/sharding-sphere.md) |
| Dynamic-Datasource | 多数据源切换和管理 | [中文](https://github.com/shiyindaxiaojie/eden-demo-cola/blob/main/docs/zh-CN/dynamic-datasource.md) / [English](https://github.com/shiyindaxiaojie/eden-demo-cola/blob/main/docs/en/dynamic-datasource.md) |

### 消息队列组件

| 组件 | 说明 | 文档 |
|------|------|------|
| RocketMQ | 阿里巴巴开源消息中间件 | [中文](https://github.com/shiyindaxiaojie/eden-demo-cola/blob/main/docs/zh-CN/rocketmq.md) / [English](https://github.com/shiyindaxiaojie/eden-demo-cola/blob/main/docs/en/rocketmq.md) |
| Kafka | 高吞吐量分布式消息系统 | [中文](https://github.com/shiyindaxiaojie/eden-demo-cola/blob/main/docs/zh-CN/kafka.md) / [English](https://github.com/shiyindaxiaojie/eden-demo-cola/blob/main/docs/en/kafka.md) |
| Dynamic-MQ | 多消息队列动态切换 | [中文](https://github.com/shiyindaxiaojie/eden-demo-cola/blob/main/docs/zh-CN/dynamic-mq.md) / [English](https://github.com/shiyindaxiaojie/eden-demo-cola/blob/main/docs/en/dynamic-mq.md) |

### 监控观测组件

| 组件 | 说明 | 文档 |
|------|------|------|
| CAT | 大众点评开源的实时应用监控 | [中文](https://github.com/shiyindaxiaojie/eden-demo-cola/blob/main/docs/zh-CN/cat.md) / [English](https://github.com/shiyindaxiaojie/eden-demo-cola/blob/main/docs/en/cat.md) |
| Jaeger | CNCF 开源的分布式追踪系统 | [中文](https://github.com/shiyindaxiaojie/eden-demo-cola/blob/main/docs/zh-CN/jaeger.md) / [English](https://github.com/shiyindaxiaojie/eden-demo-cola/blob/main/docs/en/jaeger.md) |
| Zipkin | Twitter 开源的分布式追踪系统 | [中文](https://github.com/shiyindaxiaojie/eden-demo-cola/blob/main/docs/zh-CN/zipkin.md) / [English](https://github.com/shiyindaxiaojie/eden-demo-cola/blob/main/docs/en/zipkin.md) |
| Sentinel | 阿里巴巴开源的流量控制组件 | [中文](https://github.com/shiyindaxiaojie/eden-demo-cola/blob/main/docs/zh-CN/sentinel.md) / [English](https://github.com/shiyindaxiaojie/eden-demo-cola/blob/main/docs/en/sentinel.md) |
| Arthas | 阿里巴巴开源的 Java 诊断工具 | [中文](https://github.com/shiyindaxiaojie/eden-demo-cola/blob/main/docs/zh-CN/arthas.md) / [English](https://github.com/shiyindaxiaojie/eden-demo-cola/blob/main/docs/en/arthas.md) |

### RPC 组件

| 组件 | 说明 | 文档 |
|------|------|------|
| Dubbo | 阿里巴巴开源的高性能 RPC 框架 | [中文](https://github.com/shiyindaxiaojie/eden-demo-cola/blob/main/docs/zh-CN/dubbo.md) / [English](https://github.com/shiyindaxiaojie/eden-demo-cola/blob/main/docs/en/dubbo.md) |
| Dynamic-TP | 动态线程池监控和调参 | [中文](https://github.com/shiyindaxiaojie/eden-demo-cola/blob/main/docs/zh-CN/dynamic-tp.md) / [English](https://github.com/shiyindaxiaojie/eden-demo-cola/blob/main/docs/en/dynamic-tp.md) |

### 任务调度组件

| 组件 | 说明 | 文档 |
|------|------|------|
| XXL-Job | 分布式任务调度平台 | [中文](https://github.com/shiyindaxiaojie/eden-demo-cola/blob/main/docs/zh-CN/xxl-job.md) / [English](https://github.com/shiyindaxiaojie/eden-demo-cola/blob/main/docs/en/xxl-job.md) |

## 组件架构图

```mermaid
flowchart TB
    subgraph App["应用服务"]
        COLA["eden-demo-cola"]
    end

    subgraph Registry["注册配置中心"]
        NACOS["Nacos"]
    end

    subgraph Cache["缓存"]
        REDIS["Redis"]
    end

    subgraph Database["数据库"]
        MYSQL["MySQL"]
        SHARDING["ShardingSphere"]
    end

    subgraph MQ["消息队列"]
        ROCKETMQ["RocketMQ"]
        KAFKA["Kafka"]
    end

    subgraph Tracing["分布式追踪"]
        CAT["CAT"]
        JAEGER["Jaeger"]
        ZIPKIN["Zipkin"]
    end

    subgraph Governance["流量治理"]
        SENTINEL["Sentinel"]
    end

    subgraph RPC["RPC 框架"]
        DUBBO["Dubbo"]
    end

    subgraph Scheduler["任务调度"]
        XXL["XXL-Job"]
    end

    COLA --> NACOS
    COLA --> REDIS
    COLA --> Database
    COLA --> MQ
    COLA --> Tracing
    COLA --> SENTINEL
    COLA --> DUBBO
    COLA --> XXL

    style App fill:#90EE90
    style Registry fill:#87CEEB
    style Cache fill:#FFB6C1
    style Database fill:#F0E68C
    style MQ fill:#DDA0DD
    style Tracing fill:#98FB98
    style Governance fill:#FFA07A
    style RPC fill:#87CEFA
    style Scheduler fill:#F5DEB3
```

## 配置开关

所有组件通过 `xxx.enabled` 配置项控制开关：

```yaml
# application-dev.yml
spring:
  cloud:
    nacos:
      discovery:
        enabled: false  # 服务注册
      config:
        enabled: false  # 配置中心
  redis:
    enabled: false      # Redis 缓存

dubbo:
  enabled: false        # Dubbo RPC

sentinel:
  enabled: false        # Sentinel 流量治理

xxl:
  job:
    enable: false       # XXL-Job 任务调度
```

## 下一步

选择需要集成的组件，查看对应文档了解详细配置。
