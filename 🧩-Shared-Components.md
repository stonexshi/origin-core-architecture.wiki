Shared Components are the reusable building blocks that allow different Universes inside Origin-Core to share UI, helpers, and utilities — without coupling their logic.

They live inside the global /shared/ directory and are accessible to all universes.

This page explains:

What counts as a shared component

How shared UI/layouts work

How helpers/utilities work

How universes import shared modules

Best practices for maintaining clean boundaries

1. What Are Shared Components?

Shared components are global resources that can be reused across multiple universes, including:

✔ Layout templates
✔ UI snippets
✔ Common navigation
✔ HTML helpers
✔ String utilities
✔ Validation helpers
✔ Config arrays
✔ Global constants

A typical shared directory:
/shared/
  ui/
    layout.php
    navbar.php
    footer.php
  helpers/
    html.php
    sanitize.php
    strings.php

Universes can use shared components, but shared components never depend on universes.

This maintains clean architecture symmetry.

2. Shared UI Components

Shared UI components include generic reusable HTML structures:

Examples:
/shared/ui/layout.php
/shared/ui/header.php
/shared/ui/footer.php
/shared/ui/card.php
/shared/ui/table.php

A universe page may load them:
require ROOT . '/shared/ui/layout.php';

These UI files should:

contain pure HTML + PHP

remain universe-agnostic

accept local variables (like $data, $title)

avoid universe-specific logic

3. Shared Helper Components

Helpers are small PHP utilities:

Example:
/shared/helpers/html.php

<?php
declare(strict_types=1);

function e(string $value): string {
    return htmlspecialchars($value, ENT_QUOTES, 'UTF-8');
}

Universes can use helpers via:
require ROOT . '/shared/helpers/html.php';

echo e("<danger>&");

Common helpers include:

e() — escape HTML

str_trim() — safe trimming

validate_email()

render() — generic include helper

json() — safe JSON output

4. Shared Layout vs Universe Layout

There are two types of layouts:

A) Shared Layout (global template)

/shared/ui/layout.php

Usage:

Used by 2 or more universes

Provides common site-wide design

Includes global header/footer

Useful for simple universes

Example:
require ROOT . '/shared/ui/layout.php';

B) Universe Layout (universe-specific)
/universes/admin/layouts/admin.php

Usage:

Custom styling for a single universe

Different sidebar/navigation

Custom metadata

Heavy UI differences

Example:
require __DIR__ . '/../layouts/admin.php';

5. How Universes Import Shared Components

A universe page loads shared resources like this:
require ROOT . '/shared/helpers/html.php';
require ROOT . '/shared/ui/layout.php';

Important:

Universes may pull from shared

Shared must never pull from universes

This ensures “one-directional” architecture integrity

6. Directory Structure Standards
shared/
│
├── ui/
│   ├── layout.php
│   ├── header.php
│   ├── footer.php
│   └── fragments/
│       ├── card.php
│       └── table.php
│
└── helpers/
    ├── html.php
    ├── form.php
    ├── strings.php
    └── validate.php

Notes:

Use lowercase filenames

Avoid framework-style class naming

Keep helpers small and focused

Shared UI = minimal logic, max clarity

7. Security in Shared Components

Since shared components may be used by admin / API universes, they must be safe:

✔ Always escape output

Use e() for all dynamic text.

✔ Avoid business logic

Shared components should not handle permissions, tokens, or domain logic.

✔ Avoid accessing $_GET, $_POST, or sessions

Pages should pass prepared variables to shared components instead.

8. Why Shared Components Matter

Shared Components bring powerful benefits:

🔁 Reusability

One HTML block can serve multiple universes.

📦 Encapsulation

Pages stay clean — UI and helpers are centralized.

🛠 Maintainability

Updates in shared components instantly improve all universes.

⚡ Ultra-lightweight

No framework, no package managers, just simple PHP includes.

🧱 Architectural Stability

Universes stay isolated and clean.

9. When NOT to Use Shared Components

You should avoid placing files in /shared/ when:

❌ The logic is universe-specific
❌ The UI depends heavily on universe identity (e.g., admin-only)
❌ It couples universes together indirectly
❌ It introduces global state
❌ It imports universe paths

If two universes share code, but a third universe does not —
then consider copying into both universes rather than centralizing.

Minimalism > abstraction.

10. Example: Shared “Card” Component
/shared/ui/fragments/card.php
<div class="card">
  <h3><?= e($title ?? '') ?></h3>
  <p><?= e($content ?? '') ?></p>
</div>

Usage inside a universe layout:
$cardData = [
    'title' => 'Users',
    'content' => '1542 registered users'
];

require ROOT . '/shared/ui/fragments/card.php';
This keeps universe pages ultra-clean.

👉 Next Page: Layout System
