# AWS Essentials — Interview Depth

> You've run EC2, S3, and ECS in production. This module skips the "what is a bucket" level and goes directly to the questions interviewers use to separate someone who's used AWS from someone who understands it. Tradeoffs, failure modes, architecture decisions.

---

## 1. EC2 Deep Dive

### Instance Families

| Family | Optimized For | Examples | When to Use |
|---|---|---|---|
| M (General) | Balanced CPU/RAM | m5.xlarge, m6i.2xlarge | Web servers, app servers |
| C (Compute) | High CPU | c5.2xlarge, c6g | CPU-bound: encoding, ML inference |
| R (Memory) | High RAM/CPU ratio | r5.4xlarge, r6i | Redis, JVM heap-heavy apps, in-memory DB |
| I/D (Storage) | Fast local NVMe | i3.xlarge, d3 | Elasticsearch, Cassandra data nodes |
| T (Burstable) | Baseline + burst | t3.medium, t4g | Dev/staging, low-traffic apps |
| G/P (Accelerated) | GPU | g4dn, p3 | ML training, video rendering |

### T-Series CPU Credits — The Hidden Trap

T-series instances operate at a baseline CPU percentage (e.g., t3.medium = 20% baseline). When CPU < baseline, they accumulate credits. Credits enable bursting above baseline.

```
t3.medium:
  Baseline:     20% of 2 vCPUs = 0.4 vCPUs continuously
  Burst:        up to 2 vCPUs (using credits)
  Credit earn:  24 credits/hour at baseline
  Credit cost:  1 credit = 1 vCPU × 1 minute at 100%

Scenario: App suddenly spikes to 100% CPU
  Credits available: 288 (12 hours of baseline)
  Time before depletion at 100%: 288 / (2 vCPUs × 60 min) = ~2.4 hours
  After depletion: CPU throttled to 20% → application slows dramatically
```

> [!WARNING]
> **Battle-tested interview insight:** T-series instances are a common production trap. Developers run t3.medium in production because it's cheap. During normal load, it's fine. During a traffic spike or deployment, CPU shoots to 100%, burns credits, then throttles to 20% — causing massive latency spikes that look like application bugs. Solution: use `t3.unlimited` (paid bursting) or upgrade to M-series for production workloads.

### Auto Scaling Groups

```
              ┌─────────────────────────────────────────────┐
              │              Auto Scaling Group              │
              │                                             │
              │  Launch Template:                           │
              │    - AMI, instance type, security groups    │
              │    - User data script (bootstrap commands)  │
              │    - IAM instance profile                   │
              │                                             │
              │  Desired: 4    Min: 2    Max: 20            │
              └──────────────┬──────────────────────────────┘
                             │
              ┌──────────────▼──────────────────────────────┐
              │         Scaling Policies                     │
              │                                             │
              │  Target Tracking: maintain CPU at 60%        │
              │  Step Scaling: CPU > 80% → add 2, CPU > 90% → add 5 │
              │  Scheduled: weekday 9am → scale to 10,       │
              │             weekend → scale to 2            │
              └─────────────────────────────────────────────┘
```

**User Data Bootstrap Script:**
```bash
#!/bin/bash
# Runs on every new instance launch
yum update -y
amazon-linux-extras install java-openjdk17 -y
aws s3 cp s3://my-deployments/app-latest.jar /opt/app/app.jar
systemctl start my-app
```

### Placement Groups

| Type | Network | Failure Domain | Use Case |
|---|---|---|---|
| Cluster | Ultra-low latency (10 Gbps+) | All in same AZ — entire group can fail together | HPC, low-latency Kafka clusters, gaming |
| Spread | Standard | Each instance on distinct hardware | Critical small clusters (primary DB replicas) |
| Partition | Standard | Groups of instances on separate hardware | Hadoop HDFS, Cassandra, HDFS — tolerate rack failure |

### Security Groups vs NACLs

