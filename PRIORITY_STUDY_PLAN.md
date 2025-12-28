# Priority Study Plan - Database Mastery for Large Teams

## Philosophy

In large teams, you need:
- **Depth in 3-4 core databases** (you'll use these daily)
- **Breadth across categories** (understand trade-offs for architecture decisions)
- **Strong operational skills** (production issues don't wait)
- **Distributed systems intuition** (everything is distributed now)

---

## Tier 1: MUST KNOW (Week 1-2)

These are non-negotiable. You'll encounter them in almost every company.

### Databases

| Priority | Database | Why |
|----------|----------|-----|
| 1 | **PostgreSQL** | Industry default. Replaces MySQL in most new projects. Extensions make it a Swiss Army knife (pgvector, TimescaleDB, PostGIS). Every team uses it. |
| 2 | **Redis** | Caching, sessions, rate limiting, pub/sub, queues. Present in 90%+ of production stacks. Simple but powerful. |
| 3 | **Kafka** | Event-driven architecture is the norm. Decouples services. Every large team has Kafka or is moving to it. |
| 4 | **Elasticsearch/OpenSearch** | Logs (ELK stack), search, observability. You'll debug production using this daily. |

### Distributed Concepts

| Priority | Concept | Why |
|----------|---------|-----|
| 1 | **CAP Theorem** | Foundation. Explains why databases make different trade-offs. Asked in every system design interview. |
| 2 | **Replication (Master-Slave)** | Most common pattern. Read replicas, failover, lag issues. |
| 3 | **Eventual vs Strong Consistency** | Critical for understanding distributed behavior. Affects how you write code. |

### Operations

| Priority | Skill | Why |
|----------|-------|-----|
| 1 | **Monitor** | Can't fix what you can't see. Grafana + Prometheus is everywhere. |
| 2 | **Connect** | Connection pooling (PgBouncer, ProxySQL). #1 cause of production issues in large teams. |
| 3 | **Backup/Restore** | When things break, this saves the company. Test restores regularly. |

---

## Tier 2: HIGH VALUE (Week 3-4)

Differentiates you. Required for senior roles.

### Databases

| Priority | Database | Why |
|----------|----------|-----|
| 5 | **etcd** | Kubernetes uses it. Understanding etcd = understanding K8s internals. Raft consensus in action. |
| 6 | **Prometheus + VictoriaMetrics** | Metrics storage. DevOps/SRE essential. VictoriaMetrics is gaining ground (more efficient). |
| 7 | **Qdrant or Milvus** | AI is everywhere. Vector search for RAG, recommendations, semantic search. Qdrant is simpler, Milvus scales better. |
| 8 | **ClickHouse** | Analytics. Replacing traditional data warehouses. Incredibly fast for OLAP. |

### Distributed Concepts

| Priority | Concept | Why |
|----------|---------|-----|
| 4 | **Sharding / Partitioning** | How to scale writes. Hash vs range. Resharding nightmares. |
| 5 | **Raft Consensus** | etcd, CockroachDB, Consul use it. Understandable unlike Paxos. Leader election, log replication. |
| 6 | **Quorum (R + W > N)** | Tunable consistency. Cassandra, DynamoDB patterns. |

### Operations

| Priority | Skill | Why |
|----------|-------|-----|
| 4 | **Configure/Tune** | Memory, connections, WAL settings. Bad config = outages. |
| 5 | **Secure** | TLS, auth, network policies. Security incidents are career-ending. |
| 6 | **Scale** | Vertical first, then horizontal. Read replicas. When to shard. |

---

## Tier 3: IMPORTANT (Week 5-6)

Valuable for specific domains. Pick based on your focus.

### Databases

| Priority | Database | Focus Area | Why |
|----------|----------|------------|-----|
| 9 | **MongoDB** | General | Still widely used. Document model understanding helps even if you prefer PostgreSQL. |
| 10 | **Neo4j** | AI/Knowledge | Knowledge graphs, RAG enhancement, fraud detection. GraphRAG is trending. |
| 11 | **CockroachDB/YugabyteDB** | Scale | Distributed SQL. When PostgreSQL isn't enough. Global deployments. |
| 12 | **MinIO** | DevOps | S3-compatible. ML model storage, artifacts, backups. Self-hosted alternative. |
| 13 | **Redpanda** | DevOps | Kafka-compatible, no JVM. Simpler operations. Growing adoption. |

### Distributed Concepts

| Priority | Concept | Why |
|----------|---------|-----|
| 7 | **Saga Pattern** | Distributed transactions without 2PC. Microservices essential. |
| 8 | **Outbox Pattern** | Reliable event publishing. Solves dual-write problem. |
| 9 | **Read-your-writes Consistency** | User experience. "I just saved, why can't I see it?" |

### Operations

| Priority | Skill | Why |
|----------|-------|-----|
| 7 | **HA/DR** | High availability setups. Failover testing. RTO/RPO planning. |
| 8 | **Upgrade** | Zero-downtime upgrades. Blue-green. Rolling updates. |
| 9 | **Restore (PITR)** | Point-in-time recovery. WAL archiving. Disaster scenarios. |

---

## Tier 4: GOOD TO KNOW (Week 7+)

Specialized. Learn when needed.

### Databases

| Database | When to Learn |
|----------|---------------|
| Cassandra/ScyllaDB | High write throughput needs, time-series at scale |
| TimescaleDB | IoT, metrics (if not using Prometheus) |
| DuckDB | Local analytics, data engineering |
| SurrealDB | Greenfield projects wanting multi-model |
| RabbitMQ | Legacy systems, complex routing needs |
| Memcached | Simple caching (Redis usually preferred) |
| Ceph | Large-scale storage infrastructure |

### Distributed Concepts

| Concept | When to Learn |
|---------|---------------|
| 2PC | Database internals, transaction coordination |
| PBFT | Blockchain, Byzantine fault tolerance |
| Paxos | Academic understanding, historical context |
| CRDTs | Real-time collaboration, offline-first apps |

---

## Study Approach for Large Teams

### Week 1-2: Foundation Sprint

```
Day 1-3: PostgreSQL Deep Dive
├── Install (Docker + native)
├── Core operations (CRUD, indexes, EXPLAIN ANALYZE)
├── Replication setup (streaming replication)
├── Backup (pg_dump, pg_basebackup, WAL archiving)
├── Connection pooling (PgBouncer)
└── Monitoring (pg_stat_statements, pgBadger)

Day 4-5: Redis Essentials
├── Data structures (strings, hashes, lists, sets, sorted sets)
├── Pub/Sub and Streams
├── Persistence (RDB vs AOF)
├── Cluster mode basics
└── Common patterns (caching, rate limiting, distributed locks)

Day 6-7: Kafka Fundamentals
├── Concepts (topics, partitions, consumer groups, offsets)
├── Producer/Consumer basics
├── Retention and compaction
├── Monitoring (lag, throughput)
└── Common patterns (event sourcing, CDC)

Day 8-10: Elasticsearch/OpenSearch
├── Indexing and mappings
├── Query DSL basics
├── Aggregations
├── Index lifecycle management
└── ELK stack integration
```

### Week 3-4: Distributed Systems + DevOps DBs

```
Day 11-12: CAP + Consistency Deep Dive
├── CAP theorem with real examples
├── CP systems (etcd, PostgreSQL with sync replication)
├── AP systems (Cassandra, DynamoDB)
└── Consistency levels in practice

Day 13-14: etcd + Raft
├── etcd operations (get, put, watch, lease)
├── Raft consensus visualization
├── Kubernetes integration understanding
└── Backup and disaster recovery

Day 15-17: Observability Stack
├── Prometheus (PromQL, recording rules, alerting)
├── VictoriaMetrics (as Prometheus alternative)
├── Grafana dashboards
└── Metrics for databases (connection pools, query latency, replication lag)

Day 18-20: Vector Databases
├── Embedding basics (what vectors represent)
├── Similarity search (cosine, euclidean)
├── pgvector (easiest start, PostgreSQL integration)
├── Qdrant (production vector DB)
└── RAG pipeline integration
```

### Week 5-6: Advanced Operations

```
Day 21-23: Production Hardening
├── Security (TLS, auth, network isolation)
├── Performance tuning (query optimization, index strategies)
├── Capacity planning
└── Runbook creation

Day 24-26: Analytics
├── ClickHouse setup
├── OLAP vs OLTP understanding
├── Materialized views
└── When to use what

Day 27-30: Disaster Scenarios
├── Failover testing
├── Backup restoration drills
├── Incident response patterns
└── Post-mortem analysis
```

---

## Large Team Specific Skills

### What Large Teams Expect

| Skill | Why It Matters |
|-------|----------------|
| **Read existing configs** | You inherit systems, not build from scratch |
| **Interpret metrics** | Dashboards exist, you need to understand them |
| **Connection pooling** | #1 scaling issue in microservices |
| **Query optimization** | Slow queries affect everyone |
| **Incident response** | On-call rotations are common |
| **Documentation reading** | Official docs > Stack Overflow for production |

### Red Flags You Should Recognize

| Issue | Symptom | Database |
|-------|---------|----------|
| Connection exhaustion | "too many connections" | PostgreSQL, MySQL |
| Replication lag | Stale reads, "user can't see their data" | All replicated DBs |
| Memory pressure | OOM kills, swap usage | Redis, Elasticsearch |
| Disk I/O saturation | Slow queries across the board | All |
| Split brain | Data inconsistency after network partition | Clustered DBs |
| Consumer lag | Events processing behind | Kafka |

### Questions to Ask When Joining a Team

1. What databases are in production? What versions?
2. Where are the runbooks?
3. What's the backup/restore strategy? When was it last tested?
4. What monitoring exists? Where are the dashboards?
5. What's the on-call escalation path?
6. Are there known performance issues or tech debt?

---

## Certification Paths (Optional, but valuable)

| Certification | Value | Time |
|---------------|-------|------|
| AWS Database Specialty | High (cloud roles) | 2-3 months |
| CKA (Kubernetes) | High (includes etcd) | 1-2 months |
| Confluent Kafka | Medium-High | 1 month |
| MongoDB Developer | Medium | 2 weeks |
| Redis University | Low-Medium (free) | 1 week |

---

## Quick Reference: What to Use When

| Need | Primary Choice | Alternative |
|------|----------------|-------------|
| General OLTP | PostgreSQL | MySQL |
| Caching | Redis | Memcached |
| Full-text search | Elasticsearch | Meilisearch |
| Event streaming | Kafka | Redpanda |
| Metrics | Prometheus | VictoriaMetrics |
| Logs | Elasticsearch | Loki |
| Vector/AI | pgvector → Qdrant | Milvus |
| Analytics | ClickHouse | DuckDB (local) |
| Config/coordination | etcd | Consul |
| Object storage | MinIO | SeaweedFS |
| Graph | Neo4j | ArangoDB |
| Distributed SQL | CockroachDB | YugabyteDB |

---

## Progress Tracker

### Tier 1 (Must Know)
- [ ] PostgreSQL - Use | Operate
- [ ] Redis - Use | Operate
- [ ] Kafka - Use | Operate
- [ ] Elasticsearch - Use | Operate
- [ ] CAP Theorem
- [ ] Replication
- [ ] Consistency Models
- [ ] Monitoring
- [ ] Connection Management
- [ ] Backup/Restore

### Tier 2 (High Value)
- [ ] etcd - Use | Operate
- [ ] Prometheus - Use | Operate
- [ ] Vector DB (Qdrant/pgvector) - Use
- [ ] ClickHouse - Use | Operate
- [ ] Sharding
- [ ] Raft Consensus
- [ ] Quorum
- [ ] Configuration/Tuning
- [ ] Security
- [ ] Scaling

### Tier 3 (Important)
- [ ] MongoDB
- [ ] Neo4j
- [ ] CockroachDB/YugabyteDB
- [ ] MinIO
- [ ] Saga Pattern
- [ ] Outbox Pattern
- [ ] HA/DR
- [ ] Upgrades
- [ ] PITR
