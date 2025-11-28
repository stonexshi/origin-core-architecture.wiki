11.1 Overview

The Layout Engine defines:

how a Page becomes visual output

how SC results flow into UI

how Universe and Page decide which layout to use

how rendering remains pure, predictable, and secure

Layouts are not “HTML includes”.
They are Universe-bound visual containers with:

header / footer

navigation

slots

optional chrome

locale-aware rendering

They form the “outer shell” of every Page.

11.2 Layout Structure

A layout consists of:
/layout/
  DefaultLayout.php
  AdminLayout.php
  PublicLayout.php

A layout contains: render($pageOutput, $context): string

Layout rules:

accepts Page output (pure HTML fragment)

merges it into the right slots

performs final sanitization

produces the final document sent to the client

11.3 Layout Selection Rules

Each Page declares its desired layout: public const LAYOUT = 'default';

If omitted:

defaults to the Universe’s default layout

Universe defines: Universe::LAYOUT = 'public';

Selection hierarchy: Page override > Universe default > System fallback

If layout missing → Error(U11-LAYOUT-01).

11.4 Rendering Pipeline

Origin-Core rendering is a five-phase pipeline:
Phase 1: Resolve Page
Phase 2: Execute Shared Components
Phase 3: Page -> OutputFragment
Phase 4: Layout -> Final DOM
Phase 5: Post-Processing (i18n, asset injection)

Phase 1 — Resolve Page

Kernel resolves:

universe

route → page

guard checks

tokens & session validation

Phase 2 — Execute Shared Components

All SCs declared by the Page or Layout run here.

Results become part of Page context: $this->ctx['profile'] = SC::run('UserProfile', [...]);

Phase 3 — Page Rendering (Fragment)

Page produces a raw HTML fragment:
return $this->render('track-link/view', [
    'profile' => $this->ctx['profile'],
]);

Page rendering MUST be pure:

no header sends

no direct echo

no global access

no layout logic

Phase 4 — Layout Rendering (Full Document)

Layout receives:

fragment

SC results

universe locale

page metadata

Example:
return Layout::of('default')
    ->render($fragment, $this->ctx);

Final document is generated here.

Phase 5 — Post-Processing

Includes:

i18n text injection

minified asset linking

security headers (configured externally)

nonce injection for CSP

11.5 Slot Model

Layouts define named slots:
{{ HEADER }}
{{ CONTENT }}
{{ FOOTER }}

Pages cannot modify slot definitions — only fill them.

This prevents layout injection attacks.

11.6 Context Propagation

Context (ctx) flows: Kernel → Page → Layout → Renderer

Context includes:

universe

locale

RID

SC outputs

sanitized page parameters

Context CANNOT include:

raw session

tokens

passwords

raw $_SERVER

database handles

11.7 Template Engine Rules

Origin-Core does not use Blade/Twig/Smarty.

Instead it uses a minimal, safe templating mechanism:

variables auto-escaped

no raw PHP inside templates

no logic (logic lives in Page/SC)

no filesystem includes

template compiled to safe HTML only

Example template:
<div class="username">{{ e(name) }}</div>
<div class="risk">{{ e(risk.level) }}</div>

e() is always auto-escaped.

11.8 Visual Security Controls

To prevent UX-level attacks:

auto-escape attribute values

inline JS forbidden

inline event handlers forbidden

CSP nonces required

style injection blocked

Layouts are the final line of defense before HTML is delivered.

11.9 Multi-Layer i18n Injection

i18n text is injected in two layers:

Layer A — Template-level placeholders

Templates reference keys: {{ t("page.title") }}

Layer B — Layout-level text

Layout injects locale-aware:

nav items

footer

interactive elements

date formatting

11.10 Asset Management

Layouts manage assets:

versioned CSS

versioned JS

partial CSS per Page

per-Universe themes

Example:
$assets->css('main.css?v=5');
$assets->js('core.js?v=12');

No Page may register assets directly — to avoid duplication and broken order.

11.11 Error-Safe Rendering

Layout must guarantee:

if Page fails → fallback error layout

if SC fails → error fragment

if layout fails → minimal emergency skeleton

Emergency layout: <html><body>Something went wrong.</body></html>

Used only when Kernel cannot recover.