| Feature | Security Group | NACL |
|---|---|---|
| Level | Instance (ENI) | Subnet |
| State | **Stateful** — return traffic auto-allowed | **Stateless** — must explicitly allow return traffic |
| Rules | Allow only (no explicit deny) | Allow AND deny rules |
| Rule evaluation | All rules evaluated | Rules evaluated in order (number), first match wins |
| Default | Deny all inbound, allow all outbound | Allow all inbound and outbound |

**Why stateful matters:**
```
Security Group:
  Inbound rule: allow TCP 80 from 0.0.0.0/0
  Outbound rule: (none needed)
  → Return traffic on ephemeral ports (32768-60999) is automatically allowed

NACL:
  Inbound rule 100: allow TCP 80 from 0.0.0.0/0
  Outbound rule 100: MUST also allow TCP 32768-60999 to 0.0.0.0/0
  → Without outbound ephemeral rule, responses are blocked
```

> [!NOTE]
> **Battle-tested interview insight:** NACLs are the "last line of defense" for subnet-level blocking (e.g., block an abusive IP across all instances in subnet). Security groups are the primary per-instance firewall. For most architectures, you configure security groups carefully and leave NACLs at default (allow all).

---

## 2. S3 Deep Dive

### Storage Classes

| Class | Use Case | Retrieval | Cost/GB/month |
|---|---|---|---|
| S3 Standard | Frequently accessed | Immediate | $0.023 |
| S3 Standard-IA | Infrequent, but needed fast | Immediate | $0.0125 |
| S3 One Zone-IA | Non-critical, infrequent | Immediate | $0.01 (one AZ) |
| S3 Glacier Instant | Archives with ms retrieval | Immediate | $0.004 |
| S3 Glacier Flexible | Archives, minutes–hours ok | 1 min to 12 hrs | $0.0036 |
| S3 Glacier Deep Archive | Long-term, 12-48hr retrieval | 12–48 hours | $0.00099 |

**Lifecycle Policy Example:**
```json
{
  "Rules": [{
    "Status": "Enabled",
    "Transitions": [
      {"Days": 30, "StorageClass": "STANDARD_IA"},
      {"Days": 90, "StorageClass": "GLACIER"},
      {"Days": 365, "StorageClass": "DEEP_ARCHIVE"}
    ],
    "Expiration": {"Days": 2555}
  }]
}
```

### Pre-Signed URLs — The Interview Favorite

**Problem:** Your users upload 10MB profile photos. Naive approach: client → your server → S3. Problems: your server is the bottleneck, you're paying egress costs, and it adds latency.

**Solution: Pre-signed URLs**

```
Client                   Your Server              S3
  │                           │                    │
  │── POST /upload-url ───────►│                    │
  │   {filename: "photo.jpg"} │                    │
  │                           │── generate ────────►│
  │                           │   pre-signed URL    │
  │◄── {uploadUrl: "https://s3.../...?X-Amz-Signature=..."} │
  │                           │                    │
  │── PUT photo.jpg ──────────────────────────────►│
  │   (directly to S3)        │                    │
  │◄── 200 OK ────────────────────────────────────│
  │                           │                    │
  │── POST /confirm-upload ──►│                    │
  │   {s3Key: "users/photo.jpg"} │                │
```

```java
@Service
public class S3PresignedUrlService {

    private final S3Presigner presigner;
    private final String bucket = "my-uploads-bucket";

    public PresignedUploadResponse generateUploadUrl(String userId, String filename) {
        String s3Key = "uploads/" + userId + "/" + UUID.randomUUID() + "/" + filename;

        PutObjectPresignRequest presignRequest = PutObjectPresignRequest.builder()
            .signatureDuration(Duration.ofMinutes(15))  // URL valid for 15 minutes
            .putObjectRequest(PutObjectRequest.builder()
                .bucket(bucket)
                .key(s3Key)
                .contentType(detectContentType(filename))
                .build())
            .build();

        PresignedPutObjectRequest presignedRequest = presigner.presignPutObject(presignRequest);

        return new PresignedUploadResponse(
            presignedRequest.url().toString(),
            s3Key,
            Instant.now().plus(Duration.ofMinutes(15))
        );
    }

    public String generateDownloadUrl(String s3Key) {
        GetObjectPresignRequest presignRequest = GetObjectPresignRequest.builder()
            .signatureDuration(Duration.ofHours(1))
            .getObjectRequest(GetObjectRequest.builder()
                .bucket(bucket)
                .key(s3Key)
                .build())
            .build();
        return presigner.presignGetObject(presignRequest).url().toString();
    }
}
```

