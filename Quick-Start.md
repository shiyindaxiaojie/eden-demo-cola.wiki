# 快速开始

## 环境要求

| 依赖 | 版本要求 |
|------|----------|
| JDK | 1.8+ (2.4.x) / 11+ (2.7.x) / 17+ (3.0.x) |
| Maven | 3.6+ |
| Git | 2.x+ |

## 克隆项目

```bash
git clone https://github.com/shiyindaxiaojie/eden-demo-cola.git
cd eden-demo-cola
```

## 构建项目

### 1. 安装依赖项目

本项目依赖 [eden-architect](https://github.com/shiyindaxiaojie/eden-architect)，需要先安装：

```bash
git clone https://github.com/shiyindaxiaojie/eden-architect.git
cd eden-architect && mvn install -T 4C -DskipTests
```

### 2. 构建本项目

```bash
cd eden-demo-cola && mvn install -T 4C -DskipTests
```

## 启动应用

### 方式一：Maven 启动

```bash
cd eden-demo-cola-start
mvn spring-boot:run
```

### 方式二：IDE 启动

直接运行 `eden-demo-cola-start` 模块中的 `ColaApplication.java` 启动类。

## 验证启动

访问以下地址验证服务是否正常：

- API 接口：http://localhost:8081/api/users/1
- H2 控制台：http://localhost:8081/h2-console（开发环境）

## 默认配置说明

项目默认使用 `dev` 环境配置：

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| 端口 | 8081 | 服务端口 |
| 数据库 | H2 内存数据库 | 无需额外安装 |
| 注册中心 | 关闭 | 按需开启 Nacos |
| 配置中心 | 关闭 | 按需开启 Nacos |

## 常见问题

### 1. 依赖找不到

确保已正确安装 `eden-architect` 项目。

### 2. 端口冲突

修改 `application-dev.yml` 中的 `server.port` 配置。

### 3. JDK 版本不匹配

根据分支选择对应的 JDK 版本：
- 2.4.x 分支 → JDK 1.8
- 2.7.x 分支 → JDK 11
- 3.0.x 分支 → JDK 17

## 下一步

- [[项目结构|Project-Structure]] - 了解模块划分
- [[COLA 架构概述|COLA-Architecture]] - 理解架构设计
- [[组件集成指南|Component-Integration]] - 集成中间件组件
