# Git Workflow

**🌐 Language: English | [中文](Git-Workflow-zh-CN)**

In agile development scenarios, traditional GitFlow can be overly complex. This project uses a simplified branch strategy suitable for rapid iteration.

## Agile Iteration Cycle

This project adopts a **bi-weekly iteration** agile development model, with releases fixed on Tuesdays.

```
┌─────────┬─────────┬─────────┬─────────────────────┐
│ Coding  │  QA1    │  QA2    │     Trial Run       │
├─────────┼─────────┼─────────┼─────────────────────┤
│ Week 1  │ Monday  │ Tuesday │ Wed ~ Next Tuesday  │
│         │ Staging │ Canary  │ Full Release        │
└─────────┴─────────┴─────────┴─────────────────────┘
```

| Phase | Timeline | Main Activities |
|-------|----------|-----------------|
| Coding | Week 1 | Feature development, code review, unit testing |
| QA1 | Monday | Staging deployment, integration testing |
| QA2 | Tuesday | Canary release, regression testing |
| Trial Run | From Wednesday | Full release, monitoring |

## Branch and Environment Mapping

```mermaid
flowchart TB
    subgraph Branches
        A[feature/JIRA-xxx] --> B[develop]
        B --> C[master]
        C --> D[tag vx.x.x]
        E[hotfix/xxx] --> C
        E --> B
    end
    
    subgraph Environments
        B -.-> F[QA1 Environment]
        C -.-> G[QA2 Environment]
        D -.-> H[Production]
    end
```

| Branch | Environment | Version Format | Description |
|--------|-------------|----------------|-------------|
| feature/* | Local/Dev | x.x.x-SNAPSHOT | Feature development branch |
| develop | QA1 | x.x.x-SNAPSHOT | Integration testing environment |
| master | QA2 | x.x.x-RC | Pre-production environment |
| tag | Production | x.x.x | Official release version |

## Branch Model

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

## Branch Types

| Branch Type | Naming Convention | Lifecycle | Description |
|-------------|-------------------|-----------|-------------|
| main/master | main | Permanent | Production code, always deployable |
| develop | develop | Permanent | Development mainline, feature integration |
| feature | feature/JIRA-xxx | Temporary | New feature development, linked to JIRA |
| hotfix | hotfix/x.x.x | Temporary | Production emergency fixes |
| release | release/x.x.x | Temporary | Release preparation (optional) |

## Maven Version Management

### Version Number Convention

Using semantic versioning `MAJOR.MINOR.PATCH[-QUALIFIER]`:

| Version Format | Description | Example |
|----------------|-------------|---------|
| x.x.x-SNAPSHOT | Development snapshot | 1.1.0-SNAPSHOT |
| x.x.x-RC | Release candidate | 1.1.0-RC |
| x.x.x | Official release | 1.1.0 |

### Version Update Commands

```bash
# Check current version
mvn help:evaluate -Dexpression=project.version -q -DforceStdout

# Update to snapshot version (development phase)
mvn versions:set -DnewVersion=1.1.0-SNAPSHOT
mvn versions:commit

# Update to release candidate (QA2 phase)
mvn versions:set -DnewVersion=1.1.0-RC
mvn versions:commit

# Update to official version (release phase)
mvn versions:set -DnewVersion=1.1.0
mvn versions:commit

# Batch update submodule versions
mvn versions:set -DnewVersion=1.1.0 -DprocessAllModules=true
mvn versions:commit
```

### Version and Branch Mapping

```bash
# develop branch - use SNAPSHOT version
git checkout develop
mvn versions:set -DnewVersion=1.2.0-SNAPSHOT
mvn versions:commit
git add pom.xml */pom.xml
git commit -m "chore: bump version to 1.2.0-SNAPSHOT"

# master branch - use RC version
git checkout master
mvn versions:set -DnewVersion=1.1.0-RC
mvn versions:commit
git add pom.xml */pom.xml
git commit -m "chore: prepare release candidate 1.1.0-RC"

# Release Tag - use official version
mvn versions:set -DnewVersion=1.1.0
mvn versions:commit
git add pom.xml */pom.xml
git commit -m "chore: release version 1.1.0"
git tag -a v1.1.0 -m "Release v1.1.0"
```


## Workflow

### 1. Feature Development (Regular Requirements)

```bash
# Create feature branch from develop (named by JIRA task)
git checkout develop
git pull origin develop
git checkout -b feature/JIRA-123

# Commit after development
git add .
git commit -m "feat(user): implement user login [JIRA-123]"

# Push and create PR
git push origin feature/JIRA-123
# Create Pull Request to develop on GitHub/GitLab
```

### 2. Code Review

```mermaid
flowchart LR
    A["Create PR"] --> B["Code Review"]
    B --> C{"Review Passed?"}
    C -->|Yes| D["Merge to develop"]
    C -->|No| E["Modify Code"]
    E --> B
    D --> F["Delete feature branch"]
    D --> G["Auto deploy to QA1"]
```

### 3. Test Pass and Merge

```bash
# After QA1 passes, merge develop to master
git checkout master
git pull origin master
git merge develop
git push origin master

