# Docker & Containers — Production Depth

> Containerization is now assumed knowledge. What separates senior engineers in interviews is understanding *why* containers work the way they do: the Linux primitives underneath, the security implications, the performance boundaries, and the operational patterns that make container deployments reliable at scale.

---

## 1. Container Internals — What Actually Happens at `docker run`

Containers are not magic. They are Linux processes with restrictions applied via kernel features.

```
docker run --memory=512m --cpus=1 my-app

  → fork() → child process
  → unshare(CLONE_NEWPID | CLONE_NEWNET | CLONE_NEWNS | ...)  → namespaces
  → cgroup_add(pid, cpu_quota=100000, mem_limit=512MB)         → resource limits
  → mount(overlayfs, lowerdir=image_layers, upperdir=writable) → filesystem
  → execve("/usr/local/bin/java", ...)                        → run app
```

### Linux Namespaces — Isolation Mechanisms

| Namespace | Isolates | Effect |
|---|---|---|
| PID | Process IDs | Container sees its own PID 1, can't see host processes |
| Network | Network stack | Container has its own NICs, routing table, iptables |
| Mount | Filesystem mounts | Container sees its own root filesystem |
| UTS | Hostname, domain | Container has its own hostname |
| IPC | Inter-process communication | Container has isolated shared memory, semaphores |
| User | User/group IDs | Container UID 0 can map to non-root on host |
| Cgroup | cgroup hierarchy | Nested resource limits |

### cgroups — Resource Control

```
cgroups v2 hierarchy example:

/sys/fs/cgroup/system.slice/docker-abc123.scope/
  ├── cpu.max:      100000 100000   → 100% of one CPU
  ├── memory.max:   536870912       → 512MB
  ├── memory.swap.max: 0            → no swap
  ├── blkio.weight: 100             → I/O throttle
  └── pids.max:     256             → max 256 processes

What happens when you exceed:
  CPU quota: process is throttled (not killed) — requests slow down
  Memory limit: OOM killer invoked → container killed with exit code 137
  PID limit: fork() fails — application errors out
```

> [!WARNING]
> JVM does NOT respect container memory limits by default in older versions. JVM reads /proc/meminfo (host memory) to set heap size. On a 32GB host, JVM in a 512MB container tries to use 8GB heap → OOM immediately. Fix: Java 10+ automatically respects cgroup limits with `-XX:+UseContainerSupport` (enabled by default in Java 11+).

### Union Filesystem (OverlayFS) — Layers

```
Image layers (read-only):
  Layer 4: COPY target/app.jar /app.jar          ← top layer
  Layer 3: RUN apt-get install -y curl           ← changes apt state
  Layer 2: RUN apt-get update                    ← changes apt state
  Layer 1: FROM eclipse-temurin:17-jre-alpine    ← base OS

Container writable layer (copy-on-write):
  Your container = all read-only layers + thin writable layer on top
  
  Read: check writable layer first → then layers top-to-bottom
  Write: copy file from read-only layer into writable layer, then modify
  Delete: create "whiteout" file in writable layer masking the original

Why this matters:
  Two containers share the same image layers → minimal disk usage
  A 200MB image shared by 10 containers = 200MB total disk, not 2GB
  But: write-heavy containers accumulate large writable layers
```

### Container vs VM

| Aspect | Container | VM |
|---|---|---|
| Kernel sharing | Shares host kernel | Has its own kernel |
| Isolation | Namespace/cgroup | Hardware virtualization (hypervisor) |
| Startup time | Milliseconds | Seconds to minutes |
| Overhead | Near-zero (5-10% max) | 5-20% overhead |
| Security isolation | Process-level (breakout risk) | Hardware-enforced (stronger) |
| Size | MBs | GBs |
| Density | 100s per host | 10s per host |

---

## 2. Dockerfile Best Practices — Production Java

### Layer Caching Strategy (Critical for CI Speed)

