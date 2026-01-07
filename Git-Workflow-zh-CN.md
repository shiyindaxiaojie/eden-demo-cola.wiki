# Git 分支管理

**🌐 语言: [English](Git-Workflow) | 中文**

在敏捷开发场景下，传统 GitFlow 显得过于复杂。本项目采用简化的分支策略，适合快速迭代。

## 敏捷迭代周期

本项目采用 **两周一迭代** 的敏捷开发模式，发版日固定为周二。

```
┌─────────┬─────────┬─────────┬─────────────────────┐
│  编码   │  一测   │  二测   │       试运行        │
├─────────┼─────────┼─────────┼─────────────────────┤
│ 第1周   │ 周一    │ 周二    │ 周三 ~ 下周二       │
│         │ 预发布  │ 线上灰度│ 全量上线            │
└─────────┴─────────┴─────────┴─────────────────────┘
```

| 阶段 | 时间节点 | 主要活动 |
|------|----------|----------|
| 编码 | 第1周 | 功能开发、代码审查、单元测试 |
| 一测 | 周一 | 预发布环境部署、集成测试 |
| 二测 | 周二 | 线上灰度发布、回归测试 |
| 试运行 | 周三起 | 全量上线、监控观察 |

## 分支与环境对应

```mermaid
flowchart TB
    subgraph 分支
        A[feature/JIRA-xxx] --> B[develop]
        B --> C[master]
        C --> D[tag vx.x.x]
        E[hotfix/xxx] --> C
        E --> B
    end
    
    subgraph 环境
        B -.-> F[一测环境]
        C -.-> G[二测环境]
        D -.-> H[生产环境]
    end
```

| 分支 | 环境 | 版本格式 | 说明 |
|------|------|----------|------|
| feature/* | 本地/开发 | x.x.x-SNAPSHOT | 功能开发分支 |
| develop | 一测 | x.x.x-SNAPSHOT | 集成测试环境 |
| master | 二测 | x.x.x-RC | 预发布环境 |
| tag | 生产 | x.x.x | 正式发布版本 |

## 分支模型

```mermaid
gitGraph
    commit id: "init" tag: "v1.0.0"
    branch develop
    checkout develop
    commit id: "dev-1"
    branch feature/JIRA-1
    checkout feature/JIRA-1
    commit id: "JIRA-1-1"
    checkout develop
    branch feature/JIRA-2
    checkout feature/JIRA-2
    commit id: "JIRA-2-1"
    checkout feature/JIRA-1
    commit id: "JIRA-1-2"
    checkout develop
    merge feature/JIRA-1 id: "merge-JIRA-1"
    checkout feature/JIRA-2
    commit id: "JIRA-2-2"
    checkout develop
    merge feature/JIRA-2 id: "merge-JIRA-2"
    checkout main
    merge develop id: "release" tag: "v1.1.0"
    checkout develop
    branch feature/JIRA-3
    commit id: "JIRA-3-urgent"
    checkout main
    merge feature/JIRA-3 tag: "v1.2.0"
    checkout develop
    merge feature/JIRA-3
    checkout main
    branch hotfix/1.1.0
    commit id: "hotfix-1"
    checkout main
    merge hotfix/1.1.0 tag: "v1.1.1"
    checkout develop
    merge hotfix/1.1.0
```

## 分支类型

| 分支类型 | 命名规范 | 生命周期 | 说明 |
|----------|----------|----------|------|
| main/master | main | 永久 | 生产代码，始终可部署 |
| develop | develop | 永久 | 开发主线，集成功能 |
| feature | feature/JIRA-xxx | 临时 | 新功能开发，关联 JIRA 任务 |
| hotfix | hotfix/x.x.x | 临时 | 生产紧急修复 |
| release | release/x.x.x | 临时 | 版本发布准备（可选） |

## Maven 版本管理

### 版本号规范

采用语义化版本 `MAJOR.MINOR.PATCH[-QUALIFIER]`：

| 版本格式 | 说明 | 示例 |
|----------|------|------|
| x.x.x-SNAPSHOT | 开发快照版本 | 1.1.0-SNAPSHOT |
| x.x.x-RC | 候选发布版本 | 1.1.0-RC |
| x.x.x | 正式发布版本 | 1.1.0 |

### 版本更新命令

```bash
# 查看当前版本
mvn help:evaluate -Dexpression=project.version -q -DforceStdout

# 更新为快照版本（开发阶段）
mvn versions:set -DnewVersion=1.1.0-SNAPSHOT
mvn versions:commit

# 更新为候选版本（二测阶段）
mvn versions:set -DnewVersion=1.1.0-RC
mvn versions:commit

# 更新为正式版本（发布阶段）
mvn versions:set -DnewVersion=1.1.0
mvn versions:commit

# 批量更新子模块版本
mvn versions:set -DnewVersion=1.1.0 -DprocessAllModules=true
mvn versions:commit
```

### 版本与分支对应

```bash
# develop 分支 - 使用 SNAPSHOT 版本
git checkout develop
mvn versions:set -DnewVersion=1.2.0-SNAPSHOT
mvn versions:commit
git add pom.xml */pom.xml
git commit -m "chore: bump version to 1.2.0-SNAPSHOT"