**Security rule:** Never expose your AWS credentials to the client. The pre-signed URL is cryptographically signed by your server using IAM credentials — it grants temporary, scoped access to one specific S3 operation.

### S3 Event Notifications

```
S3 object uploaded
       ↓
S3 Event Notification
       ↓
  ┌────┴──────────────────────┐
  │  SNS Topic (fan-out)      │
  └────┬──────────────────────┘
       ├──→ SQS Queue → Lambda (generate thumbnail)
       ├──→ SQS Queue → Lambda (virus scan)
       └──→ SQS Queue → Lambda (update database)
```

### Consistency Model (Post-November 2020)

S3 now offers **strong read-after-write consistency** for all operations:
- PUT followed immediately by GET returns the new object
- DELETE followed by GET returns 404 (not stale data)
- LIST after PUT includes the new object

> [!NOTE]
> Before November 2020, S3 had eventual consistency for overwrites and deletes. Code written before 2020 may have added artificial delays or retry logic for S3 reads — this is now unnecessary.

---

## 3. ECS Deep Dive

### Core Concepts

```
ECS Cluster
   └── Service (desired_count=3, ALB integration)
         └── Task Definition (Docker spec)
               ├── Container: app-server (image, cpu, memory, ports, env vars)
               ├── Container: log-router (Firelens sidecar)
               └── Container: metrics-exporter (CloudWatch agent)

Task = one instance of a Task Definition = one or more containers running together
Service = manages desired task count, handles failures, integrates with ALB
```

**Launch Types:**

| Feature | EC2 Launch Type | Fargate (Serverless) |
|---|---|---|
| Server management | You manage EC2 instances | AWS manages underlying infra |
| Cost | Pay for full EC2 instance | Pay per vCPU/memory used |
| Density | Pack multiple tasks per instance | One task = one isolated environment |
| Startup time | Fast (pre-warmed instances) | 30-60s cold start |
| Customization | Full OS access, GPU support | Limited (no privileged containers) |
| Best for | High-throughput, cost-optimized | Variable load, ops simplicity |

### Rolling vs Blue/Green Deployments

```
Rolling Deployment:
  Current:  [v1, v1, v1, v1]
  Step 1:   [v2, v1, v1, v1]   ← replace one at a time
  Step 2:   [v2, v2, v1, v1]
  ...
  Final:    [v2, v2, v2, v2]

Risk: during deployment, v1 and v2 serve traffic simultaneously
      → schema changes must be backward compatible

Blue/Green (CodeDeploy):
  Blue:  [v1, v1, v1, v1]  ← 100% traffic
  Green: [v2, v2, v2, v2]  ← 0% traffic (new)
  Test green via test listener
  Shift traffic: 10% → 50% → 100% (or instant)
  Blue stays alive for rollback window
  Terminate blue after validation period
```

### ECS vs EKS Decision

| Factor | ECS | EKS |
|---|---|---|
| Operational complexity | Low (AWS-managed control plane) | Higher (K8s learning curve) |
| AWS integration | Native (IAM roles, ALB, CloudWatch) | Via add-ons and plugins |
| Multi-cloud / portability | AWS-only | Kubernetes everywhere |
| Ecosystem | Smaller | Massive (Helm, operators, CNCF) |
| Custom scheduling | Limited | Extremely flexible |
| Team K8s expertise | Not required | Required |
| Use case | AWS-only shops, simpler workloads | Complex orchestration, multi-cloud |

> [!TIP]
> **Battle-tested interview insight:** "Use EKS for everything" is wrong. If your team is 5 engineers deploying a few services that only run on AWS, ECS + Fargate is operationally far simpler. EKS is justified when you need advanced scheduling, custom operators, or multi-cloud portability. The K8s control plane cost ($0.10/hr per cluster) and operational burden are real.

