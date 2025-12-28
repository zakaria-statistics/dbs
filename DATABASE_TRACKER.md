# Database Exploration Project

## Overview

Two main objectives:
1. **Use** - Integrate databases into DevOps and AI projects
2. **Operate** - Deploy, configure, backup, upgrade, and manage databases

---

## Database Categories

### 1. SQL (Relational)

| Database   | Status | Use | Operate | Notes |
|------------|--------|-----|---------|-------|
| PostgreSQL | [ ]    | [ ] | [ ]     | Most versatile, extensions (pgvector, TimescaleDB) |
| MySQL      | [ ]    | [ ] | [ ]     | Widely adopted, good replication |
| MariaDB    | [ ]    | [ ] | [ ]     | MySQL fork, additional features |
| SQLite     | [ ]    | [ ] | [ ]     | Embedded, zero-config |
| DuckDB     | [ ]    | [ ] | [ ]     | Embedded OLAP, analytics |

### 2. Document

| Database   | Status | Use | Operate | Notes |
|------------|--------|-----|---------|-------|
| MongoDB    | [ ]    | [ ] | [ ]     | Popular, flexible schema |
| CouchDB    | [ ]    | [ ] | [ ]     | Multi-master replication |
| RavenDB    | [ ]    | [ ] | [ ]     | ACID, .NET ecosystem |

### 3. Key-Value

| Database   | Status | Use | Operate | Notes |
|------------|--------|-----|---------|-------|
| Redis      | [ ]    | [ ] | [ ]     | In-memory, caching, pub/sub |
| etcd       | [ ]    | [ ] | [ ]     | Distributed config, Kubernetes |
| Memcached  | [ ]    | [ ] | [ ]     | Simple caching |
| Valkey     | [ ]    | [ ] | [ ]     | Redis fork (Linux Foundation) |

### 4. Vector (AI/Embeddings)

| Database   | Status | Use | Operate | Notes |
|------------|--------|-----|---------|-------|
| Milvus     | [ ]    | [ ] | [ ]     | Scalable, production-ready |
| Qdrant     | [ ]    | [ ] | [ ]     | Rust-based, fast |
| Chroma     | [ ]    | [ ] | [ ]     | Simple, Python-native |
| Weaviate   | [ ]    | [ ] | [ ]     | GraphQL, modules |
| pgvector   | [ ]    | [ ] | [ ]     | PostgreSQL extension |
| Pinecone   | [ ]    | [ ] | [ ]     | Managed service only |

### 5. Column (Wide-Column / Columnar)

| Database   | Status | Use | Operate | Notes |
|------------|--------|-----|---------|-------|
| Cassandra  | [ ]    | [ ] | [ ]     | AP system, high write throughput |
| ScyllaDB   | [ ]    | [ ] | [ ]     | C++ Cassandra-compatible, faster |
| ClickHouse | [ ]    | [ ] | [ ]     | OLAP, analytics, fast aggregations |
| HBase      | [ ]    | [ ] | [ ]     | Hadoop ecosystem |

### 6. Graph

| Database   | Status | Use | Operate | Notes |
|------------|--------|-----|---------|-------|
| Neo4j      | [ ]    | [ ] | [ ]     | Most popular, Cypher query |
| ArangoDB   | [ ]    | [ ] | [ ]     | Multi-model (doc + graph + kv) |
| Dgraph     | [ ]    | [ ] | [ ]     | Distributed, GraphQL native |
| JanusGraph | [ ]    | [ ] | [ ]     | Scalable, pluggable backends |

### 7. Time-Series

| Database   | Status | Use | Operate | Notes |
|------------|--------|-----|---------|-------|
| InfluxDB   | [ ]    | [ ] | [ ]     | Purpose-built, Flux query |
| TimescaleDB| [ ]    | [ ] | [ ]     | PostgreSQL extension |
| Prometheus | [ ]    | [ ] | [ ]     | Monitoring, pull-based |
| VictoriaMetrics | [ ] | [ ] | [ ]   | Prometheus-compatible, efficient |
| QuestDB    | [ ]    | [ ] | [ ]     | High-performance, SQL |

### 8. Search Engines

