# COLA 架构示例项目

> 整洁的、面向对象的、分层的、可扩展的应用架构

本 Wiki 是 eden-demo-cola 项目的**知识库**，聚焦于架构设计、原理解析和最佳实践。

如需了解具体组件的集成配置，请查阅 [docs 目录](https://github.com/shiyindaxiaojie/eden-demo-cola/blob/main/docs/zh-CN/README.md)。

**🌐 语言: [English](Home) | 中文**

---

## 📖 目录

### 架构设计

| 文档 | 说明 |
|------|------|
| [[为什么选择 COLA｜Why-COLA-zh-CN]] | COLA 解决什么问题？与其他架构的对比 |
| [[COLA 架构概述｜COLA-Architecture-zh-CN]] | 整洁架构、六边形架构、分层设计详解 |
| [[设计原则｜Design-Principles-zh-CN]] | SOLID、依赖倒置、关注点分离 |

### DDD 领域驱动

| 文档 | 说明 |
|------|------|
| [[DDD 战术设计｜DDD-Design-zh-CN]] | 聚合根、值对象、领域事件、防腐层 |
| [[限界上下文｜Bounded-Context-zh-CN]] | 如何划分上下文边界 |
| [[领域事件｜Domain-Events-zh-CN]] | 事件驱动与最终一致性 |

### 项目结构

| 文档 | 说明 |
|------|------|
| [[模块划分｜Project-Structure-zh-CN]] | 六层模块职责与依赖关系 |
| [[扩展点机制｜Extension-Points-zh-CN]] | COLA 扩展点实现业务定制 |

### 最佳实践

| 文档 | 说明 |
|------|------|
| [[Git 分支管理｜Git-Workflow-zh-CN]] | 敏捷开发下的分支策略 |
| [[常见问题｜FAQ-zh-CN]] | 开发中的常见问题与解答 |

---

## 🔗 快速链接

| 资源 | 链接 |
|------|------|
| 项目主页 | [GitHub](https://github.com/shiyindaxiaojie/eden-demo-cola) |
| 操作手册 | [docs/zh-CN](https://github.com/shiyindaxiaojie/eden-demo-cola/tree/main/docs/zh-CN) |
| 依赖项目 | [eden-architect](https://github.com/shiyindaxiaojie/eden-architect) |
| 变更日志 | [CHANGELOG](https://github.com/shiyindaxiaojie/eden-demo-cola/blob/main/CHANGELOG.md) |

---

## 📚 文档定位

```mermaid
flowchart LR
    subgraph README["README"]
        R["项目入口<br/>快速了解、快速启动"]
    end
    
    subgraph Wiki["Wiki（本站）"]
        W["知识库<br/>概念、原理、设计思想"]
    end
    
    subgraph Docs["docs/"]
        D["操作手册<br/>怎么配置、怎么集成"]
    end
    
    README --> Wiki
    README --> Docs
    
    style README fill:#87CEEB
    style Wiki fill:#90EE90
    style Docs fill:#FFB6C1
```

| 位置 | 定位 | 内容 |
|------|------|------|
| **Wiki** | 知识库 | 概念、原理、设计思想、为什么这样做 |
| **docs/** | 操作手册 | 怎么配置、怎么集成、怎么部署 |
| **README** | 项目入口 | 快速了解、快速启动 |