# Auto deploy to QA2
# CI/CD pipeline triggers automatically
```

### 4. Version Release

```bash
# After QA2 passes, update version and create Tag
git checkout master
mvn versions:set -DnewVersion=1.1.0
mvn versions:commit
git add pom.xml */pom.xml
git commit -m "chore: release version 1.1.0"

# Create release Tag
git tag -a v1.1.0 -m "Release v1.1.0"
git push origin master --tags

# Merge back to develop and update version
git checkout develop
git merge master
mvn versions:set -DnewVersion=1.2.0-SNAPSHOT
mvn versions:commit
git add pom.xml */pom.xml
git commit -m "chore: bump version to 1.2.0-SNAPSHOT"
git push origin develop
```

### 5. Urgent Requirement Handling

When urgent requirements need quick release mid-iteration:

```bash
# Create branch from latest snapshot (Tag)
git checkout v1.1.0
git checkout -b feature/JIRA-456

# Urgent development
git add .
git commit -m "feat: urgent feature [JIRA-456]"

# Merge directly to master after testing
git checkout master
git pull origin master
git merge feature/JIRA-456
# May need to resolve conflicts

# Create urgent release Tag
mvn versions:set -DnewVersion=1.2.0
mvn versions:commit
git add pom.xml */pom.xml
git commit -m "chore: urgent release version 1.2.0"
git tag -a v1.2.0 -m "Urgent Release v1.2.0"
git push origin master --tags

# Sync to develop
git checkout develop
git merge master
git push origin develop
```

### 6. Hotfix

When critical bugs are found in production:

```bash
# Create hotfix branch from production Tag
git checkout v1.1.0
git checkout -b hotfix/1.1.0

# Fix the issue
git add .
git commit -m "fix: critical security issue"

# Merge to master
git checkout master
git merge hotfix/1.1.0

# Create hotfix version Tag
mvn versions:set -DnewVersion=1.1.1
mvn versions:commit
git add pom.xml */pom.xml
git commit -m "chore: hotfix release version 1.1.1"
git tag -a v1.1.1 -m "Hotfix v1.1.1"
git push origin master --tags

# Sync to develop (ensure QA1 branch is up to date)
git checkout develop
git merge hotfix/1.1.0
git push origin develop

# Delete hotfix branch
git branch -d hotfix/1.1.0
```

## Commit Convention

### Commit Message Format

```
<type>(<scope>): <subject> [JIRA-xxx]

<body>

<footer>
```

### Type Categories

| Type | Description |
|------|-------------|
| feat | New feature |
| fix | Bug fix |
| docs | Documentation update |
| style | Code formatting (no functional change) |
| refactor | Refactoring (not new feature or fix) |
| perf | Performance optimization |
| test | Test related |
| chore | Build/tool changes |

### Examples

```bash
# New feature (linked to JIRA)
git commit -m "feat(user): add user registration [JIRA-123]"

# Bug fix
git commit -m "fix(auth): fix token expiration issue [JIRA-456]"

# Documentation update
git commit -m "docs: update README"

# Refactoring
git commit -m "refactor(order): simplify order processing logic"
```

## Protection Rules

### master Branch

- ✅ No direct push
- ✅ Requires Pull Request
- ✅ Requires code review (at least 1 person)
- ✅ Requires CI pass
- ✅ No force push

### develop Branch

- ✅ Requires Pull Request
- ✅ Requires code review
- ✅ Requires CI pass

## Conflict Resolution

```bash
# Update local develop
git checkout develop
git pull origin develop

# Switch to feature branch and rebase
git checkout feature/JIRA-xxx
git rebase develop

# Continue after resolving conflicts
git add .
git rebase --continue

# Force push (only for personal branches)
git push origin feature/JIRA-xxx --force-with-lease
```

## Release Checklist

Please confirm the following before release:

- [ ] All feature branches merged to develop
- [ ] QA1 environment testing passed
- [ ] develop merged to master
- [ ] QA2 environment testing passed
- [ ] Version number updated (removed SNAPSHOT/RC)
- [ ] CHANGELOG.md updated
- [ ] Tag created and pushed
- [ ] develop version updated to next SNAPSHOT
- [ ] Related JIRA tasks status updated

## Best Practices

1. **Small commits**: Each commit does one thing
2. **Frequent sync**: Regularly pull updates from develop
3. **Timely cleanup**: Delete feature branches after merge
4. **Meaningful commit messages**: Clearly describe changes, link JIRA task
5. **Code review**: All code must be reviewed
6. **Version consistency**: Ensure Maven version matches Git branch/Tag
7. **Snapshot management**: Use SNAPSHOT during development, remove on release

## FAQ

### Q: How to handle conflicts between multiple feature branches?

Merge base features first, then rebase subsequent feature branches to latest develop before merging.

### Q: What if urgent requirements conflict with normal iteration?

Pull urgent requirements from latest Tag, test independently, merge directly to master, then sync to develop.

### Q: When to update version numbers?

- Creating feature branch: No update
- Merging to develop: Keep SNAPSHOT
- Merging to master: Update to RC (optional)
- Creating Tag: Update to official version
- After Tag back to develop: Update to next SNAPSHOT

## Next Steps

- [[CI/CD|CI-CD]] - Configure automation pipeline
- [[Quick Start|Quick-Start]] - Start development
