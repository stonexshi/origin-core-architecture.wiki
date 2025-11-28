Welcome to the Origin-Core Architecture official Wiki.

Origin-Core is a minimal, modular, universe-based PHP architecture extracted and redesigned from the TGTRACING project.
This Wiki serves as the complete technical documentation for understanding, extending, and building on top of the Origin-Core system.

🌌 What is Origin-Core?

Origin-Core is a lightweight PHP skeleton that allows developers to build multiple isolated applications (called “universes”) inside one project, without touching any core files.

Its design philosophy:

Zero configuration

Zero dependencies

Zero coupling between modules

Pure PHP, fully transparent, readable, and extensible.

🧱 Core Concepts
✔ Universe System

Each “universe” is a self-contained module: /universes/{universe}/pages/{page}.php

Each universe has its own pages.

No cross-pollution.

Add new universes by simply creating a directory.

✔ Zero-Config Router

Origin-Core automatically resolves:
?u=home&p=index
?u=admin&p=index&key=demo
?u=api&p=status

You don’t need routing tables, annotations, or controllers.
The router is 100% hand-crafted PHP, simple and robust.

✔ Minimal, Clean Core

No frameworks

No Composer

No external packages

Uses strict_types=1

Only the essentials: router + response + shared layout

✔ Sandbox & Hosting Friendly

Works out-of-the-box with:

PHP built-in server

Docker

Replit / Codesandbox

Any shared hosting environment


📚 Wiki Structure
Section                           Description
1. Introduction                   Philosophy and goals
2. Architecture Overview          High-level system design
3. Universe System                How universes work
4. Routing Logic                  Internal routing mechanism
5. Creating a New Universe        Step-by-step guide
6. Page System                    Page templates & rendering
7. Shared Components              Layouts, helpers, utilities
8. Deployment Guide               Running locally & hosting
9. Advanced Topics                Security, extensions, patterns
10. Roadmap                       Future plans

🔗 Useful Links

GitHub Repo:
https://github.com/stonexshi/origin-core-architecture

Latest Release (v1.0.0):
https://github.com/stonexshi/origin-core-architecture/releases

Issue Tracker:
Use GitHub Issues to report bugs or request features.

🚀 Start Here

The best place to begin:
➡ Go to “Introduction” (Next Page)