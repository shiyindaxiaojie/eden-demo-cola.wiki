# COLA 架构示例项目 Wiki

欢迎来到 eden-demo-cola 项目 Wiki！本项目是基于阿里巴巴 COLA 架构的最佳实践示例，融合了 DDD、CQRS、SOLID 等设计思想。

## 📚 目录导航

### 快速入门
- [[快速开始|Quick-Start]] - 环境准备、项目构建与启动
- [[项目结构|Project-Structure]] - 模块划分与职责说明

### 架构设计
- [[COLA 架构概述|COLA-Architecture]] - 整洁架构、六边形架构、分层设计
- [[DDD 领域驱动设计|DDD-Design]] - 战略设计、战术设计、代码实现

### 组件集成
- [[组件集成指南|Component-Integration]] - 中间件组件集成文档索引
- [[Nacos 注册配置中心|Nacos]] - 服务注册发现和动态配置
- [[Redis 缓存|Redis]] - 数据缓存和分布式锁
- [[数据源配置|Datasource]] - H2、MySQL、连接池配置
- [[消息队列|Message-Queue]] - RocketMQ、Kafka 集成
- [[分布式追踪|Distributed-Tracing]] - CAT、Jaeger、Zipkin
- [[流量治理|Traffic-Governance]] - Sentinel 限流熔断
- [[任务调度|Task-Scheduling]] - XXL-Job 分布式任务

### 部署运维
- [[部署指南|Deployment]] - FatJar、Docker、Helm 部署方式
- [[持续集成|CI-CD]] - Jenkins、CODING 流水线配置

### 最佳实践
- [[Git 分支管理|Git-Workflow]] - 多人协作分支策略
- [[在线诊断|Online-Diagnostics]] - Arthas 运行时诊断

## 🔗 快速链接

| 资源 | 链接 |
|------|------|
| 项目主页 | [GitHub](https://github.com/shiyindaxiaojie/eden-demo-cola) |
| 中文文档 | [docs/zh-CN](https://github.com/shiyindaxiaojie/eden-demo-cola/tree/main/docs/zh-CN) |
| English Docs | [docs/en](https://github.com/shiyindaxiaojie/eden-demo-cola/tree/main/docs/en) |
| 依赖项目 | [eden-architect](https://github.com/shiyindaxiaojie/eden-architect) |
| 变更日志 | [CHANGELOG](https://github.com/shiyindaxiaojie/eden-demo-cola/blob/main/CHANGELOG.md) |

## 🏗️ 技术栈

- **基础框架**: Spring Boot 2.4.x / 2.7.x / 3.0.x
- **应用架构**: COLA 4.x
- **注册配置**: Nacos
- **数据访问**: MyBatis-Plus、Liquibase
- **缓存**: Redis
- **消息队列**: RocketMQ、Kafka
- **RPC 框架**: Dubbo
- **流量治理**: Sentinel
- **分布式追踪**: CAT、Jaeger、Zipkin
- **任务调度**: XXL-Job
- **容器化**: Docker、Kubernetes、Helm

## 📖 版本说明

| 分支 | Spring Boot | JDK 要求 |
|------|-------------|----------|
| 2.4.x | 2.4.x | JDK 1.8+ |
| 2.7.x | 2.7.x | JDK 11+ |
| 3.0.x | 3.0.x | JDK 17+ |
