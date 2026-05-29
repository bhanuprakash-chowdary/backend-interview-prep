# AWS & Docker — Cloud-Native Engineering

> Product companies at the 25-30 LPA tier don't just want developers who can write business logic. They want engineers who own the full stack: write the code, containerize it, deploy it, monitor it. AWS + Docker fluency is table stakes. This module levels up from "I've used it" to "I can design it and defend every tradeoff."

---

## Why This Module Matters in Interviews

Most candidates with AWS experience can answer surface-level questions:  
*"What is ECS?" → "It runs containers."*  
*"What is S3?" → "Object storage."*

Senior engineers get asked differently:

- "Your ECS service keeps getting OOM-killed. Walk me through your diagnosis."
- "You need to serve 10M users — do you put your app on EC2, ECS, or EKS? Why?"
- "Your pre-signed URL generation is a bottleneck. Redesign the flow."
- "Container A is consuming all CPU on a shared host and starving Container B. How do you prevent this?"

These questions test production intuition, not documentation recall. This module builds that intuition.

---

## Topics in This Module

| File | Topic | Depth |
|---|---|---|
| `01-aws-essentials.md` | EC2, S3, ECS, RDS, ElastiCache, SQS/SNS, VPC | Interview-depth with production tradeoffs |
| `02-docker-containers.md` | Container internals, Dockerfile, networking, Compose, security | Production patterns + interview Q&A |

---

## Your Baseline and What to Add

You already have:
- EC2 instance management (you've provisioned and operated these in production)
- S3 object storage (you've integrated uploads, likely pre-signed URLs)
- ECS service deployments (task definitions, services, rolling deploys)
- Docker containerization of Java applications

What interviewers at senior levels will probe beyond your baseline:

**EC2:** Do you understand T-series CPU credit depletion? Have you used placement groups? Can you explain why a Security Group is stateful but a NACL is stateless — and what that actually means for packet flow?

**S3:** Can you design a flow where browsers upload directly to S3 without proxying through your server? What are the consistency guarantees after November 2020?

**ECS:** ECS vs EKS — not just "EKS has more features" but the operational cost tradeoff. Blue/green vs rolling: when does each fail?

**Docker:** What actually happens when you run `docker run`? What is OverlayFS? Why does layer order in a Dockerfile matter for build performance?

---

## Level-Up Framing

Think of this module as building a mental model of the **infrastructure layer** of a production system. When you design a chat system, a payment service, or a ride-booking platform in a system design interview — you need to credibly specify the deployment topology, not just the application architecture.

The engineer who says:
> "We'd deploy this as an ECS Fargate service behind an ALB, with a Redis ElastiCache cluster for session state, RDS Multi-AZ for the primary DB with read replicas for reporting queries, and S3 with pre-signed URLs for media uploads"

...sounds like someone who has built real systems. That's the level this module targets.
