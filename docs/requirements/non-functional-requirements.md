# Non-Functional Requirements

Targets are design goals, not measured claims. Results must be recorded with the benchmark environment and workload.

| Area | Initial target | Measurement |
|---|---|---|
| Single-node GET | p99 <= 5 ms at 10k requests/s for 1 KiB values | k6 or Go benchmark; local documented environment |
| Single-node SET | p99 <= 10 ms at 5k requests/s | Same, including TTL and eviction configuration |
| Capacity | Bounded by configured entry/byte limit | Storage tests and metrics |
| Availability | Replica read fallback during one node failure in a 3-node, RF=2 cluster | Failure test; report outage/error window |
| Routing | Deterministic owner selection for identical membership snapshots | Hash-ring tests |
| Rebalance | No more than expected ownership movement for one node change | Ring simulation and event metrics |
| Shutdown | Stop accepting new work and finish/cancel in-flight work within 5 s | Integration test |
| Concurrency | No race detector findings in supported paths | `go test -race ./...` |
| Observability | Metrics/logs available for every required operational signal | Endpoint and dashboard checks |

The system does not promise durability, linearizability, zero data loss, or a universal latency SLA in the MVP.