```dockerfile
# BAD: changes to source code invalidate ALL layers below
FROM eclipse-temurin:17-jre-alpine
COPY . /app                         # ← any source change invalidates everything below
RUN ./mvnw package -DskipTests
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "target/app.jar"]

# GOOD: dependencies cached separately from source code
FROM eclipse-temurin:17-jdk-alpine AS builder
WORKDIR /build
COPY pom.xml .                      # ← copy dependencies spec first
COPY .mvn .mvn
COPY mvnw .
RUN ./mvnw dependency:go-offline    # ← download deps (cached until pom.xml changes)
COPY src ./src                      # ← source changes only invalidate from here
RUN ./mvnw package -DskipTests

FROM eclipse-temurin:17-jre-alpine AS runtime
WORKDIR /app
RUN addgroup -S appgroup && adduser -S appuser -G appgroup   # non-root user
COPY --from=builder /build/target/*.jar app.jar
RUN chown appuser:appgroup app.jar
USER appuser
EXPOSE 8080
ENTRYPOINT ["java", \
            "-XX:+UseContainerSupport", \
            "-XX:MaxRAMPercentage=75.0", \
            "-XX:+ExitOnOutOfMemoryError", \
            "-jar", "app.jar"]
```

### JVM Flags Explained

```
-XX:+UseContainerSupport      → read cgroup limits (Java 11+, on by default)
-XX:MaxRAMPercentage=75.0     → heap = 75% of container memory limit
                                (leaves 25% for off-heap: metaspace, thread stacks, code cache)
-XX:+ExitOnOutOfMemoryError   → crash instead of hanging in degraded state
                                (let container orchestrator restart cleanly)
-Djava.security.egd=file:/dev/./urandom → faster SecureRandom (container startup perf)
```

### Multi-Stage Build Benefits

```
Without multi-stage: image contains JDK + Maven + source code + build artifacts
  Image size: ~800MB

With multi-stage: final image contains only JRE + compiled jar
  Image size: ~180MB (builder discarded)
  Attack surface: dramatically reduced (no compiler, no build tools, no source)
  Pull time: 4× faster → faster deployments, faster auto-scaling
```

### ENTRYPOINT vs CMD

```dockerfile
# ENTRYPOINT: fixed command — always runs, cannot be overridden (without --entrypoint flag)
# CMD: default arguments — can be overridden at docker run time

# Pattern 1: Fixed executable, configurable args
ENTRYPOINT ["java", "-jar", "app.jar"]
CMD ["--spring.profiles.active=prod"]   # override: docker run myapp --spring.profiles.active=dev

# Pattern 2: Shell form (avoid — doesn't handle signals properly)
ENTRYPOINT java -jar app.jar             # PID 1 = /bin/sh, not java → SIGTERM not forwarded

# Pattern 3: exec form (correct — java IS PID 1)
ENTRYPOINT ["java", "-jar", "app.jar"]  # PID 1 = java → SIGTERM handled by JVM shutdown hooks
```

> [!WARNING]
> Shell form ENTRYPOINT (`ENTRYPOINT java -jar app.jar`) runs as `/bin/sh -c "java -jar app.jar"`. When Docker sends SIGTERM (on `docker stop`), the shell receives it but doesn't forward to child processes. Your JVM shutdown hooks never run. Use exec form (array syntax) so Java is PID 1.

### .dockerignore

```
# .dockerignore — critical for security and build performance
target/
.git/
.gitignore
*.md
*.log
.env
.env.*
local.properties
application-local.yml
Dockerfile
docker-compose*.yml
.idea/
*.iml
```

---

## 3. Container Networking

```
Default Bridge Network:
  Container A (172.17.0.2) ──→ docker0 bridge ──→ Container B (172.17.0.3)
  docker0: 172.17.0.1 (gateway)
  Containers communicate by IP or --link (deprecated) or DNS name (user-defined networks)
  
  User-defined network (recommended):
  docker network create mynet
  Containers on mynet can resolve each other by container name (built-in DNS)
  
Host Network (--network=host):
  Container uses host's network stack directly
  Container port 8080 = host port 8080 (no mapping needed)
  Best performance (no NAT overhead)
  No isolation: container can bind to any host port
  Use: high-performance networking, legacy apps expecting host network
  
Overlay Network (Docker Swarm / K8s):
  Multi-host: containers on different physical hosts communicate
  VXLAN encapsulation over host network
  Performance overhead vs bridge
```