---

## 4. RDS — High Availability and Scaling

### Multi-AZ vs Read Replicas

| Feature | Multi-AZ | Read Replica |
|---|---|---|
| Purpose | **High Availability** (automatic failover) | **Read Scaling** (distribute read load) |
| Replication | Synchronous (0 data loss) | Asynchronous (small lag) |
| Standby visible? | No — standby not addressable | Yes — has its own endpoint |
| Automatic failover | Yes (~1-2 min) | No (manual promote) |
| Can serve reads? | No (standby is passive) | Yes — this is the point |
| Cross-region? | No (same region, different AZ) | Yes (cross-region replicas) |
| Typical use | Production primary DB | Reporting, analytics, read-heavy APIs |

```
Multi-AZ:
  Primary DB ──── synchronous replication ──→ Standby DB
  (writes go here)                            (passive, same data)
  
  Failover trigger: primary fails → DNS update → standby becomes primary
  Your app: same endpoint, ~1-2 min downtime during failover

Read Replicas:
  Primary DB ──── async replication ──→ Replica 1 (read endpoint)
                                   ──→ Replica 2 (read endpoint)
                                   ──→ Replica 3 (read endpoint)
  
  Replication lag: typically <1 second, but can grow under heavy write load
  Your app: send reads to replica endpoint, writes to primary endpoint
```

### Aurora Advantages

```
Aurora vs RDS PostgreSQL:
  Storage:       6 copies across 3 AZs (2 copies per AZ) — vs RDS 2 copies
  Replicas:      Up to 15 read replicas vs 5 for RDS
  Failover:      <30 seconds vs ~1-2 minutes for RDS Multi-AZ
  Storage scale: Auto-grows in 10GB increments, up to 128TB
  Cost:          ~20% more than equivalent RDS — usually worth it for production
```

---

## 5. ElastiCache — Redis vs Memcached

| Feature | Redis | Memcached |
|---|---|---|
| Data structures | Strings, Hashes, Lists, Sets, Sorted Sets, Streams | Strings only |
| Persistence | RDB snapshots + AOF log | None (pure cache) |
| Pub/Sub | Yes (built-in) | No |
| Lua scripting | Yes (atomic operations) | No |
| Clustering | Cluster mode (sharding) OR replication | Multi-threaded, horizontal sharding |
| Replication | Yes (primary + replicas) | No |
| Transactions | MULTI/EXEC | No |
| Memory efficiency | Higher overhead (metadata) | Slightly more efficient for plain strings |
| Multi-threading | Single-threaded commands | Multi-threaded |
| Best for | Sessions, rate limiting, leaderboards, pub/sub, task queues | Simple key-value cache where persistence not needed |

### Redis Cluster Modes

```
Cluster Mode DISABLED (replication group):
  [Primary] ──replicate──→ [Replica 1]
                      ──→ [Replica 2]
  Single shard, replicated
  Failover: automatic (replica promoted)
  Use: HA without sharding, moderate data size

Cluster Mode ENABLED (sharding):
  Shard 1: [Primary 1] + [Replica 1a] → handles hash slots 0-5461
  Shard 2: [Primary 2] + [Replica 2a] → handles hash slots 5462-10922
  Shard 3: [Primary 3] + [Replica 3a] → handles hash slots 10923-16383
  
  Use: data > single node capacity, extreme throughput
  Caveat: multi-key operations (MGET, pipelines) must use same shard (hash tags: {prefix})
```

---

## 6. SQS and SNS

### SQS Standard vs FIFO

| Feature | Standard Queue | FIFO Queue |
|---|---|---|
| Ordering | Best-effort (not guaranteed) | Strict FIFO (within message group) |
| Delivery | At-least-once (occasional duplicates) | Exactly-once (deduplication) |
| Throughput | Nearly unlimited | 300 msg/sec (3000 with batching) |
| Deduplication | Not built-in | Built-in (5-min dedup window) |
| Use case | High-throughput, order doesn't matter | Financial transactions, order processing |

