# Engineering Trade-offs

## HTTP before gRPC

HTTP/JSON is easier to inspect and debug for the first milestones. gRPC may be evaluated after peer traffic is measured; it is not justified merely by being faster in theory.

## Router-side forwarding

It makes a node usable as an entry point and keeps client routing simple, at the cost of an extra hop and possible forwarding loops. A hop limit and request ID are required.

## Eventual replica consistency

It keeps write latency and availability reasonable for a cache, but stale reads and conflict handling must be visible. Strong consistency would require coordination and is outside the initial design.

## Configuration membership before external discovery

Static membership is reproducible for local tests and avoids prematurely introducing a coordination dependency. It limits autonomous cluster changes until a later milestone.

## LRU before LFU

LRU is simpler to reason about and test, with predictable metadata overhead. LFU can be considered if workload measurements show scan resistance is a real problem.