| Network Mode | Performance | Isolation | Use Case |
|---|---|---|---|
| Bridge | Medium | Good | Local dev, compose |
| Host | Best | None | High-throughput, K8s hostNetwork |
| Overlay | Lower | Good | Multi-host (Swarm/K8s) |
| None | N/A | Total | Batch jobs needing no network |

---

## 4. Docker Compose for Local Development

```yaml
# docker-compose.yml — Spring Boot + PostgreSQL + Redis + Kafka
version: "3.9"

services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
      target: runtime
    ports:
      - "8080:8080"
    environment:
      - SPRING_PROFILES_ACTIVE=local
      - SPRING_DATASOURCE_URL=jdbc:postgresql://postgres:5432/appdb
      - SPRING_DATASOURCE_USERNAME=appuser
      - SPRING_DATASOURCE_PASSWORD=${DB_PASSWORD:-localpassword}
      - SPRING_REDIS_HOST=redis
      - SPRING_REDIS_PORT=6379
      - SPRING_KAFKA_BOOTSTRAP_SERVERS=kafka:9092
    depends_on:
      postgres:
        condition: service_healthy      # wait for healthcheck, not just start
      redis:
        condition: service_healthy
      kafka:
        condition: service_healthy
    volumes:
      - ./logs:/app/logs               # persist logs for debugging
    networks:
      - backend

  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: appdb
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: ${DB_PASSWORD:-localpassword}
    volumes:
      - postgres_data:/var/lib/postgresql/data    # named volume — survives compose restart
      - ./db/init.sql:/docker-entrypoint-initdb.d/init.sql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U appuser -d appdb"]
      interval: 5s
      timeout: 5s
      retries: 10
    networks:
      - backend

  redis:
    image: redis:7-alpine
    command: redis-server --save 60 1 --loglevel warning
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5
    networks:
      - backend

  zookeeper:
    image: confluentinc/cp-zookeeper:7.5.0
    environment:
      ZOOKEEPER_CLIENT_PORT: 2181
    networks:
      - backend

  kafka:
    image: confluentinc/cp-kafka:7.5.0
    depends_on:
      - zookeeper
    environment:
      KAFKA_BROKER_ID: 1
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka:9092
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
      KAFKA_AUTO_CREATE_TOPICS_ENABLE: "true"
    healthcheck:
      test: ["CMD", "kafka-broker-api-versions", "--bootstrap-server", "localhost:9092"]
      interval: 10s
      timeout: 10s
      retries: 10
    networks:
      - backend

volumes:
  postgres_data:
  redis_data:

networks:
  backend:
    driver: bridge
```

> [!TIP]
> `depends_on` with `condition: service_healthy` requires a `healthcheck` defined on the dependency. Without healthcheck conditions, `depends_on` only waits for the container to start — not for the service inside to be ready. Many production incidents happen because the same pattern (no healthcheck) is used and app starts before DB is accepting connections.

---

## 5. Container Security

### Non-Root User (Critical)

```dockerfile
# Without this: your process runs as root inside container
# If attacker escapes container (CVE), they have root on host

RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser   # all subsequent RUN, CMD, ENTRYPOINT use this user

# Verify: docker run myapp whoami → should print "appuser"
```

### Read-Only Filesystem

```bash
# Prevent any writes to container filesystem (except explicitly mounted volumes)
docker run --read-only \
  --tmpfs /tmp:rw,noexec,nosuid,size=128m \   # allow /tmp writes
  --tmpfs /app/logs:rw,size=256m \             # allow log writes
  my-app
```

### Secrets Management

```dockerfile
# NEVER do this — secret is in layer history forever
ENV DB_PASSWORD=mysecretpassword

# NEVER do this — ARG is in image build history
ARG DB_PASSWORD
ENV DB_PASSWORD=$DB_PASSWORD
```

```yaml
# Docker Compose with secrets (development)
services:
  app:
    environment:
      - DB_PASSWORD_FILE=/run/secrets/db_password   # read from file
    secrets:
      - db_password

secrets:
  db_password:
    file: ./secrets/db_password.txt  # .gitignore this directory
```

