Logging is a deterministic, component-agnostic subsystem. All Universes, Pages, Modules, Layouts, and Shared Components emit log events through a unified interface. Logging operations are non-blocking and do not alter execution flow. All log entries conform to a strict structured schema containing timestamp, component identifier, severity, request identifier, and payload. Log payloads are key-value maps and cannot contain arbitrary free-form text. Logging does not store secrets, dynamic configuration, or sensitive tokens.

The logging subsystem performs append-only writes to rotating files. Rotation occurs based on size thresholds and environment configuration. Log files are immutable after rotation. Failure to write logs triggers silent fallback to an in-memory ring buffer with fixed capacity; overflow discards the oldest entries. Logging never raises exceptions and never interferes with control flow.

PHP errors, exceptions, and fatal shutdown events are intercepted and normalized into structured log entries. The normalization process includes stack context, Universe identity, request metadata, and execution stage. All exception logs must contain stable identifiers to support cross-environment comparison. The logging subsystem must not attempt recovery actions; it records state only.

Severity levels are fixed: debug, info, warn, error, fatal. Universe code cannot define custom severity levels. Severity thresholds are environment-dependent and immutable during request handling. Debug logs are disabled in production environments by default. Log verbosity never depends on user identity, request headers, or business logic conditions.

Log entries are correlated using a mandatory request identifier created at the beginning of each request. The identifier remains constant across routing, module execution, layout rendering, and error handling. Internal components may not generate additional request identifiers.

Logs are transport-neutral. The file writer is the default backend, but the architecture allows optional forwarding to external systems through isolated adapters. Forwarders cannot modify log structure or generate derived logs. Delivery failures do not propagate back to the system.

Logging does not provide analytics. No metric aggregation, sampling, or behavioral inference is permitted in this subsystem. Logs may be consumed by external tools to build analytical layers, but logging does not perform or expose such functionality.

The subsystem must guarantee stable formatting, deterministic behavior, and zero-side effects across all environments. Logs must remain readable, parseable, and machine-consumable at all stages of system growth. The logging architecture is treated as immutable infrastructure and cannot be bypassed by Universe-level code.


**Previous:** [Origin-Core — Chapter 9: Layout System](./Origin-Core-Chapter-9-Layout-System)  
**Next:** [Origin-Core — Chapter 11: Configuration & Environment Model](./Origin-Core-Chapter-11-Configuration-&-Environment-Model)

