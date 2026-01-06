# 持续集成

本项目支持多种 CI/CD 工具，可根据团队需求选择。

## 工具选型

| 工具 | 特点 | 适用场景 |
|------|------|----------|
| Jenkins | 开源、插件丰富 | 私有化部署 |
| CODING | 腾讯云一站式 DevOps | 国内云环境 |
| GitHub Actions | GitHub 原生集成 | 开源项目 |
| Codeup | 阿里云代码托管 | 阿里云生态 |
| Zadig | 云原生 CI/CD | Kubernetes 环境 |

## Jenkins 持续集成

### 流水线架构

```mermaid
flowchart LR
    subgraph Pipeline["Jenkins Pipeline"]
        CHECKOUT["Checkout"] --> BUILD["Build"]
        BUILD --> TEST["Test"]
        TEST --> SONAR["SonarQube"]
        SONAR --> PACKAGE["Package"]
        PACKAGE --> DOCKER["Docker Build"]
        DOCKER --> PUSH["Push Image"]
        PUSH --> DEPLOY["Deploy"]
    end

    GIT["Git Repository"] --> CHECKOUT
    DEPLOY --> K8S["Kubernetes"]

    style Pipeline fill:#D24939,color:#fff
```

### Jenkinsfile

```groovy
// .jenkins/Jenkinsfile
pipeline {
    agent {
        kubernetes {
            yaml '''
            apiVersion: v1
            kind: Pod
            spec:
              containers:
              - name: maven
                image: maven:3.8-openjdk-11
                command: ['sleep', 'infinity']
              - name: docker
                image: docker:dind
                securityContext:
                  privileged: true
            '''
        }
    }
    
    environment {
        DOCKER_REGISTRY = 'your-registry.com'
        IMAGE_NAME = 'eden-demo-cola'
    }
    
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        
        stage('Build') {
            steps {
                container('maven') {
                    sh 'mvn clean compile -T 4C -DskipTests'
                }
            }
        }
        
        stage('Test') {
            steps {
                container('maven') {
                    sh 'mvn test'
                }
            }
            post {
                always {
                    junit '**/target/surefire-reports/*.xml'
                }
            }
        }
        
        stage('SonarQube Analysis') {
            steps {
                container('maven') {
                    withSonarQubeEnv('SonarQube') {
                        sh 'mvn sonar:sonar'
                    }
                }
            }
        }
        
        stage('Package') {
            steps {
                container('maven') {
                    sh 'mvn package -T 4C -DskipTests'
                }
            }
        }
        
        stage('Docker Build & Push') {
            steps {
                container('docker') {
                    script {
                        def image = docker.build("${DOCKER_REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}")
                        docker.withRegistry("https://${DOCKER_REGISTRY}", 'docker-credentials') {
                            image.push()
                            image.push('latest')
                        }
                    }
                }
            }
        }
        
        stage('Deploy') {
            steps {
                sh """
                    helm upgrade --install eden-demo-cola ./helm \
                        --set image.tag=${BUILD_NUMBER} \
                        --namespace eden-demo
                """
            }
        }
    }
    
    post {
        success {
            dingtalk(
                robot: 'dingding-robot',
                type: 'MARKDOWN',
                title: '构建成功',
                text: ["### 构建成功 ✅\n- 项目: ${JOB_NAME}\n- 构建号: ${BUILD_NUMBER}"]
            )
        }
        failure {
            dingtalk(
                robot: 'dingding-robot',
                type: 'MARKDOWN',
                title: '构建失败',
                text: ["### 构建失败 ❌\n- 项目: ${JOB_NAME}\n- 构建号: ${BUILD_NUMBER}"]
            )
        }
    }
}
```

## GitHub Actions

### 工作流配置