```java
// Application: read secret from file (compatible with Docker secrets + K8s secrets)
@Value("${DB_PASSWORD:#{null}}")
private String dbPasswordEnv;

@Value("${DB_PASSWORD_FILE:#{null}}")
private String dbPasswordFile;

@PostConstruct
public String resolvePassword() {
    if (dbPasswordEnv != null) return dbPasswordEnv;
    if (dbPasswordFile != null) {
        return Files.readString(Path.of(dbPasswordFile)).trim();
    }
    throw new IllegalStateException("DB_PASSWORD or DB_PASSWORD_FILE must be set");
}
```

### Image Scanning

```bash
# Trivy: fast, comprehensive vulnerability scanner
trivy image eclipse-temurin:17-jre-alpine    # scan base image
trivy image myapp:latest                      # scan your built image

# Output example:
# eclipse-temurin:17-jre-alpine (alpine 3.18.4)
# HIGH: 2, MEDIUM: 5, LOW: 12
# CVE-2023-XXXX: openssl HIGH - fixed in 3.1.4-r1

# Integrate in CI/CD: fail build on HIGH/CRITICAL
trivy image --exit-code 1 --severity HIGH,CRITICAL myapp:latest
```

### Distroless Base Images

```dockerfile
# Traditional: alpine (5MB, but has shell, package manager, utilities)
FROM eclipse-temurin:17-jre-alpine

# Distroless: no shell, no package manager, minimal attack surface
FROM gcr.io/distroless/java17-debian12
COPY --from=builder /build/target/app.jar /app.jar
ENTRYPOINT ["/app.jar"]   # can't use shell commands here
```

---

## 6. Container Resource Limits

```bash
# CPU limits
docker run --cpus="1.5" myapp              # max 1.5 CPUs (soft cap via quota)
docker run --cpu-shares=512 myapp          # relative weight (default=1024) — only matters under contention

# Memory limits
docker run --memory=512m myapp             # hard limit: OOM kill at 512MB
docker run --memory=512m --memory-swap=512m myapp  # disable swap

# Combined
docker run \
  --cpus="2" \
  --memory="1g" \
  --memory-reservation="512m" \           # soft limit: reclaim under memory pressure
  --pids-limit=256 \                      # max processes (fork bomb protection)
  myapp
```

### Why Limits Matter — Noisy Neighbor

```
Without limits (shared host):

  Container A (runaway): ████████████████████████████ 90% CPU
  Container B (your app): ██ 10% CPU  ← starved
  
  Impact: your app's P99 latency goes from 50ms to 5000ms
  Root cause: Container A is in another team's service, you can't control it
  
With limits:
  Container A: capped at 2 CPUs (its configured limit)
  Container B: guaranteed 2 CPUs (its configured limit)
  
  K8s term: "Requests" = guaranteed, "Limits" = maximum
  Set Requests = Limits for production (Guaranteed QoS class, never evicted)
```

---

## 7. Docker in CI/CD

### Build Pipeline

```yaml
# GitHub Actions: build, scan, push, deploy
name: Build and Deploy

on:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      # Layer cache: reuse layers from previous builds
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Cache Docker layers
        uses: actions/cache@v3
        with:
          path: /tmp/.buildx-cache
          key: ${{ runner.os }}-buildx-${{ github.sha }}
          restore-keys: |
            ${{ runner.os }}-buildx-

      - name: Build image
        uses: docker/build-push-action@v5
        with:
          context: .
          push: false
          load: true
          tags: myapp:${{ github.sha }}
          cache-from: type=local,src=/tmp/.buildx-cache
          cache-to: type=local,dest=/tmp/.buildx-cache-new,mode=max

      - name: Scan for vulnerabilities
        run: |
          docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
            aquasec/trivy:latest image \
            --exit-code 1 \
            --severity HIGH,CRITICAL \
            myapp:${{ github.sha }}

      - name: Push to ECR
        if: success()
        run: |
          aws ecr get-login-password | docker login --username AWS \
            --password-stdin $ECR_REGISTRY
          docker tag myapp:${{ github.sha }} $ECR_REGISTRY/myapp:${{ github.sha }}
          docker push $ECR_REGISTRY/myapp:${{ github.sha }}
          # Also tag as latest
          docker tag myapp:${{ github.sha }} $ECR_REGISTRY/myapp:latest
          docker push $ECR_REGISTRY/myapp:latest
```

