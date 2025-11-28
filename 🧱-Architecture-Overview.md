The Origin-Core Architecture is designed to be extremely simple, deterministic, and scalable.
This page provides a complete high-level view of how everything works together — from routing, universe separation, page execution, rendering, and future expansion.

1. Core Architectural Diagram

Below is the minimal mental model of Origin-Core:
Incoming Request
      ↓
 core/router.php
      ↓
 Universe Resolver
      ↓
 Target Universe
      ↓
 Page Resolver
      ↓
 /pages/*.php  →  Output HTML

There are no frameworks, no config files, no autoloaders, no hidden logic.

Everything is explicit.
2. The Three-Layer Architecture

Origin-Core is built around three simple layers:

Layer 1 — Core Layer

/core/*

This is the heart of the entire architecture.

Contains only 2–3 essential files:

router.php

universe.php

(optional) boot.php

Responsibilities:

Parse URL parameters

Identify which universe should handle the request

Map to the correct page

Hard-guarantee determinism (no magic)

Provide minimal helpers (e.g., safe path joining)

Key Concept

The core never changes.
All future universes and features live outside of this layer.

Layer 2 — Universe Layer

/universes/<name>/

A universe is an isolated application inside the same project.

Examples:
/universes/main
/universes/admin
/universes/mobile
/universes/api
/universes/lab

Each universe contains:
/pages
/layouts
/assets

Responsibilities:

Define its own pages

Define its own UI

Maintain its own logic

Never interfere with other universes

Can be added or removed without breaking anything

Why Universes Matter

This architectural invention allows:

Independent product lines

Different front-end styles

Different permission systems

Separate routing logic

Experimentation without fear

All without touching the Core.

Layer 3 — Page Layer

/universes/<name>/pages/*.php

Each page is simply a PHP file.

Responsibilities:

Receive request

Run business logic

Render HTML layout

Output response directly

There is no controller, no view engine, no DI container, no framework lifecycle.

A page = a page.

3. Routing Flow

Origin-Core uses a deterministic routing flow:

Step 1 — router.php receives the request

Example: https://example.com/?u=admin&p=dashboard

Step 2 — Universe Resolver

u=admin → load: /universes/admin/

If no universe is specified, load: /universes/main/

Step 3 — Page Resolver

p=dashboard → load: /universes/admin/pages/dashboard.php

If no page is specified: /pages/home.php

Step 4 — Output Rendering

The page may optionally require a layout: require __DIR__ . '/../layouts/main.php';

Everything is explicit.

4. Directory Structure (Official Standard)
origin-core-architecture/
│
├── core/
│   ├── router.php
│   ├── universe.php
│   └── boot.php
│
├── universes/
│   ├── main/
│   │   ├── pages/
│   │   │   └── home.php
│   │   └── layouts/
│   │       └── main.php
│   │
│   └── admin/
│       ├── pages/
│       │   └── dashboard.php
│       └── layouts/
│           └── admin.php
│
└── public/
    └── index.php
This structure is stable across all future versions.

5. Zero-Config Design

Origin-Core does not use:

YAML

JSON config

XML

Composer autoload

Router files

Middleware stacks

Facades

Dependency Injection container

MVC abstractions

Everything operates through:

URL parameters

Simple directories

Deterministic file existence checks

This simplicity is the cornerstone of the architecture.

6. Scalability Without Complexity

Despite being minimal, Origin-Core can scale to:

✔ 10+ universes
✔ 100+ pages
✔ Multiple admin panels
✔ Mobile / desktop separate views
✔ Large codebases
✔ Multi-language sites
✔ Multi-product SaaS platforms
✔ Subdomain routing
✔ API endpoints
✔ Real-time pages
✔ Experimental sandboxes

The architecture is small but infinitely extensible.

7. Philosophy Behind the Architecture

Origin-Core is built on three principles:

Principle A — Architecture should be understandable even by beginners

If a junior developer cannot explain the system in 10 minutes, it is too complicated.

Principle B — Every file should have only one job

router → route

universe → pick universe

page → handle request

layout → render

assets → style

No multi-responsibility files.

Principle C — Stability comes from simplicity

A simple, transparent system scales better than a giant abstraction.

8. What Comes Next

The next sections of the Wiki will cover:

Universe system in detail

Page structure conventions

Layout injection

Security considerations

How to add new universes

How to split logic into modules

Best practices

Example applications

👉 Next Page: Universe System