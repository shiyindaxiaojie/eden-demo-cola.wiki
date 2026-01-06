# COLA Architecture Demo

> Clean, Object-oriented, Layered, and Extensible Application Architecture

This Wiki is the **knowledge base** for the eden-demo-cola project, focusing on architecture design, principles, and best practices.

For component integration guides, please refer to the [docs directory](https://github.com/shiyindaxiaojie/eden-demo-cola/blob/main/docs/en/README.mds).

**🌐 Language: English | [中文](Home-zh-CN)**

---

## 📖 Table of Contents

### Architecture Design

| Document | Description |
|----------|-------------|
| [[Why COLA｜Why-COLA]] | What problems does COLA solve? Comparison with other architectures |
| [[COLA Architecture Overview｜COLA-Architecture]] | Clean architecture, hexagonal architecture, layered design |
| [[Design Principles｜Design-Principles]] | SOLID, dependency inversion, separation of concerns |

### DDD (Domain-Driven Design)

| Document | Description |
|----------|-------------|
| [[DDD Tactical Design｜DDD-Design]] | Aggregate root, value objects, domain events, anti-corruption layer |
| [[Bounded Context｜Bounded-Context]] | How to define context boundaries |
| [[Domain Events｜Domain-Events]] | Event-driven and eventual consistency |

### Project Structure

| Document | Description |
|----------|-------------|
| [[Module Structure｜Project-Structure]] | Six-layer module responsibilities and dependencies |
| [[Extension Points｜Extension-Points]] | COLA extension mechanism for business customization |

### Best Practices

| Document | Description |
|----------|-------------|
| [[Git Workflow｜Git-Workflow]] | Branch strategy for agile development |
| [[FAQ｜FAQ]] | Frequently asked questions |

---

## 🔗 Quick Links

| Resource | Link |
|----------|------|
| Project Home | [GitHub](https://github.com/shiyindaxiaojie/eden-demo-cola) |
| User Guide | [docs/en](https://github.com/shiyindaxiaojie/eden-demo-cola/tree/main/docs/en) |
| Dependencies | [eden-architect](https://github.com/shiyindaxiaojie/eden-architect) |
| Changelog | [CHANGELOG](https://github.com/shiyindaxiaojie/eden-demo-cola/blob/main/CHANGELOG.md) |

---

## 📚 Documentation Structure

```mermaid
flowchart LR
    subgraph README["README"]
        R["Project Entry<br/>Quick overview & start"]
    end
    
    subgraph Wiki["Wiki (here)"]
        W["Knowledge Base<br/>Concepts, principles, design"]
    end
    
    subgraph Docs["docs/"]
        D["User Guide<br/>Configuration, integration"]
    end
    
    README --> Wiki
    README --> Docs
    
    style README fill:#87CEEB
    style Wiki fill:#90EE90
    style Docs fill:#FFB6C1
```

| Location | Purpose | Content |
|----------|---------|---------|
| **Wiki** | Knowledge Base | Concepts, principles, design philosophy |
| **docs/** | User Guide | Configuration, integration, deployment |
| **README** | Entry Point | Quick overview, quick start |