### SQS Key Concepts

```
Visibility Timeout:
  Message received by consumer → invisible to other consumers for N seconds
  Consumer processes successfully → delete message
  Consumer fails/crashes → timeout expires → message reappears for retry
  
  Set visibility timeout > longest processing time
  Max: 12 hours

Dead Letter Queue (DLQ):
  After maxReceiveCount failures → message moved to DLQ
  DLQ = separate SQS queue for failed messages
  Alert on DLQ depth → investigate processing failures

Long Polling:
  ReceiveMessage with WaitTimeSeconds=20 → waits up to 20s for message
  Reduces empty receives (cost) and improves latency vs short polling
```

### SNS Fan-Out Pattern

```
Event: "New Order Created"
          │
    ┌─────▼──────┐
    │  SNS Topic │
    └─────┬──────┘
          │
    ┌─────┼──────────────────────────────┐
    │     │                              │
    ▼     ▼                              ▼
SQS A  SQS B                         SQS C
(inventory  (notification             (analytics
 service)    service)                  service)

One message published → all three services receive it independently
Each SQS queue can scale and process independently
Producers don't know about consumers (decoupled)
```

---

## 7. VPC Fundamentals

```
VPC: 10.0.0.0/16
  │
  ├── Public Subnet: 10.0.1.0/24 (AZ-1a)
  │     ├── Route: 0.0.0.0/0 → Internet Gateway
  │     └── Resources: Load Balancers, Bastion hosts, NAT Gateway
  │
  ├── Private Subnet: 10.0.2.0/24 (AZ-1a)
  │     ├── Route: 0.0.0.0/0 → NAT Gateway (in public subnet)
  │     └── Resources: App servers, DB servers
  │
  └── Private Subnet: 10.0.3.0/24 (AZ-1b) [for Multi-AZ]
        ├── Route: 0.0.0.0/0 → NAT Gateway
        └── Resources: RDS standby, ECS tasks
```

**Internet Gateway:** Allows resources in public subnets to have bidirectional internet access.

**NAT Gateway:** Allows resources in private subnets to initiate outbound internet connections (e.g., download packages, call external APIs) but blocks inbound connections from the internet.

```
NAT Gateway behavior:
  Private EC2 → NAT GW → Internet: ALLOWED (outbound initiated by EC2)
  Internet → Private EC2 via NAT GW: BLOCKED (no inbound path)

Cost trap: NAT Gateway costs $0.045/hr + $0.045/GB
  For ECS tasks pulling images from ECR: use VPC Endpoints to avoid NAT GW cost
```

---

## 8. AWS Interview Questions

**Q1: Your ECS service has 10 tasks running. CPU spikes and auto-scaling launches 5 more tasks. But they fail health checks. How do you diagnose?**

Check in this order: (1) ECS task logs in CloudWatch — look for startup errors. (2) Task definition: are env vars (DB connection strings, secrets) properly configured? (3) ALB target group health check: is the check hitting the right path and port? (4) Security groups: do new tasks have inbound access on the health check port? (5) IAM task role: does the task have permissions to access required services (Secrets Manager, SSM)? The most common cause is missing environment variables or a health check endpoint that requires initialization time — set a `healthCheckGracePeriodSeconds` to give app time to start.

**Q2: Why would you use a pre-signed URL instead of a public S3 bucket for user uploads?**

Never make upload buckets public. Public buckets allow anyone to upload arbitrary content (malware, CSAM, massive files) — costing you storage and creating liability. Pre-signed URLs: (1) are temporary (expire in minutes), (2) are scoped to one specific object key and operation (PUT only), (3) authenticate via your IAM credentials without exposing them, (4) can enforce content-type and size limits via bucket policies. Your server controls who gets a pre-signed URL (authenticated users only) without handling the binary stream.

**Q3: RDS Multi-AZ failover takes 1-2 minutes. How do you reduce application downtime during failover?**