### Multi-Architecture Builds

```bash
# Build for both Intel (amd64) and ARM (arm64 — AWS Graviton, Apple M1)
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  --push \
  -t myregistry/myapp:latest .

# Why this matters: 
# AWS Graviton3 (c7g/m7g instances) = 40% better price/performance than x86
# Apple Silicon developers + Intel CI: catch arch-specific issues early
```

---

## 8. Docker to Kubernetes — Transition

### Why Kubernetes

| Capability | Docker Compose | Kubernetes |
|---|---|---|
| Self-healing | No (stopped = dead) | Yes (restarts failed pods automatically) |
| Auto-scaling | No | Yes (HPA: scale on CPU/memory/custom metrics) |
| Rolling deployments | No | Yes (zero-downtime, configurable strategy) |
| Service discovery | DNS per compose network | Built-in DNS (service.namespace.svc.cluster.local) |
| Config/Secret management | Env vars / files | ConfigMap / Secret (K8s primitives) |
| Multi-host | Swarm (limited) | Native multi-node cluster |
| Resource management | --cpus / --memory flags | Requests & Limits per container |
| Health checks + restart | Limited | Liveness + Readiness + Startup probes |

### Core K8s Concepts (Docker Mental Model)

```
Docker Compose term → Kubernetes equivalent

docker-compose.yml service → Deployment
  (manages desired replica count, rolling updates)

Container                 → Pod (smallest deployable unit; 1+ containers)

docker-compose scale      → HorizontalPodAutoscaler

Port mapping              → Service (ClusterIP/NodePort/LoadBalancer)
  (stable DNS name + virtual IP in front of pods)

depends_on                → Init containers + readiness probes

environment variables     → ConfigMap (non-secret) / Secret (sensitive)

volumes                   → PersistentVolumeClaim

Nginx proxy               → Ingress (HTTP routing rules)
```

### Sample Kubernetes Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: chat-service
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: chat-service
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1          # allow 1 extra pod during update
      maxUnavailable: 0    # never go below desired count (zero-downtime)
  template:
    metadata:
      labels:
        app: chat-service
    spec:
      containers:
        - name: chat-service
          image: myregistry/chat-service:1.2.3
          ports:
            - containerPort: 8080
          resources:
            requests:
              cpu: "500m"      # 0.5 CPU guaranteed
              memory: "512Mi"
            limits:
              cpu: "1000m"     # 1 CPU max
              memory: "1Gi"    # 1GB max — OOM kill if exceeded
          env:
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: db-secrets
                  key: password
          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: 8080
            initialDelaySeconds: 20
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8080
            initialDelaySeconds: 60
            periodSeconds: 10
            failureThreshold: 3   # restart pod after 3 consecutive failures
