# Scope

## MVP scope

- One Go process that can run as a cache node.
- In-memory byte values, concurrent storage, TTL, bounded LRU.
- HTTP API and health/metrics endpoints.
- Explicit cluster membership supplied by configuration.
- Virtual-node consistent hashing and router-side forwarding.
- Unit tests, integration tests, benchmarks, race checks, and structured logging.

## First distributed milestone scope

- Three-node local cluster.
- Heartbeat-based health state.
- Replication factor two with primary plus one replica.
- Read fallback and documented write acknowledgement behavior.
- Basic join/leave rebalance reporting; full streaming migration follows later.

## Out of scope initially

- Persistence, snapshots, write-ahead logs, or database semantics.
- Redis as the storage engine.
- Kubernetes, service meshes, Kafka, and external consensus systems.
- Automatic global discovery, consensus-backed membership, and multi-region placement.
- Transactions, multi-key operations, CAS, pub/sub, scripting, compression, and encryption.
- Perfect hot-key mitigation, automatic capacity-aware placement, and zero-downtime migration guarantees.
- Production-grade security, multi-tenancy, and billing controls.
