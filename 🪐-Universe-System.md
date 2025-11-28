The Universe System is the signature invention of Origin-Core Architecture.
It allows a single repository to host multiple isolated applications, each with its own pages, layouts, logic, and identity — without any framework, config, or routing files.

This page explains what a Universe is, why it exists, and how it works internally.

1. What is a Universe?

A Universe is an isolated application inside the Origin-Core repository.

Think of it as:

its own mini-website

its own execution environment

its own routing space

its own UI layout

its own business logic

Each Universe can be:

a user-facing website

an admin dashboard

an API universe

a mobile UI universe

a sandbox / lab environment

a different product line

an experimental prototype

Multiple Universes coexist without interfering with each other.

2. Directory Structure of a Universe

Every Universe follows a simple, predictable structure:
/universes/<name>/
│
├── pages/
│   ├── home.php
│   ├── about.php
│   └── dashboard.php
│
├── layouts/
│   └── main.php
│
└── assets/ (optional)
    ├── css/
    ├── js/
    └── images/
That’s all.

No services, no controllers, no modules, no configs.

3. How the Universe is Selected

The Core Router uses one simple rule: ?u=<universe_name>

Example: https://example.com/?u=admin&p=dashboard

Router behavior:

Look at the u= parameter

Check directory /universes/admin/ exists

If yes → load this universe

If not → fallback to the default universe (main)

This simplicity allows infinite scalability.

4. Universe Lifecycle

Every Universe follows the same minimal lifecycle:
Incoming Request
     ↓
core/router.php
     ↓
Universe Resolver (u=…)
     ↓
Load Universe Directory
     ↓
Page Resolver (p=…)
     ↓
Execute /pages/<page>.php
     ↓
Inject Layout
     ↓
Output HTML

There is no middleware chain or event system.
Every step is deterministic and visible.

5. Universe Isolation Rules

To guarantee system stability, Universes follow strict isolation rules:

Rule 1 — No Universe can access another Universe’s pages/layouts

This is forbidden:
/universes/main/pages/home.php
→ require '../admin/pages/secret.php'   ✘

Rule 2 — Logic inside one Universe should not leak to another

For example:

main cannot use admin’s styles

admin cannot include main’s layout

mobile cannot rely on desktop UX

This keeps each Universe clean.

Rule 3 — Universes may share Core, but not each other

Allowed: require ROOT . '/core/helpers.php';

Not allowed: require '../../other_universe/some_logic.php';

6. Use Cases for Universes
✔ 1. Separate Admin Panel
/universes/main/   → public website
/universes/admin/  → admin dashboard
Both coexist with different UIs.

✔ 2. Separate Mobile vs Desktop UI
/universes/web
/universes/mobile
Router detects device and loads correct Universe.

✔ 3. API Universe 
/universes/api/pages/v1_user.php
API logic lives separately, never mixing with UI pages.

✔ 4. Multi-Product SaaS

Each product is its own Universe:
/universes/anchor
/universes/envshield
/universes/tracklink
/universes/identity
No complexity added.

✔ 5. Experimental R&D Sandbox
/universes/lab
You can test features without touching production.

7. How to Create a New Universe

Creating a Universe is extremely simple:

Step 1 — Create directory
/universes/mobile/

Step 2 — Add a pages/ directory
/universes/mobile/pages/

Step 3 — Add a layout
/universes/mobile/layouts/main.php

Step 4 — Add pages
home.php
settings.php
profile.php


Step 5 — Access it via URL
https://example.com/?u=mobile&p=home
Done.

No config.
No registration.
No routing tables.

8. Universe Defaulting Mechanism
If u= is missing:
https://example.com/?p=home
Router will load:
/universes/main/
This keeps the default user experience simple.

9. Why Universes Are Game-Changing

The Universe System gives you superpowers traditional frameworks struggle with:

🟦 A. Full isolation & stability

Each Universe evolves independently.

🟦 B. Zero coupling

No shared controllers or global router.

🟦 C. Instant new product line

Add a folder → product exists.

🟦 D. Zero-risk prototyping

Work in a new Universe without touching production.

🟦 E. Infinite scalability

Whether 5 universes or 50 — same architecture.

🟦 F. Clear mental model

Even beginners can maintain it.

10. Example Universes Included in Origin-Core

Out of the box, you may include:
main       — public website
admin      — backend console
api        — backend services
mobile     — mobile-optimized UI
lab        — experiments
docs       — documentation
Each is optional and pluggable.

👉 Next Page: Page System


