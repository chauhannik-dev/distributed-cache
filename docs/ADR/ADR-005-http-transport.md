# ADR-005: HTTP for client and peer transport

Status: Accepted for initial milestones

## Context

The first goal is understanding request routing, timeouts, and failure behavior.

## Alternatives

HTTP/JSON; gRPC/Protobuf; custom TCP protocol.

## Decision

Use HTTP initially for both public and peer APIs, with versioned endpoints, bounded contexts, request IDs, and explicit peer-only operations. Re-evaluate gRPC using measured CPU, bandwidth, and latency data.

## Consequences

Debuggability and low setup cost improve, while payload overhead is higher. The transport boundary remains replaceable behind interfaces only where that abstraction is useful.