| Database   | Status | Use | Operate | Notes |
|------------|--------|-----|---------|-------|
| Elasticsearch | [ ] | [ ] | [ ]     | Full-text, logs, analytics |
| OpenSearch | [ ]    | [ ] | [ ]     | Elasticsearch fork (AWS) |
| Meilisearch| [ ]    | [ ] | [ ]     | Fast, typo-tolerant |
| Typesense  | [ ]    | [ ] | [ ]     | Simple, fast |
| Solr       | [ ]    | [ ] | [ ]     | Apache, mature |

### 9. NewSQL (Distributed SQL)

| Database   | Status | Use | Operate | Notes |
|------------|--------|-----|---------|-------|
| CockroachDB| [ ]    | [ ] | [ ]     | PostgreSQL-compatible, survives failures |
| TiDB       | [ ]    | [ ] | [ ]     | MySQL-compatible, HTAP |
| YugabyteDB | [ ]    | [ ] | [ ]     | PostgreSQL-compatible |
| Vitess     | [ ]    | [ ] | [ ]     | MySQL sharding (YouTube scale) |

### 10. Multi-Model

| Database   | Status | Use | Operate | Notes |
|------------|--------|-----|---------|-------|
| SurrealDB  | [ ]    | [ ] | [ ]     | SQL-like, realtime, graph+doc+kv |
| ArangoDB   | [ ]    | [ ] | [ ]     | Doc + Graph + KV |
| FaunaDB    | [ ]    | [ ] | [ ]     | Serverless, ACID |
| Couchbase  | [ ]    | [ ] | [ ]     | Doc + KV + Search |

### 11. Embedded

| Database   | Status | Use | Operate | Notes |
|------------|--------|-----|---------|-------|
| SQLite     | [ ]    | [ ] | [ ]     | Relational, ubiquitous |
| DuckDB     | [ ]    | [ ] | [ ]     | Analytics, columnar |
| RocksDB    | [ ]    | [ ] | [ ]     | LSM-tree, used as storage engine |
| LevelDB    | [ ]    | [ ] | [ ]     | Google, simple KV |
| BadgerDB   | [ ]    | [ ] | [ ]     | Go-native, fast |

### 12. Object/Blob Storage

| Database   | Status | Use | Operate | Notes |
|------------|--------|-----|---------|-------|
| MinIO      | [ ]    | [ ] | [ ]     | S3-compatible, self-hosted |
| SeaweedFS  | [ ]    | [ ] | [ ]     | Distributed, fast |
| Ceph       | [ ]    | [ ] | [ ]     | Unified storage (block, object, file) |

### 13. Message Queues / Event Streaming

| Database   | Status | Use | Operate | Notes |
|------------|--------|-----|---------|-------|
| Kafka      | [ ]    | [ ] | [ ]     | High-throughput, durable log |
| RabbitMQ   | [ ]    | [ ] | [ ]     | Traditional MQ, AMQP |
| NATS       | [ ]    | [ ] | [ ]     | Lightweight, cloud-native |
| Pulsar     | [ ]    | [ ] | [ ]     | Multi-tenant, tiered storage |
| Redpanda   | [ ]    | [ ] | [ ]     | Kafka-compatible, no JVM |

---

## Distributed Systems Concepts

### CAP Theorem

| Concept | Status | Notes |
|---------|--------|-------|
| Consistency | [ ] | All nodes see same data at same time |
| Availability | [ ] | Every request gets a response |
| Partition Tolerance | [ ] | System works despite network failures |
| CP Systems | [ ] | etcd, Zookeeper, CockroachDB |
| AP Systems | [ ] | Cassandra, DynamoDB, CouchDB |

### Replication

| Concept | Status | Notes |
|---------|--------|-------|
| Master-Slave | [ ] | Single writer, multiple readers |
| Master-Master | [ ] | Multiple writers, conflict resolution |
| Quorum-based | [ ] | Majority agreement (R + W > N) |
| Synchronous | [ ] | Strong consistency, higher latency |
| Asynchronous | [ ] | Lower latency, potential data loss |
| Semi-synchronous | [ ] | Balance of both |

### Sharding / Partitioning

| Concept | Status | Notes |
|---------|--------|-------|
| Hash-based | [ ] | Consistent hashing, even distribution |
| Range-based | [ ] | Ordered data, range queries |
| Geographic | [ ] | Data locality, compliance |
| Directory-based | [ ] | Lookup service for partition mapping |
| Resharding | [ ] | Adding/removing nodes |

### Consensus Protocols

