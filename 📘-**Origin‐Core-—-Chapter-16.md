16.1 Overview

API Universe is a dedicated environment designed for:

mobile clients

webhook callbacks

automation tools

backend-to-backend communication

track-link & env-link programmatic access

It is strictly isolated from HTML-rendering universes.

16.2 Characteristics of the API Universe

JSON-only output

stateless by default

no layout engine

no template rendering

strict schema validation

token-based authentication

CORS-safe

rate-limited

API Universe never shares session with HTML universes
→ 完美隔离。

16.3 API Routing

API Universe uses:
/api/v1/{endpoint}

And maps directly to API Handlers, not Pages:
ApiUserHandler
ApiTrackHandler
ApiEnvHandler

Routing is static, not dynamic.

16.4 Request Normalization

API Request includes:

method

path

JSON payload

headers (whitelisted)

auth token

client fingerprint

Raw superglobals are never accessed.

16.5 Authentication Model (Token-Based)

API Universe uses Access Tokens, not sessions.

Token has:

uid

scopes

expiry

signed integrity

Example header: Authorization: Bearer <token>

Invalid tokens → U16-AUTH-01.

16.6 Input Schema

Every API endpoint specifies:
INPUT_SCHEMA = [...]
OUTPUT_SCHEMA = [...]

Requests failing schema validation → U16-IN-01.

16.7 JSON Output Protocol

All API responses follow:
{
  "ok": true,
  "code": "A16-xxx",
  "data": {}
}

On error:
{
  "ok": false,
  "code": "E16-xxx",
  "message": "Human readable",
  "trace": []
}

Never includes:

raw PHP errors

SQL errors

stack traces

internal state

16.8 Rate Limiting

Default:
60 requests / minute / IP-class

Critical endpoints may use stricter limits.

16.9 CORS Policy

Allowed only through whitelisted domains.

Wildcard * is forbidden.

16.10 Error Model (API)
Error                                 Meaning
U16-AUTH-01                           Missing/invalid token
U16-IN-01                             Schema validation failed
U16-PERM-01                           Scope insufficient
U16-RATE-01                           Rate limit exceeded

This completes API Universe.