14.1 Overview

Origin-Core treats session & identity as part of the Universe Security Layer, not as:

storage

authentication state

PHP global magic

A session represents identity context inside a Universe, not a box of variables.

Identity is not “whatever is in $_SESSION”.
Identity is a structured, validated, universe-scoped state machine.

14.2 Identity Model (Three Layers)

Origin-Core identity is composed of:

A) Session Identity (core identity)

user_id

roles

universe flags

last_seen

session fingerprint

B) Device Identity (soft identity)

UA hash

timezone delta

locale pattern

platform profile

No cross-site tracking.
Used only for anomaly detection.

C) Request Identity (ephemeral)

RID

IP class (/24 or /48)

TLS fingerprint

request time window

Ephemeral identity helps enforce:

rate limiting

CSRF

multi-step validations

None of this is stored permanently.

14.3 Session Storage Model

Origin-Core forbids:

raw access to $_SESSION

writing arbitrary values

using session as a mini-database

Session is treated as a typed structure.

Example structure:
[
  'uid'       => 10293,
  'roles'     => ['user'],
  'universe'  => 'account',
  'fp'        => 'D394A71F',   // device fingerprint
  'fresh'     => 1690122134,   // last activity
]

Invalid keys → rejected.
Invalid values → sanitized or dropped.

14.4 Universe-Scoped Sessions

Each Universe uses session scoping:
session_key = "oc_session_" + universe_name

Examples:

oc_session_public

oc_session_account

oc_session_admin

Advantages:

Prevents admin → public leakage

Prevents contamination by wrong layout

Prevents accidental elevation

Supports multi-universe single-domain runtime

This is one of Origin-Core 的关键安全特性。

14.5 Session Lifecycle
1. Start

Kernel initializes the universe-scoped session.

2. Validate

Session data must match identity schema:

uid type

roles valid

universe match

fingerprint match

freshness threshold

Invalid → destroy session.

3. Bind

Identity is bound to Request:
$req->identity = Identity::fromSession($session);

4. Update

On successful request:

last_seen updated

activity timestamp bumped

signed

5. Persist

Session written back.

14.6 Fingerprint Hardening

To prevent session hijacking:

Origin-Core uses fingerprint matching:

Fingerprint = hash of:

UA family

OS platform

timezone offset

locale group

screen class (mobile/tablet/desktop)

If fingerprint changes too much → session reset.

Not strict enough to break legitimate users,
but strong enough to stop copy-paste cookie attacks.

14.7 Freshness Model (“Active Window”)

Each session has an “active window”:
freshness_ttl = 4 hours (default)

If no activity:

session is considered stale

user must re-authenticate

stale → Identity downgraded to “guest”

Universe with higher privilege (admin) can require:
freshness_ttl = 5 minutes

14.8 Role System

Roles are simple arrays:
['user']
['admin']
['super']

A Page can specify:
public const ROLES = ['admin'];

Role mismatch → U14-ROLE-01.

No inheritance.
No ACL complexity.
No permission cascade.

Simple, predictable, secure.

14.9 CSRF & Token Binding

Session identity works with dual-token CSRF protection:

Session token (rotated)

Form token (short TTL)

Tokens must match:
session_id + fingerprint + timestamp window

Invalid combination → guarded failure.

14.10 Logout Flow

Logout is not just deleting session.

Correct logout flow:

preserve lang

rotate session ID

destroy session data

write minimal stub session

redirect to canonical public route

This prevents:

fixation

lingering admin sessions

half-logged guest state

14.11 Error Model
Error                                      Cause
U14-SESSION-01                            Invalid session structure
U14-SESSION-02                            Fingerprint mismatch
U14-SESSION-03                            Session expired
U14-ROLE-01                               Role mismatch
U14-FP-01                                 Suspected hijack
U14-CSRF-01                               Invalid token

