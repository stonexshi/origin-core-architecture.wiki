The Multi-Domain Hosting Model defines how Origin-Core serves multiple domains, subdomains, or isolated tenants within a single deployment unit while preserving strict configuration boundaries, deterministic behavior, and complete execution isolation. Domains cannot share mutable state, caching layers, routing rules, or security policies unless explicitly defined through static overlays loaded during bootstrap.

Domain identity is resolved at request entry using the Host header or server-level routing. Domain identity must be stable for the duration of the request. Dynamic domain switching during request execution is prohibited. Each domain must map to a deterministic configuration overlay that defines language defaults, module activation states, asset bundles, routing tables, and environment parameters.

Configuration overlays must be static and immutable. A domain may override global configuration only through predefined overlay maps. Overlays cannot depend on runtime variables, session context, or user identity. Overlay resolution must occur during bootstrap, not during request execution. Overlay drift between nodes must halt deployment.

Routing tables are domain-scoped. Each domain maintains its own routing map. Routes belonging to domain A must not be visible to domain B. Shared routes must be defined explicitly in shared maps and must not rely on implicit inheritance. Modifying a route in one domain cannot affect route resolution in another domain.

Modules may be enabled or disabled per domain. Module activation cannot change during runtime and must be validated during bootstrap. A disabled module must not be callable within that domain, and calls must fail with deterministic errors. A module enabled in one domain cannot assume the presence of the same module in another domain.

Asset bundles are domain-specific. A domain must serve its own static assets, version identifiers, and hashed filenames. Cross-domain asset leakage is prohibited. Asset resolution must occur using deterministic mapping tables. Removing or modifying an asset bundle in one domain cannot invalidate other domains.

Domain-specific security rules must remain isolated. Authentication rules, access scopes, token formats, and authorization boundaries must be locked per domain. A domain must not accept credentials, cookies, or session tokens from another domain. Shared authentication layers, if present, must enforce explicit opt-in through configuration overlays.

Session data is not shared across domains. Session cookies must contain domain-scoped attributes. A session created in domain A must be invalid in domain B. Session stores must use domain-namespaced keys. Domain switching within a session is prohibited.

Caching is namespaced by domain. Filesystem caches must use separate directories or hashed namespaces. Runtime caches and module caches must be keyed by domain identity. Deleting cache entries in one domain must not invalidate or regenerate caches in another domain. Cache regeneration must produce deterministic domain-local artifacts.

Deployment across domains must follow independent validation paths. A domain cannot activate a new release until it passes domain-local deployment checks. Domains running different versions within the same cluster must not cross-call each other unless compatibility rules allow. Incompatible domain-to-domain communication must produce deterministic rejection.

Observability isolates domain metrics. Metrics for domain A must not contain data from domain B. Logs must include domain identifiers and must never co-mix unrelated domain events. Domain identity must propagate through request_id and structured log entries.

Error handling must remain domain-scoped. Domain A errors cannot produce or modify error artifacts in domain B. Fatal errors must be contained within the triggering domain. A crash in domain A cannot affect request handling in domain B.

Multi-domain shutdown and startup must be deterministic. Each domain must load configuration overlays, routing tables, module manifests, and asset bundles independently. Startup failure in one domain must not prevent other domains from activating. Shutdown must flush only domain-specific states.

The Multi-Domain Hosting Model ensures strict boundary separation, deterministic configuration identity, stable route mapping, isolated modules, independent assets, and domain-scoped security rules. No subsystem may leak state, rules, or runtime effects across domain boundaries. All domains operate as isolated logical universes under a unified deployment unit without compromising architectural integrity.


**Previous:** [Origin-Core — Chapter 21: Monitoring & Observability](./Origin-Core-Chapter-21-Monitoring-&-Observability)  
**Next:** [Origin-Core — Chapter 23: Versioning & Backwards Compatibility](./Origin-Core-Chapter-23-Versioning-&-Backwards-Compatibility)

