12.1 Overview

The Kernel is the central orchestrator of Origin-Core.

It controls:

request normalization

universe resolution

route → page mapping

security enforcement

shared components execution

rendering pipeline

error transformation

logging & tracing

The entire flow is deterministic and side-effect-free.

12.2 Lifecycle Summary

Every request follows the same 10-phase pipeline:
Phase 1: Bootstrap
Phase 2: Request Normalization
Phase 3: Universe Resolution
Phase 4: Route Resolution
Phase 5: Guard & Permission Enforcement
Phase 6: Shared Component Execution
Phase 7: Page Execution (Fragment)
Phase 8: Layout Rendering (Document)
Phase 9: Post Processing (i18n, CSP, assets)
Phase 10: Output & Log

If any phase fails → Error Normalizer → Error Layout.

12.3 Phase 1 — Bootstrap

Bootstrap establishes the minimal environment:

timezone

autoload

universe registry

SC registry

layout registry

global exception handler

kernel context (RID, locale, runtime info)

The bootstrap layer must not read session or user input.
It only prepares the Kernel for safe operation.

12.4 Phase 2 — Request Normalization

Kernel receives a raw request (PHP superglobals).
It normalizes it into a safe object:
Request {
    method
    path
    query
    json
    cookies (sanitized)
    headers (white-listed)
    ip_class
    locale_guess
}

Forbidden:

raw access to $_GET / $_POST from application code

raw headers

raw cookie values

Everything must pass through the normalized Request object.

12.5 Phase 3 — Universe Resolution

Kernel decides which Universe handles the request:
hostname → universe
path prefix → universe
session role → universe override

Example:

open.tgtracing.com → PublicUniverse

tgtracing.com/go/app/public/?p=admin → AdminUniverse

If no match → default universe.

Universe resolution happens before routing.

12.6 Phase 4 — Route Resolution

Every Universe defines a static route map:
/?p=home → HomePage
/?p=track_link_create → TrackLinkCreatePage
/?p=env_link_admin → EnvLinkAdminPage

Rules:

no dynamic routing

no auto-discovery

route must exist in the Universe manifest

missing route → 404(U12-ROUTE-01)

12.7 Phase 5 — Guard & Permission Enforcement

Before executing Page logic:

Universe-level guards

Page-level guards

Role checks

Token checks (CSRF / API)

Rate limit

Fingerprint anomaly detection

Failure → Error(U12-PERM-XX) or redirect.

Guards cannot be bypassed.

12.8 Phase 6 — Shared Component Execution

Kernel scans the Page definition:
public const USE_SC = ['Profile', 'RiskScore', ...];

It executes each SC:

validate input

run compute()

validate output

store result in Page context

Page never directly runs SC logic.

12.9 Phase 7 — Page Execution (Fragment)

Page returns a raw HTML fragment: $fragment = $this->render('template', $data);

Restrictions:

no direct echo

no header manipulation

no layout logic

no file I/O

no DB schema edits

deterministic output only

If Page throws → SC + Page context is preserved → Error model.

12.10 Phase 8 — Layout Rendering (Final Document)

Layout receives:

fragment

SC results

locale

page metadata

Layout produces the final HTML document.

Layout rules:

must sanitize HTML insertion

must not panic on missing fields

must respect CSP policies

must support multilingual rendering

If Layout fails → fallback emergency layout.

12.11 Phase 9 — Post Processing

Performed by the Kernel after layout:

i18n text injection

add versioned assets

add nonce for <script nonce="">

static compression (gzip if enabled)

remove debug output in production

This ensures consistent security and performance.

12.12 Phase 10 — Output & Logging

Kernel outputs the final HTML.

Logs include:

universe

route

RID

status code

execution time

SC graph

guard events

errors (if any)

Sensitive data is stripped.

12.13 Error Handling Inside Lifecycle

Any error from phases 3–9 triggers:

Normalize error

Log error

Render error layout

Output safe error document

No stack trace or raw PHP errors ever leak.