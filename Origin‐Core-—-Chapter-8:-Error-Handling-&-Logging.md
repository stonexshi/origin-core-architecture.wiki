Error handling and logging form a unified boundary system inside Origin-Core, ensuring that failures are contained, responses remain safe, and diagnostic information is captured without exposing sensitive data. The system assumes that errors are normal boundary events rather than exceptional anomalies, and therefore enforces a predictable, layered strategy for how failures are detected, processed, and rendered. Errors never escape into Universes, and Universes cannot influence or override error behavior.

1. Controlled Error Boundaries
Origin-Core treats all errors as controlled events inside a strict boundary. When a Page encounters an unexpected condition—whether a missing dependency, invalid input, or internal exception—the system immediately transfers control to the error-handling pipeline. The raw error never reaches the client. Pages cannot define their own error responses, override error policies, or bypass this boundary. All errors are handled through a centralized, deterministic flow.

2. Isolation of Error Context
Errors occurring in one Universe cannot reveal information about other Universes. Internal paths, variable contents, stack traces, request objects, and session states are never exposed to the client. The system guarantees that failure inside a Universe remains self-contained and cannot be used to infer cross-Universe structure or internal logic. This protects multi-tenant environments and prevents behavior leakage across contexts.

3. Dedicated Error Layout
All user-facing error responses are rendered through a specialized Error Layout. This layout is intentionally minimal and does not reveal system-level details. It does not include dynamic script blocks, debugging information, or interactive elements that could expose internal behavior. Even in severe cases, the Error Layout provides a safe fallback. A simplified example:

    function layout_error(string $content, array $ctx): string {
    $title = htmlspecialchars($ctx['title'] ?? 'Error', ENT_QUOTES, 'UTF-8');
    
   return "<!doctype html>
   <html>
   <head>
  <meta charset=\"utf-8\">
  <title>{$title}</title>
</head>
<body>
  <h1>Error</h1>
  <p>Something went wrong.</p>
</body>
</html>";
}


This ensures that the end user receives a consistent and safe output regardless of the underlying issue.

4. Exception Capture and Routing
When a Page or internal system component throws an exception, the framework captures it before it reaches PHP’s default handler. The system converts the exception into a structured failure event, classifies it, and forwards it to the error-handling pipeline. The exception object is not visible to the client and is sanitized before any information leaves the execution layer.

A conceptual example:

    try {
        $result = $page->run();
    } catch (Throwable $e) {
        return render_error_page($e);
    }

Classification allows the system to distinguish between framework errors, logic errors, and environmental errors.

5. Logging Engine
The logging subsystem is responsible for recording diagnostic information for developers without violating security rules. Logs may include timestamps, request identifiers, error categories, and filtered stack data. Logs must not include raw user input, session tokens, secrets, or cross-Universe references. Logging occurs outside the Universe boundary, meaning Universes cannot tamper with or suppress log entries.

A simple conceptual logger:

    function log_error(string $category, string $message, array $info = []): void {
        $entry = [
            'time'     => date('c'),
            'category' => $category,
            'message'  => $message,
            'info'     => $info
        ];
        error_log(json_encode($entry));
    }

Logging is append-only and deterministic, supporting stable long-term diagnostics.

6. Separation Between Logging and Error Rendering
Error handling controls user-facing behavior; logging controls internal diagnostic behavior. These two responsibilities are intentionally separated. Logging may include sensitive diagnostic data that must never reach the user. The error renderer, by contrast, receives only sanitized context. This separation ensures that no internal detail is accidentally leaked during failure conditions.

7. Fail-Safe Rendering Mode
If an error occurs while rendering the Error Layout itself, Origin-Core activates a low-level emergency renderer. This mechanism is independent of Universes and Layouts, and produces a plain text fallback message with no dynamic interpolation, ensuring predictable behavior even in catastrophic states. The emergency renderer guarantees that system integrity is preserved regardless of failure severity.

8. Performance and Stability Monitoring
The logging subsystem also supports performance monitoring by recording slow requests, timeouts, and resource-heavy operations. These entries are treated similarly to error logs but categorized separately. Because the metrics flow is decoupled from Page logic, the numbers remain unbiased and unaffected by Universe behaviors.

9. Guarantees and Invariants
Error handling and logging enforce several guarantees:

- Errors never reveal stack traces to clients  
- Errors never cross Universe boundaries  
- Errors always use sanitized, uniform rendering  
- Logs never contain raw sensitive data  
- Logging cannot be influenced by Universe code  
- Catastrophic failures still generate safe output  

These invariants ensure predictable, secure behavior throughout the entire system.

Error handling and logging together form a critical structural boundary in Origin-Core. By isolating errors, enforcing strict sanitization, separating internal diagnostics from user-facing messages, and providing reliable fallback modes, the framework ensures that failures never compromise architectural integrity or user safety. This unified model supports long-term stability and debuggability across all Universes.
