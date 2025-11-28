The Logging Architecture in Origin-Core provides a deterministic, secure, and isolated method for recording system events without exposing sensitive information or allowing Universes to affect each other. Logging is treated as an infrastructure-level function rather than a Universe feature. This ensures that logs remain consistent, safe to store, and predictable across different environments, regardless of which Universe originated the event.

Step 1: Deterministic Log Locations
Logs are written only to predefined, framework-controlled locations, such as:

/core/logs/error.log
/core/logs/runtime.log
/core/logs/security.log

Universes cannot modify these paths or redirect logs. This prevents malicious or compromised Universes from tampering with log data.

Step 2: Pure Logging Interface
The framework exposes a logging function that Universes may call, but they cannot control its internals. A minimal logging interface:

function core_log(string $type, string $message, array $ctx = []): void {
    $line = json_encode([
        'time' => date('c'),
        'type' => $type,
        'msg'  => $message,
        'ctx'  => $ctx,
    ], JSON_UNESCAPED_SLASHES);
    file_put_contents(__DIR__ . "/logs/{$type}.log", $line . "\n", FILE_APPEND);
}

Universes may pass structured context, but they cannot:
- change log format
- change log file
- inject executable code
- bypass sanitization

Step 3: Strict Sanitization Rules
Logs must never contain:
- raw user passwords
- session internals
- tokens, cookies, CSRF values
- unsanitized $_GET / $_POST data
- stack traces in production mode
- cross-Universe identifiers

Only sanitized and structured data is allowed. This keeps logs auditable and safe for long-term storage.

Step 4: Log Categories
Origin-Core uses the following log categories:

error       → unexpected failures or exceptions  
runtime     → normal system activity (optional and minimal)  
security    → authentication failures, suspicious patterns, rate limits  
performance → slow requests or bottlenecks (optional)

Each entry is isolated so cross-category contamination cannot occur.

Step 5: Exception Logging
When Pages throw exceptions, the error is captured by the framework’s exception handler. The exception is recorded with sanitized detail:

try {
    run_page();
} catch (Throwable $e) {
    core_log('error', 'Page exception', [
        'page' => $currentPage,
        'file' => $e->getFile(),
        'line' => $e->getLine(),
        'code' => $e->getCode(),
    ]);
    render_error_page();
}

Notice that:
- stack traces are removed in production
- Universe names are not exposed
- request parameters are not logged verbatim

This prevents sensitive leakage and reduces attack surface.

Step 6: Security Logging
Security events are treated with high priority. Events include:
- invalid login attempts
- CSRF violations
- malformed requests
- suspicious rate-limit triggers

Example:

core_log('security', 'CSRF violation', [
    'ip' => $_SERVER['REMOTE_ADDR'] ?? null,
]);

These logs are used for operational defense, not for user-facing diagnostics.

Step 7: Slow Request Monitoring
To detect performance bottlenecks, Origin-Core optionally logs slow requests:

$start = microtime(true);
$pageResult = run_page();
$cost = microtime(true) - $start;

if ($cost > 0.5) {
    core_log('performance', 'Slow request', [
        'page' => $currentPage,
        'ms'   => $cost * 1000,
    ]);
}

This keeps performance profiling independent of Page logic.

Step 8: Log Integrity
Logs are append-only. The system enforces:
- no truncation
- no in-place modification
- no cross-log merging

This protects logs from tampering or malicious overwriting. Universe code never has file-write access to log files.

Step 9: Buffered Writes for Production
In high-load environments, logs may use buffered file handles for performance:

static $handle = null;
if ($handle === null) {
    $handle = fopen('/core/logs/error.log', 'ab');
}
fwrite($handle, $line . "\n");

This avoids excessive file-open overhead.

Step 10: Log Rotation (Deployment-Level)
Origin-Core itself does not rotate logs; rotation is performed at the deployment level (e.g., Linux logrotate). This keeps the core simple while allowing operators to scale logging based on environment needs.

Operators may rotate logs like:

/core/logs/*.log {
    daily
    rotate 7
    compress
}

This maintains log hygiene without adding complexity to the framework.

Final Summary
The Logging Architecture of Origin-Core is defined by:
- strict sanitization rules
- immutable log categories
- isolated Universe boundaries
- deterministic file paths
- append-only write model
- integration with exception handling
- support for performance and security analysis
- no sensitive leakage
- no dynamic or cross-Universe behavior

Logs remain consistent, predictable, and safe, enabling reliable diagnostics without compromising system security. This structured approach supports long-term maintainability and operational clarity across all Universes.