```

### When Docker Compose Is Enough

Docker Compose is the right tool when:
- Local development environment (all devs run the same stack)
- Single-server deployment where K8s operational overhead isn't justified
- Small team with <5 services and predictable, stable load
- Proof of concept or early-stage startup

K8s is justified when:
- Multi-server clustering is required for availability
- Auto-scaling is needed (traffic varies significantly)
- Team has > 10 microservices with independent deployment cadences
- You need advanced scheduling, custom operators, or GitOps workflows

---

## 9. Interview Questions

**Q1: A containerized Java app uses 1.5GB RAM but you set --memory=512m. What happens?**

The Linux OOM killer fires. The container process receives SIGKILL (cannot be caught — different from SIGTERM). Exit code is 137 (128 + 9). Without `-XX:+ExitOnOutOfMemoryError`, the JVM may hang in a degraded state before the OOM killer fires, causing requests to time out rather than fail fast. The container restarts if a restart policy is configured. Root cause investigation: first check if JVM is misconfigured (heap + metaspace + thread stacks + code cache > limit), then check for memory leaks. Use `-Xlog:gc*` logs to see heap usage trends.

**Q2: Your Docker build takes 8 minutes in CI. How do you bring it under 2 minutes?**

Layer cache strategy: (1) Separate dependency download from source copy — `COPY pom.xml` then `RUN mvn dependency:go-offline` before `COPY src/`. Now only the last layer is invalidated on source changes. (2) Enable BuildKit cache mounts for Maven local repo: `RUN --mount=type=cache,target=/root/.m2 mvn package`. (3) Use Docker layer caching in CI (GitHub Actions cache action). (4) Multi-stage: don't include dev tools in final image — smaller = faster push/pull. (5) Check if base image is being pulled each build — use specific digests and a local registry mirror.

**Q3: Container A has no resource limits. Container B has `--memory=256m`. A runaway leak in Container A causes the host to OOM. What happens to B?**

Host kernel OOM killer picks processes to kill by OOM score. Container A (no limits, large RSS) gets highest score → killed first. But if kill of A doesn't free enough memory fast enough, Container B may also get killed despite being within its limit. Prevention: ALWAYS set resource limits on all containers. In K8s, namespaces should have LimitRange defaults so no pod can run without limits. Unlimited containers are a noisy-neighbor risk for every other container on the host.

**Q4: How do you handle configuration differences between environments (dev/staging/prod) in Docker?**

Never bake environment-specific config into the image. Approaches by preference: (1) Environment variables — twelve-factor app pattern. Config passed at runtime via `-e` or compose env_file. (2) Mounted ConfigMaps (K8s) — config files mounted at runtime, not baked in. (3) Secrets Manager at startup — Spring Cloud AWS / Vault Agent fetches secrets on app startup. The image is identical across all environments. What changes is the runtime configuration injected by the orchestrator. This enables the same artifact to be promoted from staging to production without rebuild.

**Q5: What is the difference between Dockerfile COPY and ADD?**

`ADD` has two hidden behaviors: (1) auto-extracts tar archives, (2) fetches URLs. Both are sources of surprise and security issues (fetching from a URL at build time introduces a dependency on external resources + potential supply chain attack). Use `COPY` for everything except when you intentionally need tar extraction. For downloading files, use `RUN curl` with an explicit checksum verification. This is a Docker best practice that interviewers use to test Dockerfile knowledge depth.

---

## 10. Revision Cheatsheet

```
CONTAINER INTERNALS:
  Namespaces: PID, Network, Mount, UTS, IPC, User → isolation
  cgroups: CPU quota, memory limit, PID limit → resource control
  OverlayFS: read-only image layers + writable container layer (copy-on-write)
  
  OOM exit code: 137 (SIGKILL from kernel)
  JVM fix: -XX:+UseContainerSupport -XX:MaxRAMPercentage=75.0

DOCKERFILE ORDER (for cache efficiency):
  1. FROM base image
  2. Install OS packages (changes rarely)
  3. COPY dependency spec (pom.xml, package.json)
  4. RUN download dependencies
  5. COPY source code
  6. RUN build
  ↑ Source changes only invalidate from step 5

ENTRYPOINT vs CMD:
  ENTRYPOINT: fixed executable — always runs
  CMD: default args — overridable at docker run
  ALWAYS use exec form (array) not shell form — PID 1 gets signals

MULTI-STAGE BUILD:
  Builder stage: JDK + Maven + source
  Runtime stage: JRE + jar only
  Result: ~180MB image vs ~800MB

SECURITY:
  Non-root user: adduser → USER appuser
  Secrets: never in ENV or ARG — use Docker secrets / volume mount
  Read-only: --read-only + --tmpfs for writable paths
  Scanning: trivy image myapp:latest --severity HIGH,CRITICAL
  Distroless: no shell, minimal attack surface

NETWORKING:
  Bridge: default, container DNS by name on user-defined networks
  Host: container = host network, best performance, no isolation
  Overlay: multi-host via VXLAN (Swarm/K8s)

RESOURCE LIMITS:
  --cpus: hard throttle (not killed, just slowed)
  --memory: OOM kill on exceed
  No limits = noisy neighbor risk

K8s vs Compose:
  Compose: local dev, single server, simple workloads
  K8s: multi-node, auto-scaling, self-healing, 10+ services
  
  K8s equivalents: Service=Deployment, Container=Pod, Env=ConfigMap/Secret,
                   Port mapping=Service, depends_on=readiness probe
```
