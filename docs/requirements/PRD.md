# Product Requirements Document

## 1. Product summary

distributed-cache is a horizontally scalable cache for frequently read, recomputable data. Clients interact with a cluster through a stable HTTP API. Keys are routed to owners using consistent hashing; replicated copies improve availability when a node fails. The system is intentionally not a database: data is disposable, durability is out of scope, and misses are expected.

## 2. Problem

Application teams need low-latency shared caching without hiding the core distributed-systems mechanisms behind an external cache product. distributed-cache provides a small, inspectable implementation for learning and experimentation, with measurable behavior under concurrency, scaling, and failure.

## 3. Users and use cases

- Application developers caching expensive reads.
- Platform engineers studying routing, replication, and failure detection.
- Operators diagnosing hit rate, memory pressure, node health, and rebalance activity.

Primary use cases: set a value with an optional TTL, retrieve it, test existence, delete it, add/remove nodes, observe cluster health, and recover from a node failure.

## 4. Product principles

1. A cache miss is a normal result, not an exceptional error.
2. The simplest correct design wins over maximum feature count.
3. Every distributed guarantee is stated precisely and tested under failure.
4. Documentation describes only implemented behavior.

## 5. Success criteria

- A single node provides thread-safe GET, SET, DELETE, EXISTS, TTL, and bounded LRU storage.
- A multi-node cluster routes requests deterministically and exposes membership/health state.
- Replication and failure behavior are observable and covered by failure tests.
- Benchmarks state workload, hardware, software version, and measured results.
- `go test ./...`, `go vet ./...`, and race-enabled tests are part of the normal development loop.

## 6. Risks

The primary risks are unclear consistency semantics, split-brain membership, replication behavior during partitions, and misleading performance claims. These are handled through explicit ADRs, a narrow initial consistency model, timeouts, metrics, and failure injection.