# master 分支 - 使用 RC 版本
git checkout master
mvn versions:set -DnewVersion=1.1.0-RC
mvn versions:commit
git add pom.xml */pom.xml
git commit -m "chore: prepare release candidate 1.1.0-RC"

# 发布 Tag - 使用正式版本
mvn versions:set -DnewVersion=1.1.0
mvn versions:commit
git add pom.xml */pom.xml
git commit -m "chore: release version 1.1.0"
git tag -a v1.1.0 -m "Release v1.1.0"
```


## 工作流程

### 1. 功能开发（常规需求）

```bash
# 从 develop 创建功能分支（以 JIRA 任务号命名）
git checkout develop
git pull origin develop
git checkout -b feature/JIRA-123

# 开发完成后提交
git add .
git commit -m "feat(user): implement user login [JIRA-123]"

# 推送并创建 PR
git push origin feature/JIRA-123
# 在 GitHub/GitLab 创建 Pull Request 到 develop
```

### 2. 代码审查

```mermaid
flowchart LR
    A["创建 PR"] --> B["代码审查"]
    B --> C{"审查通过?"}
    C -->|是| D["合并到 develop"]
    C -->|否| E["修改代码"]
    E --> B
    D --> F["删除功能分支"]
    D --> G["一测环境自动部署"]
```

### 3. 测试通过合并

```bash
# 一测通过后，从 develop 合并到 master
git checkout master
git pull origin master
git merge develop
git push origin master

# 二测环境自动部署
# CI/CD 流水线自动触发
```

### 4. 版本发布

```bash
# 二测通过后，更新版本号并打 Tag
git checkout master
mvn versions:set -DnewVersion=1.1.0
mvn versions:commit
git add pom.xml */pom.xml
git commit -m "chore: release version 1.1.0"

# 创建发布 Tag
git tag -a v1.1.0 -m "Release v1.1.0"
git push origin master --tags

# 合并回 develop 并更新版本号
git checkout develop
git merge master
mvn versions:set -DnewVersion=1.2.0-SNAPSHOT
mvn versions:commit
git add pom.xml */pom.xml
git commit -m "chore: bump version to 1.2.0-SNAPSHOT"
git push origin develop
```

### 5. 紧急需求处理

当迭代中途有紧急需求需要快速上线时：

```bash
# 从最新快照（Tag）拉取分支
git checkout v1.1.0
git checkout -b feature/JIRA-456

# 紧急开发
git add .
git commit -m "feat: urgent feature [JIRA-456]"

# 测试通过后直接合并到 master
git checkout master
git pull origin master
git merge feature/JIRA-456
# 可能需要解决冲突

# 创建紧急发布 Tag
mvn versions:set -DnewVersion=1.2.0
mvn versions:commit
git add pom.xml */pom.xml
git commit -m "chore: urgent release version 1.2.0"
git tag -a v1.2.0 -m "Urgent Release v1.2.0"
git push origin master --tags

