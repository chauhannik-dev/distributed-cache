# Milestones

## M0 — Specification review

Deliverables: requirements, scope, HLD/LLD baseline, ADRs, roadmap, and acceptance criteria. Status: ready for review.

## M1 — Correct single-node cache

Deliverables: Go module, storage/cache packages, TTL, LRU, HTTP API, health/metrics, unit tests, benchmarks, Makefile, and CI checks.

Acceptance criteria:

- Concurrent GET/SET/DELETE/EXISTS tests pass.
- TTL never returns an expired entry after the defined expiration boundary.
- LRU evicts the least recently used eligible entry under the configured limit.
- Invalid requests return documented errors; contexts and shutdown work.
- `gofmt`, `go vet`, `go test ./...`, and a race-enabled test run pass.
- No distributed capability is documented as implemented.

## M2 — Deterministic multi-node routing

Hash ring, membership snapshots, forwarding, peer timeouts, and integration tests.

## M3 — Health and replication

Heartbeats, failure states, RF=2, read fallback, write acknowledgements, and failure tests.

## M4 — Rebalance and operations

Join/leave behavior, migration, dashboards, runbooks, and benchmark methodology/results.

## M5 — Hardening

Stampede controls, hot-key analysis, chaos scenarios, CI quality gates, and final architecture audit.
