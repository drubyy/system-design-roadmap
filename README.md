# System Design & Engineering Roadmap

Lộ trình học kỹ thuật phần mềm, hệ thống phân tán, cloud và vận hành — được tổ chức theo thư mục có **đánh số thứ tự**.

> **Cách đọc:** Sắp xếp folder theo tên → đi từ trên xuống dưới. Số `01`, `02`, `03`... thể hiện thứ tự học trong cùng cấp cha.

## Tổng quan

```mermaid
flowchart TB
    subgraph P1["01 Foundations"]
        F1[01 CS Basics]
        F2[02 Networking]
        F3[03 OS]
        F4[04 Git]
        F5[05 Linux & Shell]
    end

    subgraph P2["02 Software Design"]
        S1[01 Design Patterns]
        S2[02 SOLID]
        S3[03 Clean Architecture]
        S4[04 DDD]
    end

    subgraph P3["03 Database"]
        D1[01 SQL]
        D2[02 NoSQL]
    end

    subgraph P4["04 System Design"]
        SD1[01-05 Scale / HA / LB / Cache / CDN]
        SD2[06 Performance]
        SD3[07 Case Studies]
    end

    subgraph P5["05 Distributed Systems"]
        DS1[01-04 Consistency / Consensus / Transactions / Fault Tolerance]
        DS2[05 Event-Driven]
        DS3[06 Microservices]
    end

    subgraph P6["06 Messaging & Integration"]
        M1[01 Message Queues]
        M2[02 Event Streaming]
        M3[03 API Design]
    end

    subgraph P7["07 Cloud & DevOps"]
        C1[01 AWS]
        C2[02 IaC]
        C3[03-04 CI/CD & Containers]
        C5[05 Config Mgmt]
        C6[06 Observability]
        C7[07-09 SRE / FinOps / Platform]
    end

    subgraph P8["08 Security"]
        SEC1[01-05 Auth / OWASP / Secrets / Architecture / Compliance]
    end

    subgraph P9["09 Testing & Quality"]
        T1[01-04 Unit / Strategy / E2E / Code Review]
    end

    subgraph P10["10 Engineering Practices"]
        E1[01-06 Communication / ADR / Mentoring / Alignment / Process / Roadmap]
    end

    P1 --> P2 --> P3 --> P4 --> P5 --> P6 --> P7 --> P8 --> P9 --> P10
```

## Sơ đồ cây thư mục

