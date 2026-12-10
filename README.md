# Kanishka Abeygunawardena | Kavley

**Python Engineer | Backend & Data Systems | Cloud Platform Engineering**

[Professional Website](https://kavley.kanishka-abeyg.workers.dev/) |
[LinkedIn](https://www.linkedin.com/in/kanishka-python-data)

## About Me

I am a production-focused Python Engineer with professional experience
in backend systems, data processing, automation, production support,
CI/CD and engineering delivery.

My focus is building reliable, maintainable systems that solve real
operational and business problems.

I am extending my production engineering background into cloud-native
platforms, distributed systems, MLOps and applied AI infrastructure.

## Technical Capabilities

| Engineering Domain | Technologies & Capabilities |
|---|---|
| Software Engineering | Python, FastAPI, REST APIs, SQL |
| Data Engineering | PostgreSQL, data pipelines, Spark, data quality |
| Cloud Engineering | AWS ECS, Fargate, RDS, SQS, IAM |
| Platform Engineering | Docker, Kubernetes, Helm, Terraform |
| Reliability Engineering | Prometheus, OpenTelemetry, tracing, recovery |
| Software Delivery | Git, GitHub Actions, pytest, CI/CD, Linux |

## Featured Project

### Cloud-Native Operations Platform

An independently developed backend engineering platform for durable
background job processing, asynchronous execution and operational
reliability.

Built to demonstrate end-to-end ownership from application design
and database integrity to infrastructure, automated validation
and controlled cloud deployment.

```mermaid
flowchart TD
    Client[Client] --> API[FastAPI]
    API --> DB[(PostgreSQL)]
    DB <--> Worker[PostgreSQL Worker]
    DB --> Relay[Outbox Relay]
    Relay --> SQS[Amazon SQS]
    SQS --> Consumer[SQS Consumer]
    Consumer --> DB
```

### Verified Engineering Results

| Validation | Result |
|---|---|
| Local synthetic workload | 8,880 completed jobs |
| PostgreSQL local throughput | 13.34 jobs/sec |
| ElasticMQ local throughput | 15.01 jobs/sec |
| AWS Sydney validation | Successful synthetic job execution |
| Infrastructure cleanup | 46 managed resources removed |
| Automated CI | PostgreSQL and Terraform workflows passed |

Throughput figures are median results from controlled local ARM64
benchmarks with two workers and concurrency 16.

### Engineering Highlights

- Durable transactions and idempotent request processing
- Transactional outbox and asynchronous messaging
- Worker leases, retry handling and failure recovery
- Containerized services and Kubernetes orchestration
- Infrastructure automation with Terraform
- Private AWS infrastructure and database TLS verification
- Structured logging, metrics and distributed tracing
- Automated integration testing and release validation

**[Explore the complete project — Source code, architecture and engineering documentation](https://github.com/Kanishka-Abeygunawardena/cloud-native-operations-platform-portfolio)**

![Engineering validation summary](https://raw.githubusercontent.com/Kanishka-Abeygunawardena/cloud-native-operations-platform-portfolio/main/docs/assets/validation-summary.svg)

![AWS cloud validation](https://raw.githubusercontent.com/Kanishka-Abeygunawardena/cloud-native-operations-platform-portfolio/main/docs/assets/sydney-acceptance.svg)

Results are from controlled independent engineering demonstrations,
not commercial production workloads.

## Current Engineering Direction

- Cloud-native backend and distributed systems
- Data engineering and reliability platforms
- MLOps, ML Platform and AI Platform Engineering
- Applied AI systems and infrastructure

## Engineering Principles

**Reliability. Security. Maintainability. Reproducibility.**

I prioritize measurable engineering outcomes, practical architecture,
automated validation and responsible technology selection.

---

Personal engineering projects are independent of my employer's
proprietary systems, code and confidential data.
