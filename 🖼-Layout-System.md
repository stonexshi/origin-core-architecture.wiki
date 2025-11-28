The Layout System is the UI rendering layer of Origin-Core.
It defines how each page presents its output — using reusable, clean, and deterministic HTML templates.

Layouts are one of the most important parts of the architecture because they give Universes complete freedom to own their UI while maintaining global consistency through shared components.

This page explains:

What layouts are

Shared vs Universe-specific layouts

How pages pass variables to layouts

Best practices

Example implementations

How to build complex UI with almost no code

1. What Is a Layout?

A layout is a PHP file containing the main HTML structure for a page.

It typically includes:

<html> root

<head> section

Header / navigation

Main content area

Footer

Example: /universes/main/layouts/main.php
or shared: /shared/ui/layout.php

A page simply loads the layout: require __DIR__ . '/../layouts/main.php';

The layout receives all variables defined in the page:
$title
$description
$data
$user
No complicated binding — everything is native PHP.

2. Two Types of Layouts
A) Universe-Specific Layouts

Located in: /universes/<name>/layouts/*.php

These layouts define unique styling for one universe.

Example: /universes/admin/layouts/admin.php

These layouts define unique styling for one universe.

Example: /universes/admin/layouts/admin.php

Used when:

The UI is entirely different

Separate navigation (sidebar, topbar)

Admin vs user vs mobile versions

Dark mode / special styling

B) Shared Global Layout

Located in: /shared/ui/layout.php

Used when:

You want 2+ universes to share the same main HTML

UI is simple and consistent

You want minimal code duplication

This is the most common layout for lightweight universes.

3. How Pages Interact With Layouts

A page sets metadata and data:
$title = "Dashboard";
$data = ['count' => 42];

Then loads layout: require __DIR__ . '/../layouts/admin.php';

The layout uses these values:
<h1><?= e($title) ?></h1>
<p>Total: <?= e($data['count']) ?></p>

Since layouts run after the page logic, they have access to all variables defined in the page.

4. Layout Structure Standards

A standard layout should include:

DOCTYPE

<html> wrapper

<head> metadata

CSS link (optional)

Reusable header

Main container for content

Footer

Example:
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title><?= e($title ?? 'Untitled') ?></title>
  <meta name="description" content="<?= e($description ?? '') ?>">
</head>

<body>

<header>
  <h1>Origin-Core</h1>
</header>

<main>
  <?php require $contentFile; ?>
</main>

<footer>
  <small>Powered by Origin-Core</small>
</footer>

</body>
</html>

Note: Layouts can embed partials (header, footer) or inline HTML.

5. Content Injection via $contentFile

The most flexible layout pattern is:

Page:
$contentFile = __DIR__ . '/parts/dashboard_content.php';
require __DIR__ . '/../layouts/admin.php';

Inside layout:
<main>
  <?php require $contentFile; ?>
</main>

This gives:

Reusable layout

Multiple content sections inside one layout

Cleaner page files

Easier maintenance

6. Building Complex UI With “Fragments”

Layouts can use reusable fragments:
/shared/ui/fragments/card.php
/shared/ui/fragments/table.php

Example: require ROOT . '/shared/ui/fragments/card.php';

This allows universes to build complex UI with very little repeated code.

7. Layout Logic Rules

To maintain clean architecture:

✔ Allowed inside layouts:

HTML

CSS links

Simple loops (foreach)

Rendering components

Showing data from $data variable

❌ Not allowed inside layouts:

Business logic

Database queries

API calls

Authentication checks

Session mutation

These belong in page files or helpers.

8. Layout Naming Standards

Recommended:
main.php
admin.php
mobile.php
minimal.php

Avoid:
layout1.php
untitled.php
test_layout.php

Use meaningful names reflecting universe or styling.

9. Example: Minimal Layout
/shared/ui/layout.php

<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title><?= e($title ?? 'No Title') ?></title>
</head>

<body>

  <h1><?= e($title ?? '') ?></h1>

  <div class="content">
    <?php if (isset($contentFile)) require $contentFile; ?>
  </div>

</body>
</html>

Clean, simple, predictable.

10. Example: Admin Layout (Sidebar)
/universes/admin/layouts/admin.php

<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>Admin – <?= e($title ?? '') ?></title>
</head>

<body>

<aside class="sidebar">
  <ul>
    <li><a href="?u=admin&p=dashboard">Dashboard</a></li>
    <li><a href="?u=admin&p=users">Users</a></li>
    <li><a href="?u=admin&p=settings">Settings</a></li>
  </ul>
</aside>

<section class="main">
  <?php if (isset($contentFile)) require $contentFile; ?>
</section>

</body>
</html>

This demonstrates universe-level visual separation.

11. Best Practices
✔ Use one layout per universe

Don’t overload one layout file with dozens of conditional branches.

✔ Keep layouts light

HTML should be the main content.

✔ Keep logic inside page files

Layouts should not do heavy lifting.

✔ Extract repeating UI into shared fragments

Use /shared/ui/fragments/.

✔ Use universal helper e()

Always escape output: <?= e($user['name']) ?>

✔ Avoid absolute paths

Use variables like: require ROOT . '/shared/helpers/html.php';


12. Why the Layout System Is Powerful

Layouts provide:

Freedom for each universe to build its own identity

Reusable design for large projects

Clarity and organization

Separation of concerns

No framework overhead

Predictable rendering behavior

They maintain the simplicity of Origin-Core while supporting complex user interfaces.

👉 Next Page：Request Flow
