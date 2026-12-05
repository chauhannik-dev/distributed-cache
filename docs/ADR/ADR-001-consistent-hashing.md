# ADR-001: Consistent hashing with virtual nodes

Status: Accepted for MVP

## Context

Modulo hashing remaps most keys when membership changes. A cache should limit movement during scale events.

## Alternatives

Modulo hashing; rendezvous hashing; consistent hashing with virtual nodes.

## Decision

Use a sorted hash ring with configurable virtual nodes and replica walk. Hash algorithm and ring serialization must be deterministic across nodes.

## Consequences

Membership changes move substantially fewer keys than modulo hashing, but ring management and skew testing are required. Virtual-node count is a tuning parameter, not a correctness guarantee.