# 同步到 develop
git checkout develop
git merge master
git push origin develop
```

### 6. 热修复（Hotfix）

生产环境发现严重 Bug 需要紧急修复：

```bash
# 从生产 Tag 创建热修复分支
git checkout v1.1.0
git checkout -b hotfix/1.1.0

# 修复问题
git add .
git commit -m "fix: critical security issue"

# 合并到 master
git checkout master
git merge hotfix/1.1.0

# 创建修复版本 Tag
mvn versions:set -DnewVersion=1.1.1
mvn versions:commit
git add pom.xml */pom.xml
git commit -m "chore: hotfix release version 1.1.1"
git tag -a v1.1.1 -m "Hotfix v1.1.1"
git push origin master --tags

# 同步到 develop（确保一测分支最新）
git checkout develop
git merge hotfix/1.1.0
git push origin develop

# 删除热修复分支
git branch -d hotfix/1.1.0
```

## 提交规范

### Commit Message 格式

```
<type>(<scope>): <subject> [JIRA-xxx]

<body>

<footer>
```

### Type 类型

| 类型 | 说明 |
|------|------|
| feat | 新功能 |
| fix | Bug 修复 |
| docs | 文档更新 |
| style | 代码格式（不影响功能） |
| refactor | 重构（不是新功能或修复） |
| perf | 性能优化 |
| test | 测试相关 |
| chore | 构建/工具变动 |

### 示例

```bash
# 新功能（关联 JIRA）
git commit -m "feat(user): add user registration [JIRA-123]"

# Bug 修复
git commit -m "fix(auth): fix token expiration issue [JIRA-456]"

# 文档更新
git commit -m "docs: update README"

# 重构
git commit -m "refactor(order): simplify order processing logic"
```

## 保护规则

### master 分支

- ✅ 禁止直接推送
- ✅ 需要 Pull Request
- ✅ 需要代码审查（至少 1 人）
- ✅ 需要 CI 通过
- ✅ 禁止强制推送

### develop 分支

- ✅ 需要 Pull Request
- ✅ 需要代码审查
- ✅ 需要 CI 通过

## 冲突解决

```bash
# 更新本地 develop
git checkout develop
git pull origin develop

# 切换到功能分支并 rebase
git checkout feature/JIRA-xxx
git rebase develop

# 解决冲突后继续
git add .
git rebase --continue

# 强制推送（仅限个人分支）
git push origin feature/JIRA-xxx --force-with-lease
```

## 版本发布检查清单

发布前请确认以下事项：

- [ ] 所有功能分支已合并到 develop
- [ ] 一测环境测试通过
- [ ] develop 已合并到 master
- [ ] 二测环境测试通过
- [ ] 版本号已更新（移除 SNAPSHOT/RC）
- [ ] CHANGELOG.md 已更新
- [ ] Tag 已创建并推送
- [ ] develop 版本号已更新为下一个 SNAPSHOT
- [ ] 相关 JIRA 任务状态已更新

## 最佳实践

1. **小步提交**：每个提交只做一件事
2. **频繁同步**：经常从 develop 拉取更新
3. **及时清理**：合并后删除功能分支
4. **有意义的提交信息**：清晰描述变更内容，关联 JIRA 任务号
5. **代码审查**：所有代码必须经过审查
6. **版本一致**：确保 Maven 版本与 Git 分支/Tag 对应
7. **快照管理**：开发阶段使用 SNAPSHOT，发布时移除

## 常见问题

### Q: 如何处理多个功能分支的冲突？

优先合并基础功能，后续功能分支 rebase 到最新 develop 后再合并。

### Q: 紧急需求和正常迭代冲突怎么办？

紧急需求从最新 Tag 拉取，独立测试后直接合并 master，再同步到 develop。

### Q: 版本号什么时候更新？

- 创建功能分支时：不更新
- 合并到 develop 时：保持 SNAPSHOT
- 合并到 master 时：更新为 RC（可选）
- 创建 Tag 时：更新为正式版本
- Tag 后回到 develop：更新为下一个 SNAPSHOT

## 下一步

- [[持续集成|CI-CD]] - 配置自动化流水线
- [[快速开始|Quick-Start]] - 开始开发
