13.1 Overview

Origin-Core is a multi-universe system, not a single-app framework.

Each Universe is an isolated runtime space with:

its own pages

its own routes

its own guards

its own layout

its own SC graph

its own navigation model

The Router is therefore universe-scoped, not global.

This guarantees:

no accidental cross-domain access

no page leakage from wrong universe

no shared routing mistakes

total behavior predictability

13.2 Router Hierarchy

Routing has 3 layers:
Layer 1: Global Host Router (hostname → universe)
Layer 2: Universe Router (path → page)
Layer 3: Page Navigation (internal links)

Each layer is deterministic and isolated.

13.3 Layer 1 — Global Host Router

This router decides:
Which universe does this request belong to?

Based on:

hostname

prefix patterns

environment configs

Examples:
Host                                        Universe
tgtracing.com                               PublicUniverse
open.tgtracing.com                         ShortLinkUniverse
admin.tgtracing.com                         AdminUniverse
api.tgtracing.com                           ApiUniverse

This mapping is declared statically in:
/kernel/universe.map.php

Universe selection happens before any routing.

13.4 Layer 2 — Universe Router

Each Universe has its own routing manifest:
/?p=home             → HomePage
/?p=track_link_view  → TrackLinkViewPage
/?p=env_link_admin   → EnvLinkAdminPage

Rules:

no auto-discovery

no directory scanning

no dynamic route binding

routes must be listed explicitly

unlisted route → 404(U13-ROUTE-01)

This avoids all common routing bugs.

13.5 Route Definition Syntax

A route is defined as:
return [
    'home'              => HomePage::class,
    'dashboard'         => DashboardPage::class,
    'track_link_view'   => TrackLinkViewPage::class,
    'env_link_admin'    => EnvLinkAdminPage::class,
];

Route key = Page name
Page class = full namespace

It intentionally avoids regex routing because:

regex adds attack surface

regex causes unpredictable flow

regex complicates multi-universe rules

Origin-Core keeps routing pure and explicit.

13.6 Layer 3 — Page Navigation Model

Page navigation is strict:

Pages must generate links through Router API

Pages cannot hardcode URLs that bypass universe logic

Pages cannot link to pages from other universes directly

Correct navigation:
Router::to('track_link_view', ['id' => 123]);

This ensures:

correct universe prefix

correct domain

correct i18n parameters

correct security token injection

13.7 Cross-Universe Navigation

Cross-universe navigation is handled by Kernel hops, not by raw links.

Example:

Public → Account Universe (login required)
Router::hop('login', ['redirect' => 'dashboard']);

Kernel verifies:

user role

Universe compatibility

tokens

route safety

If allowed → hop.
If not allowed → U13-HOP-01.

13.8 Canonical URLs

Each Universe defines its canonical URL rules:

main domain

short domain

API domain

SSL requirement

i18n mode

trailing slash rules

Kernel guarantees:

no duplicated pages under multiple URLs

canonical redirects

minimal SEO confusion

consistent link structure

no accidental exposure of admin routes

13.9 Navigation Security

Navigation must pass:

CSRF checks (if POST)

Token presence

Session freshness

Universe guard checks

i18n correctness

Rate limit rules

Direct navigation to forbidden pages → blocked before rendering.

13.10 Deep Link Safety

“Deep links” must be:

verified

normalized

sanitized

universe-safe

Example:
/?p=track_link_view&id=123&lang=de

Kernel ensures:

id is validated

lang is validated

user is authorized

universe matches

page is allowed

This prevents:

path traversal

universe escape

role bypass

inconsistent locale state

parameter injection attacks

13.11 Router Error Model
Error                                   Cause 
U13-ROUTE-01                         Page not found in Universe manifest
U13-HOST-01                          Host does not map to any Universe
U13-HOP-01                           Unauthorized cross-universe navigation
U13-PARAM-01                         Invalid routing parameters
U13-CANON-01                         Failed canonicalization

All errors → normalized → safe layout.