```yaml
# .github/workflows/maven-ci.yml
name: Maven CI

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up JDK 11
      uses: actions/setup-java@v3
      with:
        java-version: '11'
        distribution: 'temurin'
        cache: maven
    
    - name: Build with Maven
      run: mvn -B package -T 4C -DskipTests
    
    - name: Run Tests
      run: mvn test
    
    - name: Upload Test Results
      uses: actions/upload-artifact@v3
      if: always()
      with:
        name: test-results
        path: '**/target/surefire-reports/*.xml'

  docker:
    needs: build
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v2
    
    - name: Login to Docker Hub
      uses: docker/login-action@v2
      with:
        username: ${{ secrets.DOCKER_USERNAME }}
        password: ${{ secrets.DOCKER_PASSWORD }}
    
    - name: Build and push
      uses: docker/build-push-action@v4
      with:
        context: .
        file: ./docker/Dockerfile
        push: true
        tags: |
          ${{ secrets.DOCKER_USERNAME }}/eden-demo-cola:latest
          ${{ secrets.DOCKER_USERNAME }}/eden-demo-cola:${{ github.sha }}
```

## CODING 持续集成

### 流水线配置

```yaml
# .coding/ci.yml
master:
  push:
    - stages:
        - name: 构建
          script: |
            mvn clean package -T 4C -DskipTests
        
        - name: 单元测试
          script: |
            mvn test
          artifacts:
            - '**/target/surefire-reports/*.xml'
        
        - name: 代码扫描
          script: |
            mvn sonar:sonar \
              -Dsonar.host.url=$SONAR_HOST \
              -Dsonar.login=$SONAR_TOKEN
        
        - name: 构建镜像
          script: |
            docker build -f docker/Dockerfile -t $DOCKER_REGISTRY/eden-demo-cola:$CI_BUILD_NUMBER .
            docker push $DOCKER_REGISTRY/eden-demo-cola:$CI_BUILD_NUMBER
        
        - name: 部署
          script: |
            kubectl set image deployment/eden-demo-cola \
              eden-demo-cola=$DOCKER_REGISTRY/eden-demo-cola:$CI_BUILD_NUMBER
```

## 质量门禁

### SonarQube 配置

```properties
# .sonarcloud.properties
sonar.projectKey=shiyindaxiaojie_eden-demo-cola
sonar.organization=shiyindaxiaojie
sonar.sources=.
sonar.exclusions=**/test/**,**/target/**
sonar.java.binaries=**/target/classes
sonar.coverage.jacoco.xmlReportPaths=**/target/site/jacoco/jacoco.xml
```

### 质量指标

| 指标 | 阈值 | 说明 |
|------|------|------|
| 代码覆盖率 | ≥ 80% | 单元测试覆盖 |
| 重复代码 | ≤ 3% | 代码重复率 |
| 技术债务 | ≤ 5d | 修复时间 |
| Bug | 0 | 阻断/严重级别 |
| 漏洞 | 0 | 安全漏洞 |

## 分支策略

```mermaid
gitGraph
    commit id: "init"
    branch develop
    checkout develop
    commit id: "feature-1"
    branch feature/user
    checkout feature/user
    commit id: "user-impl"
    checkout develop
    merge feature/user
    checkout main
    merge develop tag: "v1.0.0"
    checkout develop
    commit id: "feature-2"
    branch hotfix/bug-fix
    checkout hotfix/bug-fix
    commit id: "fix"
    checkout main
    merge hotfix/bug-fix tag: "v1.0.1"
    checkout develop
    merge hotfix/bug-fix
```

### 分支说明

| 分支 | 用途 | 保护规则 |
|------|------|----------|
| main | 生产分支 | 禁止直接推送，需 PR 合并 |
| develop | 开发分支 | 需代码审查 |
| feature/* | 功能分支 | 从 develop 创建 |
| hotfix/* | 热修复分支 | 从 main 创建 |
| release/* | 发布分支 | 从 develop 创建 |

## 下一步

- [[部署指南|Deployment]] - 了解部署方式
- [[Git 分支管理|Git-Workflow]] - 详细分支策略
