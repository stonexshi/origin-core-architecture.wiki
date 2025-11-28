The Logging Architecture in Origin-Core provides a deterministic, secure, and isolated method for recording system events without exposing sensitive information or allowing Universes to influence each other. Logging is an infrastructure-level function, not a Universe-level feature, ensuring that all logs remain consistent, safe to store, and predictable across environments.

Step 1: Deterministic Log Locations
Logs are written only to predefined directories controlled by the framework:

/core/logs/error.log
/core/logs/runtime.log
/core/logs/security.log

Universes cannot modify, delete, or redirect these files. This prevents tampering and preserves log integrity.

Step 2: Pure Logging Interface
All Universes use a single, framework-provided logging function. They cannot inject custom writers or alter log format. A minimal implementation looks like:

function core_log(string $type, string $message, array $ctx = []): void {
    $line = json_encode([
        'time' =&gt; date('c'),
        'type' =&gt; $type,
        'msg'  =&gt; $message,
        'ctx'  =&gt; $ctx,
    ], JSON_UNESCAPED_SLASHES);

    file_put_contents(__DIR__ . "/logs/{$type}.log", $line . "\n", FILE_APPEND);
}

All context is sanitized and structured before being recorded.

Step 3: Sanitization Rules
Logs must never contain:
- raw passwords
- tokens, cookies, session IDs
- stack traces in production
- unsanitized request parameters
- cross-Universe identifiers

Only safe, structured metadata is allowed.

Step 4: Log Categories
Logs are divided into strictly separated channels:

error       → unexpected failures, exceptions  
runtime     → normal operational messages  
security    → authentication failures, invalid requests  
performance → slow request detection (optional)

This separation improves clarity during debugging and auditing.

Step 5: Exception Capture
When Pages or internal components throw exceptions, they are intercepted before reaching PHP's default handler:

try {
    run_page();
} catch (Throwable $e) {
    core_log('error', 'Page exception', [
        'page' =&gt; $currentPage,
        'file' =&gt; $e->getFile(),
        'line' =&gt; $e->getLine(),
        'code' =&gt; $e->getCode(),
    ]);
    render_error_page();
}

In production:
- stack traces are removed,
- sensitive details are stripped,
- Universe boundaries are preserved.

Step 6: Security Logging
Security events such as CSRF violations, invalid authentication attempts, and rate-limit triggers are logged independently:

core_log('security', 'CSRF violation', [
    'ip' =&gt; $_SERVER['REMOTE_ADDR'] ?? null,
]);

These logs support threat detection without exposing sensitive user data.

Step 7: Slow Request Monitoring
Pages exceeding performance thresholds may be recorded:

$start = microtime(true);
$result = run_page();
$cost = microtime(true) - $start;

if ($cost &gt; 0.5) {
    core_log('performance', 'Slow request', [
        'page' =&gt; $currentPage,
        'ms'   =&gt; $cost * 1000,
    ]);
}

This mechanism helps operators identify bottlenecks without modifying Page logic.

Step 8: Log Integrity Rules
All logs follow:
- append-only writing,
- no truncation,
- no merging,
- no overwriting.

Universe code never gains write-access to log files directly.

Step 9: Buffered Writes for Production
In high-load systems, log files may use persistent handles to reduce overhead:

static $h = null;
if ($h === null) {
    $h = fopen('/core/logs/error.log', 'ab');
}
fwrite($h, $line . "\n");

This optimization does not change log semantics.

Step 10: Deployment-Level Log Rotation
Origin-Core does not rotate logs internally. Rotation is handled by the deployment environment (e.g., Linux logrotate). Example configuration:

/core/logs/*.log {
    daily
    rotate 7
    compress
}

This design keeps the framework simple and avoids embedded scheduling logic.

Final Summary
The Logging Architecture of Origin-Core ensures:
- strict isolation between Universes,
- deterministic log structure,
- safe and sanitized content,
- consistent formatting,
- append-only integrity,
- compatibility with exception and performance monitoring,
- zero risk of sensitive information leakage.

By separating logging from Universe logic and enforcing strict rules, Origin-Core delivers operational clarity, security, and reliability across all environments.
