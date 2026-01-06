# 部署指南

本项目支持多种部署方式，可根据实际需求选择。

## 部署方式对比

| 方式 | 适用场景 | 复杂度 |
|------|----------|--------|
| FatJar | 快速部署、单机环境 | ⭐ |
| Assembly | 传统服务器部署 | ⭐⭐ |
| Jib | 无 Docker 环境构建镜像 | ⭐⭐ |
| Docker | 容器化部署 | ⭐⭐⭐ |
| Helm | Kubernetes 集群部署 | ⭐⭐⭐⭐ |

## FatJar 部署

最简单的部署方式，打包成可执行 JAR。

### 打包

```bash
mvn -T 4C clean package -DskipTests
```

### 启动

```bash
java -Dserver.port=8081 \
     -Dspring.profiles.active=prod \
     -jar eden-demo-cola-start/target/eden-demo-cola-start.jar
```

### JVM 参数优化

```bash
java -Xms512m -Xmx1024m \
     -XX:+UseG1GC \
     -XX:MaxGCPauseMillis=200 \
     -Dserver.port=8081 \
     -jar eden-demo-cola-start.jar
```

## Assembly 打包部署

生成包含启动脚本的压缩包，适合传统服务器部署。

### 打包

```bash
mvn -P assembly -T 4C clean package -DskipTests
```

生成文件：
- `target/eden-demo-cola-start-assembly.zip`
- `target/eden-demo-cola-start-assembly.tar.gz`

### 部署

```bash
# 解压
tar -zxvf eden-demo-cola-start-assembly.tar.gz
cd eden-demo-cola-start

# 启动
./bin/startup.sh

# 停止
./bin/shutdown.sh
```

### 目录结构

```
eden-demo-cola-start/
├── bin/
│   ├── startup.sh      # Linux 启动脚本
│   ├── startup.bat     # Windows 启动脚本
│   └── shutdown.sh     # 停止脚本
├── conf/               # 配置文件
├── lib/                # 依赖 JAR
└── logs/               # 日志目录
```

## Jib 镜像部署

使用 Google Jib 插件，无需安装 Docker 即可构建镜像。

### 构建并推送

```bash
mvn -T 4C -U package -DskipTests
mvn -pl eden-demo-cola-start jib:build \
    -Djib.disableUpdateChecks=true \
    -Djib.to.image=your-registry/eden-demo-cola:latest \
    -Djib.to.auth.username=xxx \
    -Djib.to.auth.password=xxx
```

### 本地构建

```bash
mvn -pl eden-demo-cola-start jib:dockerBuild \
    -Djib.to.image=eden-demo-cola:latest
```

## Docker 容器部署

基于 Spring Boot 分层特性构建优化镜像。

### 构建镜像

```bash
docker build -f docker/Dockerfile -t eden-demo-cola:latest .
```

### 运行容器

```bash
docker run -d \
    --name eden-demo-cola \
    -p 8081:8081 \
    -e SPRING_PROFILES_ACTIVE=prod \
    -e JAVA_OPTS="-Xms512m -Xmx1024m" \
    eden-demo-cola:latest
```

### Docker Compose

```yaml
# docker-compose.yml
version: '3.8'
services:
  eden-demo-cola:
    image: eden-demo-cola:latest
    ports:
      - "8081:8081"
    environment:
      - SPRING_PROFILES_ACTIVE=prod
      - JAVA_OPTS=-Xms512m -Xmx1024m
    volumes:
      - ./logs:/app/logs
    restart: unless-stopped
```

```bash
docker-compose up -d
```

## Helm 应用部署

使用 Helm 管理 Kubernetes 资源。

### 部署架构

```mermaid
flowchart TB
    subgraph K8s["Kubernetes Cluster"]
        subgraph NS["Namespace: eden-demo"]
            ING["Ingress"]
            SVC["Service"]
            DEP["Deployment"]
            POD1["Pod 1"]
            POD2["Pod 2"]
            CM["ConfigMap"]
            SEC["Secret"]
        end
    end

    CLIENT["Client"] --> ING
    ING --> SVC
    SVC --> POD1
    SVC --> POD2
    DEP --> POD1
    DEP --> POD2
    POD1 --> CM
    POD1 --> SEC
    POD2 --> CM
    POD2 --> SEC

    style K8s fill:#326CE5,color:#fff
    style NS fill:#87CEEB
```

### 安装

```bash
# 安装
helm install eden-demo-cola ./helm

# 指定命名空间
helm install eden-demo-cola ./helm -n eden-demo --create-namespace

# 自定义配置
helm install eden-demo-cola ./helm \
    --set replicaCount=3 \
    --set image.tag=v1.0.0
```

### 升级

```bash
helm upgrade eden-demo-cola ./helm --set image.tag=v1.1.0
```

### 卸载

```bash
helm uninstall eden-demo-cola
```

### values.yaml 配置

```yaml
# helm/values.yaml
replicaCount: 2

image:
  repository: eden-demo-cola
  tag: latest
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 8081

ingress:
  enabled: true
  hosts:
    - host: eden-demo-cola.example.com
      paths:
        - path: /
          pathType: Prefix

resources:
  limits:
    cpu: 1000m
    memory: 1024Mi
  requests:
    cpu: 500m
    memory: 512Mi

env:
  SPRING_PROFILES_ACTIVE: prod
  JAVA_OPTS: "-Xms512m -Xmx1024m"
```

## 健康检查

### 端点配置

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics
  endpoint:
    health:
      show-details: when_authorized
```

### Kubernetes 探针

```yaml
livenessProbe:
  httpGet:
    path: /actuator/health/liveness
    port: 8081
  initialDelaySeconds: 60
  periodSeconds: 10

readinessProbe:
  httpGet:
    path: /actuator/health/readiness
    port: 8081
  initialDelaySeconds: 30
  periodSeconds: 5
```

## 下一步

- [[持续集成|CI-CD]] - 配置 CI/CD 流水线
- [[组件集成指南|Component-Integration]] - 集成中间件组件