```
system-design-roadmap/
├── README.md
│
├── 01-foundations/
│   ├── 01-computer-science-basics/
│   ├── 02-networking/
│   ├── 03-operating-systems/
│   ├── 04-git-version-control/
│   └── 05-linux-shell/
│
├── 02-software-design/
│   ├── 01-design-patterns/
│   │   ├── 01-creational/
│   │   ├── 02-structural/
│   │   ├── 03-behavioral/
│   │   └── 04-architectural/
│   ├── 02-solid-principles/
│   ├── 03-clean-architecture/
│   └── 04-domain-driven-design/
│       ├── 01-strategic-design/
│       └── 02-tactical-design/
│
├── 03-database/
│   ├── 01-sql/
│   │   ├── 01-fundamentals/
│   │   ├── 02-data-modeling/
│   │   ├── 03-query-optimization/
│   │   ├── 04-indexing/
│   │   ├── 05-transactions-acid/
│   │   ├── 06-replication/
│   │   └── 07-sharding-partitioning/
│   └── 02-nosql/
│       ├── 01-document-db/
│       ├── 02-key-value/
│       ├── 03-wide-column/
│       ├── 04-graph-db/
│       └── 05-cap-theorem-tradeoffs/
│
├── 04-system-design/
│   ├── 01-scalability/
│   ├── 02-high-availability/
│   ├── 03-load-balancing/
│   ├── 04-caching/
│   ├── 05-cdn/
│   ├── 06-performance-engineering/
│   └── 07-case-studies/
│
├── 05-distributed-systems/
│   ├── 01-consistency-models/
│   ├── 02-consensus-algorithms/
│   ├── 03-distributed-transactions/
│   ├── 04-fault-tolerance/
│   ├── 05-event-driven-architecture/
│   └── 06-microservices/
│       ├── 01-service-communication/
│       ├── 02-saga-pattern/
│       └── 03-api-gateway/
│
├── 06-messaging-integration/
│   ├── 01-message-queues/
│   ├── 02-event-streaming/
│   └── 03-api-design/
│       ├── 01-rest/
│       ├── 02-grpc/
│       └── 03-graphql/
│
├── 07-cloud-devops/
│   ├── 01-aws/
│   │   ├── 01-compute/
│   │   ├── 02-storage/
│   │   ├── 03-networking/
│   │   └── 04-security-iam/
│   ├── 02-infrastructure-as-code/
│   │   └── 01-terraform/
│   ├── 03-cicd/
│   ├── 04-containers/
│   │   ├── 01-docker/
│   │   └── 02-kubernetes/
│   ├── 05-configuration-management/
│   │   └── 01-ansible/
│   ├── 06-observability/
│   │   ├── 01-logging/
│   │   ├── 02-metrics/
│   │   └── 03-tracing/
│   ├── 07-sre/
│   ├── 08-finops/
│   └── 09-platform-engineering/
│
├── 08-security/
│   ├── 01-authentication-authorization/
│   ├── 02-owasp-top-10/
│   ├── 03-secrets-management/
│   ├── 04-security-architecture/
│   └── 05-compliance-governance/
│
├── 09-testing-quality/
│   ├── 01-unit-integration-testing/
│   ├── 02-test-strategies/
│   ├── 03-e2e-performance-testing/
│   └── 04-code-review/
│
└── 10-engineering-practices/
    ├── 01-technical-communication/
    ├── 02-architecture-decision-records/
    ├── 03-mentoring-knowledge-sharing/
    ├── 04-stakeholder-alignment/
    ├── 05-team-processes/
    └── 06-technical-roadmapping/
```

## Danh mục theo thứ tự

| # | Thư mục | Nội dung |
|---|---------|----------|
| 01 | `01-foundations/` | CS basics, networking, OS, Git, Linux & shell |
| 02 | `02-software-design/` | Design patterns, SOLID, Clean Architecture, DDD |
| 03 | `03-database/` | SQL (modeling, query, index, transaction, replication) & NoSQL |
| 04 | `04-system-design/` | Scalability, HA, load balancing, caching, CDN, performance, case studies |
| 05 | `05-distributed-systems/` | Consistency, consensus, fault tolerance, microservices, event-driven |
| 06 | `06-messaging-integration/` | Message queues, event streaming, REST / gRPC / GraphQL |
| 07 | `07-cloud-devops/` | AWS, IaC, CI/CD, containers, Ansible, observability, SRE, FinOps, platform |
| 08 | `08-security/` | Auth, OWASP, secrets, security architecture, compliance |
| 09 | `09-testing-quality/` | Unit/integration, test strategy, E2E/performance testing, code review |
| 10 | `10-engineering-practices/` | Communication, ADR, mentoring, alignment, process, roadmapping |

## Quy ước đánh số

- **Cấp 1** (`01-` → `10-`): thứ tự học chính, đi tuần tự từ trên xuống.
- **Cấp 2** (`01-`, `02-`... trong mỗi folder cha): thứ tự trong phạm vi chủ đề đó.
- **Cấp 3+**: tiếp tục đánh số tương tự cho các mục con sâu hơn.

Ví dụ đường đi SQL:

```
03-database/ → 01-sql/ → 01-fundamentals/ → 02-data-modeling/ → ... → 07-sharding-partitioning/
```

## Cách sử dụng repo

Đi theo thứ tự folder từ trên xuống. Mỗi thư mục có `README.md` chứa danh sách câu hỏi.
