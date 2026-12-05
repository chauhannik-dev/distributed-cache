# High-Level Design

## Architecture

```text
Client
  |
  v
HTTP API / Router -------------------- Metrics + Logs + Traces
  |                \                         |
  |                 \-- Membership/Health --+
  v
Hash ring -> primary + replica set
  |                 |
  v                 v
Local storage     Peer transport
(TTL + LRU)       (forward, replicate, health)
```

Each node owns a local store and can serve routed requests. In the initial cluster mode, the receiving node computes ownership from a membership snapshot and forwards to the primary when needed. The primary replicates writes to the next healthy replica. A later milestone may separate client routing from node responsibilities if measurements justify it.

## Responsibilities

- `api`: validate HTTP requests, map domain results to status codes, apply contexts.
- `cache`: GET/SET/DELETE/EXISTS semantics and stampede-coalescing boundary.
- `storage`: concurrent key/value state and byte accounting.
- `eviction`: LRU policy and eviction decisions.
- `ttl`: expiration timestamps and cleanup.
- `hashing`: ring, virtual nodes, owner and replica selection.
- `cluster`: membership snapshots, health transitions, join/leave, rebalance events.
- `replication`: write/read policies, acknowledgements, lag tracking, fallback.
- `transport`: peer HTTP protocol and timeouts.
- `observability`: metrics, slog fields, and tracing hooks.

## Consistency model

MVP semantics are per-key, eventual consistency across replicas. A successful write means the configured write acknowledgement policy was met, not that every replica is durable. Reads prefer the primary and may fall back to a healthy replica. Deletes are replicated tombstone-like operations in the protocol design to avoid stale resurrection; exact tombstone retention is a later implementation decision.

## Failure model

We handle crash-stop node failures, delayed/unavailable peer requests, and membership changes. Network partitions and split brain are detected and documented but are not solved with consensus in the MVP. Operators must understand that two isolated views can accept conflicting writes.