| Concept | Status | Notes |
|---------|--------|-------|
| Raft | [ ] | Understandable, etcd/Consul use it |
| Paxos | [ ] | Theoretical foundation, complex |
| ZAB | [ ] | Zookeeper Atomic Broadcast |
| PBFT | [ ] | Byzantine fault tolerance |

### Consistency Models

| Concept | Status | Notes |
|---------|--------|-------|
| Strong/Linearizable | [ ] | Real-time ordering guaranteed |
| Sequential | [ ] | Operations appear in program order |
| Causal | [ ] | Cause-effect relationships preserved |
| Eventual | [ ] | Converges given enough time |
| Read-your-writes | [ ] | See your own updates |

### Distributed Transactions

| Concept | Status | Notes |
|---------|--------|-------|
| 2PC (Two-Phase Commit) | [ ] | Prepare → Commit, blocking |
| 3PC | [ ] | Non-blocking variant |
| Saga Pattern | [ ] | Compensating transactions |
| TCC | [ ] | Try-Confirm-Cancel |
| Outbox Pattern | [ ] | Reliable event publishing |

---

## Use Cases Mapping

### DevOps

| Use Case | Recommended DBs |
|----------|-----------------|
| Configuration Management | etcd, Consul |
| Metrics & Monitoring | Prometheus, InfluxDB, VictoriaMetrics |
| Log Aggregation | Elasticsearch, Loki |
| CI/CD State | PostgreSQL, Redis |
| Secret Management | Vault (uses storage backends) |
| Container Registry | PostgreSQL, Redis |
| GitOps State | etcd (Kubernetes) |

### AI/ML Projects

| Use Case | Recommended DBs |
|----------|-----------------|
| Vector Search / RAG | Milvus, Qdrant, pgvector, Chroma |
| Feature Store | Redis, Feast (uses various backends) |
| Experiment Tracking | PostgreSQL, SQLite |
| Model Registry | PostgreSQL, MinIO |
| Training Data | DuckDB, ClickHouse, PostgreSQL |
| Real-time Inference | Redis, Memcached |
| Knowledge Graphs | Neo4j, ArangoDB |

### Analytics

| Use Case | Recommended DBs |
|----------|-----------------|
| OLAP Queries | ClickHouse, DuckDB, TimescaleDB |
| Data Warehouse | ClickHouse, PostgreSQL |
| Real-time Analytics | ClickHouse, Druid |
| Business Intelligence | PostgreSQL, ClickHouse |

---

## Operations Checklist

### Per-Database Operations

For each database we operate, cover:

- [ ] **Install** - Package, container, operator
- [ ] **Configure** - Settings, tuning, security
- [ ] **Connect** - Client libraries, connection pooling
- [ ] **Monitor** - Metrics, alerts, dashboards
- [ ] **Backup** - Strategy, automation, testing
- [ ] **Restore** - Procedures, point-in-time recovery
- [ ] **Upgrade** - Version upgrades, migrations
- [ ] **Scale** - Vertical, horizontal, read replicas
- [ ] **Secure** - Auth, encryption, network policies
- [ ] **HA/DR** - High availability, disaster recovery

---

## Progress Summary

| Category | Total | Explored | Use Ready | Operate Ready |
|----------|-------|----------|-----------|---------------|
| SQL | 5 | 0 | 0 | 0 |
| Document | 3 | 0 | 0 | 0 |
| Key-Value | 4 | 0 | 0 | 0 |
| Vector | 6 | 0 | 0 | 0 |
| Column | 4 | 0 | 0 | 0 |
| Graph | 4 | 0 | 0 | 0 |
| Time-Series | 5 | 0 | 0 | 0 |
| Search | 5 | 0 | 0 | 0 |
| NewSQL | 4 | 0 | 0 | 0 |
| Multi-Model | 4 | 0 | 0 | 0 |
| Embedded | 5 | 0 | 0 | 0 |
| Object/Blob | 3 | 0 | 0 | 0 |
| Message Queues | 5 | 0 | 0 | 0 |
| **Distributed Concepts** | 25 | 0 | - | - |

---

## Next Steps

1. [ ] Prioritize databases based on immediate project needs
2. [ ] Set up local development environment (Docker Compose)
3. [ ] Create deployment templates (Docker, Kubernetes, bare metal)
4. [ ] Build connection examples for each DB
5. [ ] Document operational runbooks
