The Asset Pipeline & Front-End Delivery Model defines how static assets are compiled, versioned, delivered, and invalidated across all environments. Assets include stylesheets, scripts, images, fonts, and precompiled layout fragments. The pipeline produces deterministic outputs from deterministic inputs; no asset may depend on runtime state, environment variables, or non-reproducible transformations.

Assets are immutable once built. Each asset is assigned a content-based hash identifier. The hash must change only when the asset content changes. Clients must request assets through hash-based URLs, ensuring that cache invalidation is driven exclusively by content changes and not by time-based heuristics. Assets cannot be served without hashes in production environments.

The pipeline compiles assets using static tools executed during build time. No dynamic compilation is allowed during request handling. Asset transforms must be purely functional, given the same source files, producing identical outputs across environments. Non-deterministic build steps are prohibited.

Asset delivery uses immutable caching headers. Clients must receive Cache-Control: immutable and long-lived expiration timestamps. The system may not issue weak validators or heuristic caching rules. Delivery must remain identical regardless of domain identity unless overlays explicitly specify alternative branding assets.

Compression is optional but must remain deterministic. If compression is enabled, compressed outputs must be precomputed at build time. Dynamic compression during requests is prohibited in production. Compression variations cannot affect the hash identity of assets.

The file server must serve static assets directly without invoking Universe logic, routing logic, module processing, or layout rendering. Asset requests must bypass the entire PHP execution stack. If the system is deployed behind a CDN, CDN behavior must remain transparent to the correctness of the asset pipeline.

Invalidation occurs through content regeneration. Removing or replacing an asset source file requires rebuilding the asset pipeline. Old assets may remain available for legacy clients but must not be referenced by new builds. Asset deletion must not break existing clients, as hashed URLs guarantee long-term stability.

Front-end delivery follows deterministic loading rules. Scripts must be loaded with integrity attributes derived from content hashes. Stylesheets must not execute dynamic imports that depend on runtime conditions. Client-side caching behavior must not rely on cookies or user-specific logic.

Asset dependencies must be static. The pipeline resolves dependency graphs during build time and embeds or links required components accordingly. Circular dependencies are prohibited. Any missing dependency must cause deterministic build failure.

Localization assets follow the same rules. Language bundles are static JSON files with deterministic hashing. Bundles cannot be generated at request time. Each bundle must remain stable across environments except when content changes.

The Asset Pipeline & Front-End Delivery Model ensures deterministic asset generation, immutable delivery, reproducible builds, and stable client behavior across all environments. It guarantees predictable performance and integrity regardless of deployment configuration.


**Previous:** [Origin-Core — Chapter 13: Extension & Module System](./Origin-Core-Chapter-13-Extension-&-Module-System)  
**Next:** [Origin-Core — Chapter 15: Testing & Stability Model](./Origin-Core-Chapter-15-Testing-&-Stability-Model)

