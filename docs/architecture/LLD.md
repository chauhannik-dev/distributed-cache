# Low-Level Design Baseline

## Core data model

```text
Entry {
  key: string
  value: []byte
  expiresAt: time.Time // zero means no expiry
  sizeBytes: int
  version: logical version metadata reserved for replication
}
```

The store owns entry lifetime and copies or otherwise clearly documents byte-slice ownership. A map provides lookup; a doubly linked list provides LRU order. A mutex protects the map, list, byte count, and expiration state as one invariant. Long-running peer calls never run while holding the storage lock.

## Request path

1. Parse and validate the request.
2. Read an immutable membership snapshot.
3. Hash the key and select primary/replicas.
4. Serve locally or forward with a bounded context.
5. Apply storage/replication semantics.
6. Record outcome, latency, and error metrics.

## Concurrency rules

- No network call while holding storage or membership locks.
- Membership updates replace a complete immutable snapshot rather than mutating a ring in place.
- Background TTL cleanup uses a stoppable ticker and shares the store's public methods/invariants.
- Singleflight/request coalescing is per node and bounded by request context; it must not turn a failed backend load into an unbounded wait.

## Initial API shape

The wire format is HTTP/JSON for inspectability. Values are base64-encoded in JSON or carried as bytes only when a later API version justifies it. Proposed endpoints: `GET /v1/cache/{key}`, `PUT /v1/cache/{key}`, `DELETE /v1/cache/{key}`, `HEAD /v1/cache/{key}`, `GET /healthz`, `GET /readyz`, and `GET /metrics`.

The API specification will become normative before implementation and will define status codes, TTL units, maximum key/value sizes, and error bodies.
