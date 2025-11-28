The Universe Security Model defines how Origin-Core isolates, protects, and governs each universe (module) inside the architecture.
Unlike traditional MVC frameworks that rely heavily on middleware stacks, global states, or implicit routing rules, Origin-Core approaches security through structural isolation and deterministic routing.

This model ensures that every universe can enforce its own security boundaries without risking cross-contamination or accidental exposure.

This page covers:

Architectural isolation

Universe-level access control

Router enforcement

Input validation

Attack surface minimization

Practical examples

1. Architectural Isolation by Design

Origin-Core enforces security starting from the directory structure:
/universes/main
/universes/admin
/universes/api
/universes/mobile
/universes/blog

Each universe is a complete isolated module, containing:

its own pages

its own layouts

its own UI

its own rules

its own access gates

No universe can “see” into another universe unless explicitly allowed.

This structural separation is the core of its security advantage.

2. Router-Level Hard Isolation

Because the router resolves universes via physical directories:
/universes/<universe>/pages/<page>.php

It means:

✔ Universes cannot leak into each other
✔ No global routing table
✔ No wildcard routes
✔ No accidental route matching
✔ No implicit fallback logic

Every request requires:
u = universe
p = page

Anything else results in:
404 Universe Not Found
404 Page Not Found

This eliminates an entire class of security issues found in traditional frameworks.

3. Universe Access Gates (per-universe security rules)

Each universe may define its own security policy inside its own boot logic or inside router hooks.

Example: Admin Universe Gate
// core/router.php
if ($universe === 'admin') {
    $key = $_GET['key'] ?? '';
    if ($key !== 'demo') {
        http_response_code(403);
        exit("Access denied by Origin-Core rules.");
    }
}

This simple mechanism enables:

password gates

token-based gates

role-based flags

IP filtering

API keys

maintenance mode

Each universe can have a completely different security posture.

4. Page-Level Security

Inside each universe, individual pages can enforce their own local protection.

Example:
/universes/admin/pages/settings.php

<?php
declare(strict_types=1);

if (!isset($_SESSION['admin'])) {
    http_response_code(403);
    exit("Admin login required.");
}

Because pages are isolated:

settings.php cannot affect dashboard.php

dashboard.php cannot affect logs.php

admin pages cannot affect main pages

Security becomes naturally compartmentalized.

5. Denied Access Behavior

Origin-Core encourages clean, explicit denial:

Typical 403 behavior:
403 Forbidden
Access denied by Origin-Core rules.

Reasons for denial include:

wrong universe

missing key

failed token

access outside time window

invalid session

rate limit exceeded

Unlike frameworks that auto-render error pages, Origin-Core:
✔ shows exactly what failed
✔ stops execution immediately
✔ prevents post-processing leakage

6. No Global Autoload = No Hidden Execution

Origin-Core does not use:

Composer autoload

PSR-4 class auto-wiring

Controller discovery

Reflection-based dispatch

Middleware stacks

This massively reduces attack surface.

Only files explicitly required are executed.

This prevents:

accidental code execution

unexpected autoload cascade

directory traversal into classmaps

misconfigured controller autoloading

Minimalism = strong security.

7. Sanitization Helpers

Shared helpers provide safe utilities: /shared/helpers/html.php

Example:
function e(string $value): string {
    return htmlspecialchars($value, ENT_QUOTES, 'UTF-8');
}

Used everywhere: <p><?= e($data['name']) ?></p>

This prevents:

HTML injection

UI-breaking output

accidental rendering of raw input

8. Input Validation Principles

Because Origin-Core has no framework overhead, all request validation is intentionally explicit.

Page standard:
$id = filter_input(INPUT_GET, 'id', FILTER_SANITIZE_NUMBER_INT);
$email = filter_input(INPUT_POST, 'email', FILTER_VALIDATE_EMAIL);

Rules:

✔ Always sanitize input
✔ Never trust $_GET/$_POST raw
✔ Never pass raw input into layouts
✔ Minimum dependencies = fewer vulnerabilities

9. Universe-Level Session Policies

Each universe can choose:

whether it requires sessions

whether it stores tokens

whether it enforces login

whether it prohibits cookies

Example: /universes/api/pages/status.php
session_write_close(); // API universe does not use sessions

Example: /universes/admin/pages/dashboard.php
session_start(); // Admin universe requires identity

This gives extremely fine-grained control.

10. Static vs Dynamic Universe Security
Static Security (structural)

directory separation

deterministic routing

no autoload

explicit layout loading

Dynamic Security (runtime)

session guards

token checks

IP rules

rate limiting

access keys

ACL flags

Origin-Core supports both seamlessly.

11. Attack Surface Minimization

Origin-Core removes many traditional PHP vulnerabilities by design:
Traditional Risk                                      Status in Origin-Core

Route wildcard vulnerabilities                        ✘ Eliminated
Controller discovery exploit                          ✘ Eliminated
Autoload-triggered execution                          ✘ Eliminated
Magic methods & Reflection risks                      ✘ Eliminated
Middleware misconfiguration                           ✘ Eliminated
Hidden fallback controllers                           ✘ Eliminated
Cross-universe leakage                                ✘ Eliminated
Unintentional route exposure                          ✘ Eliminated
Directory guessing attacks                            ✔ Strict hierarchy prevents it

Zero-magic architecture = maximum clarity and safety.

12. Example: Full Protected Universe

A secure admin universe may include:
/universes/admin/
  boot.php
  pages/
    login.php
    dashboard.php
    logs.php
    settings.php
  layouts/
    admin.php

boot.php:
<?php
declare(strict_types=1);

if (!($_SESSION['admin'] ?? false)) {
    http_response_code(403);
    exit("Unauthorized admin access.");
}

Every page is instantly secured.

13. Why Universe Security Model Is Superior
✔ Zero-framework attack surface

No controllers, no events, no auto-wiring.

✔ Isolation at directory level

Universes cannot interfere with each other.

✔ Explicit routing

No accidental exposure of internal routes.

✔ Predictable execution

Every file loaded is intentional and traceable.

✔ Custom rules per universe

Admin, API, mobile, and public universes all enforce different security policies.

✔ Debuggable

Security failures are easy to trace.

✔ Uses pure PHP

No hidden security patches needed.

👉 Next Page：Error Handling & Logging


