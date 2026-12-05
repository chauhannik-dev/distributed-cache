# distributed-cache

> A learning-focused distributed, fault-tolerant, in-memory key-value cache written in Go.

[![Status: design](https://img.shields.io/badge/status-design-blue)](docs/planning/milestones.md)
[![Language: Go](https://img.shields.io/badge/language-Go-00ADD8?logo=go&logoColor=white)](https://go.dev/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

distributed-cache is a portfolio project for exploring the engineering trade-offs behind distributed storage systems: consistent hashing, replication, membership, failure detection, eviction, and peer-to-peer transport.

The repository is currently in the design phase. The specifications and design decisions are intentionally written before implementation so that the system can be built incrementally and evaluated against explicit requirements.

## Project map

| Area | Contents |
| --- | --- |
| Requirements | [Product](docs/requirements/PRD.md), functional, non-functional, and scope definitions |
| Architecture | [High-level design](docs/architecture/HLD.md) and [low-level design](docs/architecture/LLD.md) |
| Planning | [Implementation plan](docs/planning/implementation-plan.md), milestones, and trade-offs |
| Decisions | [Architecture decision records](docs/ADR/README.md) |

## Roadmap

1. Finalize the design baseline and interfaces.
2. Implement the local cache and LRU eviction.
3. Add consistent-hash partitioning and node membership.
4. Add replication, consistency behavior, and failure detection.
5. Add HTTP peer transport, observability, benchmarks, and resilience tests.

See the [milestone plan](docs/planning/milestones.md) for the detailed sequence and acceptance criteria.

## Design principles

- Make failure modes explicit and testable.
- Prefer simple, observable behavior over premature abstraction.
- Record meaningful architectural trade-offs in ADRs.
- Keep the implementation aligned with measurable requirements.

## Development status

**Current phase:** specification and design. Implementation has not started yet.

Contributions, design feedback, and thoughtful discussion are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening an issue or pull request.

## License

distributed-cache is released under the [MIT License](LICENSE).
