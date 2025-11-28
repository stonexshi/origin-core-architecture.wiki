9.1 Overview

The Universe Security Model defines how Origin-Core guarantees:

consistent identity

strict universe isolation

controlled page access

minimized attack surface

predictable behavior regardless of environment

Security is not an “add-on”.
It is baked into Universe boundaries and enforced before any Page renders.

9.2 Security Principles

Origin-Core follows six core principles:

1) Universe Isolation

Each Universe is a sealed environment:

isolated state

isolated component namespace

no cross-Universe data leakage

cannot invoke another Universe's handler directly

All transitions must pass through the Kernel.

2) Deterministic Access Control

Every request resolves: Route → Universe → Page → Permission Handler

Access rules cannot rely on “accidental PHP globals”.

Everything is explicit.

3) No Ambient Authority

Nothing “inherits” permission automatically.

A Page must declare:
public const NEED_AUTH = true|false;
public const ROLES = ['admin', 'user', ...];

If not declared → defaults to unauthorized.

4) Never Trust Input

All external inputs are treated as hostile:

query parameters

JSON payloads

cookies

headers

even session values

All must pass the Validation Layer.

5) Minimal Surface

Each Universe exposes the smallest possible public API:

no hidden endpoints

no conditional URLs

no environment-only commands

every public path must be listed in /docs/routes.md

6) Secure-by-default Rendering

Pages never inject raw user content without sanitization.

All user-facing text passes through:
sanitize_text()
sanitize_attr()
sanitize_html()

9.3 Identity Model

Origin-Core does not bind identity to session alone.
Identity is composed of 3 layers:

Level A — Session Identity

session ID

login state

roles

universe-specific flags

Level B — Device Fingerprint (optional)

Used to enhance security:

user-agent hash

locale pattern

timezone delta

platform hint

Fingerprint is non-invasive and privacy-safe.

Level C — Request Fingerprint

Generated per request: RID + IP class + TLS fingerprint + timestamp window

Used only for:

rate limiting

anomaly detection

CSRF hardening

Never stored permanently.

9.4 Universe-Level Permission Matrix

Each Universe declares its own permission matrix:

Universe                          Guest                       Auth                     Admin                      Notes
Public                             ✔                           ✔                        ✔                       All read-only pages
Account                            ✘                           ✔                        ✔                       User dashboards, profile
Admin                              ✘                           ✘                        ✔                       Admin-only panels
System                             ✘                           ✘                        ✔                       eserved for internal tools

This matrix lives in universe.security.php.

9.5 Page Guards

Each Page can attach Guards:
Page::guard('auth');        // must be logged in
Page::guard('role:admin');  // must be admin
Page::guard('token');       // CSRF / API token check
Page::guard('fresh');       // recent activity required

Guards run before Page logic, and can short-circuit:
Guard fail → Redirect or Error(U9-PER-xx)

9.6 CSRF & Token Model

Origin-Core uses dual token protection:

1) Session-bound Token

Regenerated on:

login

privilege upgrade

universe switch

Short-lived and single-use.

2) Form Token

Lightweight, per-form, 1-minute TTL.

All POST requests require: X-OC-TOKEN

Otherwise → input error.

9.7 Rate Limiting

Rate limit is Universe-scoped:
Universe: U_PUBLIC
Limit: 60 req / min / IP-class

IP-class = /24 (IPv4) or /48 (IPv6) to reduce noise.

Rate limit produces:
429 Too Many Requests
code: U9-RATE-01

9.8 Secure Universe Hops

Universe hops occur only through the Kernel: Kernel::hop($fromUniverse, $toUniverse)

Enforced rules:

cannot hop into Admin universe without admin role

cannot hop backward into a restricted universe

cannot hop across incompatible layouts

Kernel validates:

fingerprint

permission

layout compatibility

route consistency

Unauthorized hop → 403 (U9-HOP-01).

9.9 Security Logging

Every security event is logged:

login

logout

role change

universe hop

token failure

guard failure

rate limit triggered

anomaly detected

Log format:[ts][RID][universe][event][actor][IP-class]

Never logs:

passwords

full IP

tokens

cookies

personal data

📘 Chapter 10 (next)

Shared Components Internal Protocol
