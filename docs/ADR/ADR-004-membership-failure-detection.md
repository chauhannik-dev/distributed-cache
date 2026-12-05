# ADR-004: static membership plus heartbeat health

Status: Proposed for M2/M3

## Context

The project needs reproducible local clusters before adopting a coordination service.

## Alternatives

Static configuration only; gossip; external service discovery; consensus-backed membership.

## Decision

Begin with configured membership and periodic HTTP health probes. Separate liveness (`alive`) from readiness (`serving`) and use suspicion thresholds rather than one missed probe.

## Consequences

The model is simple and testable but not globally authoritative during partitions. Split-brain behavior is an explicit limitation until a later coordination design.
