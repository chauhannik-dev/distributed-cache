# ADR-003: RF=2 with eventual replica consistency

Status: Proposed for M3

## Context

The cache should remain useful during one node failure without introducing consensus or durable storage.

## Alternatives

No replication; synchronous quorum replication; asynchronous RF=2; strong leader-based replication.

## Decision

Start with primary plus one replica and an explicit configurable acknowledgement policy. Reads prefer primary, then healthy replica. Document stale reads and partition conflicts.

## Consequences

Failure tolerance improves, but writes may be acknowledged before every replica applies them and recovery requires reconciliation. Metrics must expose lag and fallback reads.
