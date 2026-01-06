# COLA 架构演示

> 整洁、面向对象、分层、可扩展的应用架构

本 Wiki 是 eden-demo-cola 项目的**知识库**，专注于架构设计、原则和最佳实践。

组件集成指南请参考 [docs 目录](https://github.com/shiyindaxiaojie/eden-demo-cola/tree/main/docs)。

**🌐 Language: [English](Home) | 中文**

---

## 📖 目录

### 架构设计

| 文档 | 说明 |
|------|------|
| [为什么选择 COLA](Why-COLA-zh-CN) | COLA 解决什么问题？与其他架构的对比 |
| [COLA 架构概述](COLA-Architecture-zh-CN) | 整洁架构、六边形架构、分层设计 |
| [设计原则](Design-Principles-zh-CN) | SOLID、依赖倒置、关注点分离 |

### DDD（领域驱动设计）

| 文档 | 说明 |
|------|------|
| [DDD 战术设计](DDD-Design-zh-CN) | 聚合根、值对象、领域事件、防腐层 |
| [限界上下文](Bounded-Context-zh-CN) | 如何划分上下文边界 |
| [领域事件](Domain-Events-zh-CN) | 事件驱动与最终一致性 |

### 项目结构

| 文档 | 说明 |
|------|------|
| [模块结构](Project-Structure-zh-CN) | 六层模块职责与依赖关系 |
| [扩展点机制](Extension-Points-zh-CN) | COLA 扩展机制实现业务定制 |

### 最佳实践

| 文档 | 说明 |
|------|------|
| [Git 工作流](Git-Workflow-zh-CN) | 敏捷开发的分支策略 |
| [常见问题](FAQ-zh-CN) | 常见问题解答 |

---

## 🔗 快速链接

| 资源 | 链接 |
|------|------|
| 项目主页 | [GitHub](https://github.com/shiyindaxiaojie/eden-demo-cola) |
| 使用指南 | [docs/zh-CN](https://github.com/shiyindaxiaojie/eden-demo-cola/tree/main/docs/zh-CN) |
| 依赖项目 | [eden-architect](https://github.com/shiyindaxiaojie/eden-architect) |
| 更新日志 | [CHANGELOG](https://github.com/shiyindaxiaojie/eden-demo-cola/blob/main/CHANGELOG.md) |

---

## 📚 文档结构

```mermaid
flowchart LR
    subgraph README["README"]
        R["项目入口<br/>快速概览与启动"]
    end
    
    subgraph Wiki["Wiki（当前位置）"]
        W["知识库<br/>概念、原则、设计"]
    end
    
    subgraph Docs["docs/"]
        D["使用指南<br/>配置、集成"]
    end
    
    README --> Wiki
    README --> Docs
    
    style README fill:#87CEEB
    style Wiki fill:#90EE90
    style Docs fill:#FFB6C1
```

| 位置 | 用途 | 内容 |
|------|------|------|
| **Wiki** | 知识库 | 概念、原则、设计理念 |
| **docs/** | 使用指南 | 配置、集成、部署 |
| **README** | 入口 | 快速概览、快速启动 |
