The Layout System defines the full visual shell that surrounds every Page in Origin-Core. Pages focus on generating content and computing logic, while Layouts determine how this content appears inside a consistent, theme-aware, and secure HTML structure. The Layout System enforces separation of concerns, ensuring that business logic never leaks into presentation chrome.

---

## 1. Purpose of the Layout System

Layouts serve three major purposes:

1. Provide a consistent outer HTML document for all Pages.
2. Apply global UI elements such as navigation bars, sidebars, headers, footers, and theme assets.
3. Maintain clean separation between logic (Pages) and presentation (Layouts).

Pages never output an entire HTML document. They produce only content fragments. The Layout wraps these fragments inside a complete HTML frame.

---

## 2. Directory Structure

All Layout files reside in the directory:

- /core/layouts/

Typical files include:

- base.php  
- clean.php  
- admin.php  
- auth.php  
- error.php  
- loader.php

Each layout file defines exactly one layout function whose name corresponds to the file. For example:

- base.php → layout_base  
- admin.php → layout_admin  

This naming rule keeps the system deterministic and easy to maintain.

---

## 3. The Loader: use_layout

The loader, located in /core/layouts/loader.php, provides the mechanism for selecting and executing a layout. Its conceptual signature is:

use_layout(name, html, ctx)

Where:

- name : string — the layout name such as “base” or “admin”
- html : string — the fully rendered Page content
- ctx  : array  — layout context such as title, language, theme, metadata

The loader sanitizes the name, loads the file, ensures the layout function exists, and then calls it. The result is the final HTML document delivered to the client.

---

## 4. The Content Slot Principle

The Layout System is based on a simple but powerful rule:

**Pages generate content. Layouts decide where content is placed.**

This produces a clean layering:

- Pages output content such as forms, tables, or text.
- Layouts provide the HTML skeleton including html, head, and body.
- Layouts insert the Page’s content only in the content slot (usually inside the main element).

Because Pages do not control layout structure and Layouts do not understand Page logic, the system remains modular and predictable.

---

## 5. What a Layout Controls

Layouts are responsible for:

- The entire outer HTML document  
- Global CSS and JS bundles  
- Header, navigation bar, sidebars, and footer  
- Theme variables such as light/dark mode  
- Metadata including title, description, language, viewport  
- Accessibility attributes (aria roles, lang attributes)

Layouts DO NOT:

- Query the database  
- Access request globals  
- Contain domain or business logic  
- Render business-specific HTML  

Layouts are pure rendering shells.

---

## 6. Layout Context (ctx)

Pages may pass a small set of sanitized values to layouts via ctx.  
Examples of allowed ctx fields:

- title  
- lang  
- theme  
- nav_active  
- meta tags  
- public user display name  

Forbidden:

- raw database rows  
- ORM models  
- request parameters  
- session internals  
- secret values  

Layouts must escape all ctx values before embedding them into HTML.

---

## 7. Standard Layout Types

### Base Layout  
The common layout for most Pages. Provides navigation, footer, global assets, and the basic HTML structure.

### Clean Layout  
Minimal structure with no navigation or heavy chrome. Used for documentation and legal pages.

### Auth Layout  
Centered card layout for login, signup, and password reset.

### Admin Layout  
Dashboard-style layout with a sidebar, top bar, and content area. For administrative and monitoring interfaces.

### Error Layout  
A safe fallback layout that renders 4xx/5xx pages without revealing sensitive stack traces or system details.

---

## 8. Security Considerations

Layouts form part of the final rendering boundary. They must follow strict rules:

- Escape all dynamic values  
- Never include raw stack traces in production  
- Avoid inline scripts that use dynamic data  
- Stay compatible with Content Security Policies  
- Do not read from global request variables  
- Do not leak internal debugging information  

The Error Layout is especially important for safe failure modes.

---

## 9. Best Practices for Layout Design

- Keep layouts between 50–200 lines for readability  
- Extract partials (header, sidebar, footer) if they grow large  
- Put shared assets in the layout, not inside Pages  
- Let Pages compute logic; Layouts only place content  
- Keep ctx minimal and sanitized  
- Maintain visual consistency across universes  

A well-designed layout ensures that all Pages feel coherent regardless of which Universe they belong to.

---

## 10. Rendering Pipeline Summary

1. A Page receives the request and computes data.  
2. The Page produces final content HTML.  
3. The Page returns metadata including layout name and ctx.  
4. The renderer calls use_layout with content and ctx.  
5. The Layout wraps the Page’s content and produces the final HTML document.  
6. The document is delivered to the user.

This pipeline guarantees separation between logic and presentation while keeping universes fully isolated.

---

## 11. Final Summary

The Layout System is the structural foundation of Origin-Core’s presentation layer. It defines the consistent outer frame for every Page, centralizes global UI components, and enforces strict separation from business logic. By keeping Layouts pure, stateless, and deterministic, Origin-Core achieves clean architecture, maintainable universes, predictable rendering, and strong security boundaries throughout the system.
