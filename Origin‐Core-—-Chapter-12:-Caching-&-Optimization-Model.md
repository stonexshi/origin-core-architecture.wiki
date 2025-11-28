Caching is deterministic and side-effect free. Cached output must equal the result of a fresh computation under identical inputs. Cache layers are isolated: runtime cache, filesystem cache, database cache, and module-level cache. Layers cannot share internal state or reference each other’s storage. Cache presence must not alter the correctness of system behavior. Removing any cache must not break functional execution.

Runtime caching applies within a single request. Values stored in runtime cache expire at the end of the request and cannot persist. Runtime caching is used for computed configuration lookups, localization keys, and repeated deterministic operations. No component may store variable or user-specific data in runtime caches.

Filesystem caching stores precomputed static artifacts such as routing tables, city pools, lookup maps, or serialized structures. Filesystem caches must be immutable snapshots. Deleting a filesystem cache triggers automatic regeneration. Regeneration must be deterministic and must not depend on external non-deterministic factors.

Database caching reduces repeated heavy queries by storing stable derived values or pre-aggregated views. Repository modules may consult cached tables but cannot store arbitrary internal states. Refresh operations follow explicit schedules or rule-based triggers. Database caches must remain internally consistent and auditable.

Module-level caches accelerate expensive algorithms. Modules may store deterministic results such as prefix maps, rule trees, risk thresholds, or validated metadata. Module caches must define explicit invalidation rules and expiration constraints. A module may not rely on implicit heuristic expiration.

Non-deterministic operations such as time-based behavior, random generation, external network queries, or user-dependent values cannot be cached unless wrapped in deterministic abstractions. Caches must not store secrets, session data, tokens, or request identifiers.

Invalidation rules must be explicit. Runtime caches invalidate per request. Filesystem caches invalidate on deletion or version mismatch. Database caches invalidate on refresh trigger. Module caches invalidate through module-defined rules. No implicit time-based invalidation is allowed unless explicitly configured.

Cache memory usage is bounded. Caches must not store unbounded lists or large variable-size structures. Each layer must enforce size constraints or use capped data structures. Overflow triggers eviction or regeneration.

Optimization beyond caching is structural: pure functions in Shared Components, minimized global state, lightweight routing, and low-overhead Universe execution paths. Caching enhances performance but cannot compensate for architectural inefficiencies and must not become a dependency for correctness.

Observability provides metrics on cache hits, misses, invalidation events, and regeneration. Diagnostics must not expose user data or secrets. Observability cannot alter cache behavior.

Caching and optimization form a deterministic, environment-safe subsystem guaranteeing predictable performance, stable behavior, and reproducibility across all deployments.


**Previous:** [Origin-Core — Chapter 11: Configuration & Environment Model](./Origin-Core-Chapter-11-Configuration-&-Environment-Model)  
**Next:** [Origin-Core — Chapter 13: Extension & Module System](./Origin-Core-Chapter-13-Extension-&-Module-System)

