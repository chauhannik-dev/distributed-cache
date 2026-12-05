# ADR-002: LRU eviction

Status: Accepted for MVP

## Context

Memory must remain bounded and the first workload is expected to have temporal locality.

## Alternatives

No eviction; random eviction; LFU; LRU.

## Decision

Use LRU with explicit entry/byte limits. Expired entries are removed before eviction where practical.

## Consequences

The policy is understandable and testable, but a global lock may limit extreme throughput and scans can pollute the cache. Measurements will guide sharding or an alternative policy later.
