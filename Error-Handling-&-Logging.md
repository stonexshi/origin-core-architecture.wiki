8.1 Overview

Origin-Core enforces a strict, deterministic, side-effect-free error model.
Errors are not “caught anywhere” — they are captured, normalized, and reported to the upper Universe layer for unified rendering.

This keeps the core predictable, debuggable, and secure.

Error flow is: Component → Page → Universe Kernel → Error Normalizer → Unified Renderer

No component is allowed to print or dump raw errors.

8.2 Error Categories

Origin-Core defines four classes of errors:

1) Internal Error

Runtime issues originating from:

invalid state

corrupted layout

missing binding

developer mistakes

→ always treated as 500 Internal Kernel Error.

2) Input Error

Triggered by:

invalid query

malformed JSON payload

missing field

wrong data type

→ returned as 400 Bad Input with normalized details.

3) Permission Error

User tries to access:

wrong universe

restricted page

disabled module

→ returned as 403 Forbidden.

4) Environment Error

External dependencies:

database offline

API unreachable

network variation

→ returned as 503 Service Unavailable.

8.3 Universal Error Shape

Every error is normalized into the same JSON shape:
{
  "ok": false,
  "type": "internal|input|permission|env",
  "code": "U8-xxx",
  "message": "Human readable message",
  "trace": [],
  "timestamp": 0
}

code: A stable, traceable error identifier.

trace: Does not expose server file paths; only records internal Universe hops.

timestamp: Unix epoch seconds for cross-system log correlation.

8.4 Error Normalization

All errors pass through a Normalizer: normalize_error(Throwable $e): NormalizedError

Normalization includes:

convert PHP exception → OriginError

remove sensitive details

attach Universe context

attach component chain

convert debug stack to safe trace

Example normalization logic (abstracted):
if ($e instanceof InputError) {
    return Err::input("U8-INP-01", $e->getMessage(), $trace);
}
if ($e instanceof PermissionError) {
    return Err::forbidden("U8-PER-01", "Permission denied");
}
return Err::internal("U8-INT-00", "Internal kernel failure");

8.5 Logging Architecture

Origin-Core logging follows these principles:

1) Deterministic

Same input → same log → same fingerprint。

2) Zero-leakage

Logs NEVER include:

real file paths

raw PHP warnings

dump of $_SERVER

user tokens

cookies

API keys

3) Multi-Channel Logging

Origin-Core emits logs to 3 channels:
Channel                                     Purpose                                 Example
core.log                                    Kernel events                          boot, layout load, universe switch
error.log                                   Normalized errors only                 U8-INT-00
trace.log                                   High-frequency hit tracing             Universe jumps

8.6 Request-Bound Logging Context

Every request receives a unique request ID: RID: 12-char uppercase token
Example: RID=9X4MZQHTW2AF

All logs from the same request share this RID for correlation.

8.7 Error Rendering (UI)

Page rendering has 2 modes:

Mode A: Production (default)

Shows a minimal, safe, neutral error page:
Something went wrong.
Error Code: U8-INT-00

No stack trace, no internal message.

Mode B: Debug

Enabled only when APP_ENV = 'debug':

Live stack panel

Component chain viewer

Universe kernel timeline

Parameter inspector