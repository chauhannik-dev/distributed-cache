# Functional Requirements

## Cache API

FR-01: Support `GET`, `SET`, `DELETE`, and `EXISTS` by key.

FR-02: `SET` accepts a value and optional TTL; an expired entry behaves as absent.

FR-03: `GET` distinguishes hit, miss, expired entry, and operational error.

FR-04: `DELETE` is idempotent.

FR-05: Requests have bounded context-aware timeouts.

## Storage

FR-06: Storage is safe for concurrent readers and writers.

FR-07: A configurable memory/key limit triggers LRU eviction.

FR-08: Expiration is enforced on access and by background cleanup; cleanup shutdown is graceful.

## Distribution

FR-09: A cluster has node IDs, addresses, state, and membership version.

FR-10: Virtual-node consistent hashing selects a primary and ordered replicas.

FR-11: Nodes can join and leave; ownership changes are observable as rebalancing events.

FR-12: A request sent to a non-owner is forwarded or rejected according to the configured routing mode; the initial implementation will use router-side forwarding.

## Reliability

FR-13: Nodes exchange health information using periodic heartbeats and mark peers unhealthy after configurable missed probes.

FR-14: Writes replicate to the configured replica set and expose an explicit acknowledgement policy.

FR-15: Reads can fall back to a healthy replica when the primary is unavailable.

FR-16: Recovery and membership changes do not silently claim stronger consistency than implemented.

## Operations and observability

FR-17: Expose health, readiness, and metrics endpoints.

FR-18: Record cache outcomes, request latency, evictions, memory/key counts, health, replication lag, rebalance activity, errors, and timeouts.

FR-19: Emit structured logs with request, node, key-hash, peer, and error context where applicable.