DNS-based failover means DNS TTL matters. Solutions: (1) Configure DNS TTL to 5-10 seconds (AWS RDS endpoints already have short TTL, but your app's JVM may cache DNS). For Java: set `sun.net.inetaddr.ttl=5` JVM property. (2) Connection pool retry: configure HikariCP with `connectionTimeout`, `maxLifetime`, and `keepaliveTime` so it reattempts connections on failure. (3) Circuit breaker (Resilience4j): trips on DB failures, returns cached data or degrades gracefully. (4) Use Aurora: failover <30 seconds vs ~2 minutes for RDS.

**Q4: Your S3 bucket bill is unexpectedly high. How do you investigate and reduce it?**

Enable S3 Storage Lens and Cost Explorer breakdown by API operation: (1) List requests are expensive — check if applications are calling LIST in loops. (2) GET requests on large objects from cross-region — add CloudFront CDN in front. (3) Objects stuck in Standard tier that should be in IA/Glacier — implement lifecycle policies. (4) Incomplete multipart uploads accumulating — add a lifecycle rule to abort incomplete uploads after 7 days. (5) Cross-region replication data transfer costs — evaluate if replication is necessary.

**Q5: When would you choose ECS Fargate over EC2 launch type?**

Fargate is right when: workloads are variable or spiky (pay only for actual CPU/memory used), your team has no interest in managing EC2 patching/scaling, you're running small services where EC2 reservation overhead would waste money. EC2 is right when: you have consistent high-throughput workloads where reserved instances provide significant savings (up to 60%), you need GPU instances, you need access to host-level networking (host mode), or you're packing many small tasks onto large instances for cost efficiency. Rule of thumb: start with Fargate for simplicity, switch to EC2 when bills exceed Fargate premium.

---

## 9. Revision Cheatsheet

```
EC2 INSTANCE FAMILIES:
  M = general purpose, C = compute, R = memory, I = storage, T = burstable
  T-series trap: CPU credits deplete under sustained load → throttled to baseline%

AUTO SCALING:
  Target tracking: simplest (maintain CPU/latency at target)
  Step: react to CloudWatch alarms with defined add/remove steps
  Scheduled: predictable patterns (business hours)

PLACEMENT GROUPS:
  Cluster: low latency, same AZ (Kafka nodes, HPC)
  Spread: max isolation (critical primary replicas)
  Partition: rack-aware (Cassandra, Hadoop)

SECURITY GROUP vs NACL:
  SG: instance level, stateful (return traffic free), allow-only
  NACL: subnet level, stateless (must allow return traffic), allow+deny

S3 PRE-SIGNED URL:
  Server generates → client uploads directly → no server bandwidth
  Expires in minutes, scoped to one key + operation
  Never expose credentials to client

S3 STORAGE CLASSES:
  Standard > Standard-IA > One Zone-IA > Glacier Instant > Glacier Flexible > Deep Archive
  Cost: $0.023 → $0.00099/GB/month (100× difference)
  Use lifecycle policies to auto-transition

S3 CONSISTENCY: Strong (since Nov 2020) — no eventual consistency workarounds needed

ECS:
  Fargate: serverless, variable load, ops simplicity
  EC2: consistent load, reserved instances, GPU, cost optimized
  Rolling: both versions live simultaneously → require backward-compat schemas
  Blue/Green: full parallel deploy → instant rollback capability

RDS MULTI-AZ vs READ REPLICA:
  Multi-AZ: HA, synchronous, standby not readable, auto-failover
  Read Replica: scale reads, async (lag), readable, manual promote

AURORA: 6-copy replication, 15 replicas, <30s failover, auto-grows to 128TB

REDIS vs MEMCACHED:
  Redis: data structures, persistence, pub/sub → use Redis almost always
  Memcached: simple KV, multi-threaded → only if Redis overhead matters

SQS:
  Visibility timeout: set > max processing time
  DLQ: alert on depth > 0
  FIFO: ordering + exactly-once, 300 msg/sec limit

VPC:
  Public subnet: route to Internet Gateway
  Private subnet: route to NAT Gateway (outbound only)
  Security group: stateful (no return rule needed)
  NACL: stateless (must allow ephemeral ports outbound)
```
