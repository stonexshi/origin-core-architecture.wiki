The Page System is the execution layer of every Universe in Origin-Core.
A “page” is the smallest functional unit in the architecture — similar to a route, controller, and view combined into one simple, readable PHP file.

This page explains:

What a page is

How pages work

How to create them

How routing maps to pages

How layouts are used

Best practices

1. What is a Page?

A page in Origin-Core is simply a PHP file that:

receives the request

runs business logic

optionally loads a layout

outputs HTML (or JSON)

There is no class, framework, controller, annotation, or middleware.

Example: /universes/main/pages/home.php

When a user visits: /?u=main&p=home
This page executes immediately.

2. Page File Structure

A typical page file looks like this:
<?php
declare(strict_types=1);

$title = "Welcome to Origin-Core";
$description = "Minimal Universe Architecture in PHP";

// Business logic here
$data = [
    "time" => date('Y-m-d H:i:s'),
];

require __DIR__ . '/../layouts/main.php';

Responsibilities:

Set metadata/variables

Fetch or compute data

Pass data to layout

Render

This pattern is intentionally simple and framework-free.

3. How Routing Maps to Pages

Origin-Core expects the following URL pattern: ?u=<universe>&p=<page>
Example: ?u=admin&p=dashboard
Maps to: /universes/admin/pages/dashboard.php

If p is omitted: /universes/main/pages/home.php
is used as default.

4. Page Lifecycle

A page runs through 4 simple phases:
1. Load → via router
2. Execute → run business logic
3. Render → load layout
4. Output → finish
There is no pre-processing or post-processing.
Everything is visible inside the page.

5. Using Layouts

Layouts are optional (but recommended).
A layout is a PHP file containing HTML structure.

Page:
$data = ['name' => 'Stone'];
require __DIR__ . '/../layouts/main.php';
Layout:
<!DOCTYPE html>
<html>
<head>
    <title><?= htmlspecialchars($title ?? '') ?></title>
</head>
<body>
    <h1>Hello, <?= htmlspecialchars($data['name']) ?></h1>
</body>
</html>

Layouts receive:

$title

$description

$data

any other variables set in the page

This pattern keeps things extremely flexible.

6. Returning JSON (API Pages)

Pages can output JSON directly:
<?php
declare(strict_types=1);

header('Content-Type: application/json');

echo json_encode([
    'status' => 'ok',
    'time'   => time(),
]);
This is how api universes often work.

7. Handling Form Input / Request Data

No frameworks mean pure PHP superglobals:
$name = $_POST['name'] ?? '';
$id   = $_GET['id'] ?? null;

Use standard PHP sanitization: $safeName = htmlspecialchars($name, ENT_QUOTES, 'UTF-8');

8. File Naming Rules

Page filenames:

must end with .php

must not contain spaces

must be lowercase (recommended)

use _ instead of - (recommended)

Examples:

✔ home.php
✔ settings.php
✔ user_profile.php

✘ UserProfile.php (too Java-ish)
✘ admin-dashboard.php (hyphens discouraged)

9. Best Practices
✔ Keep page files small

A page should ideally contain:

request handling

small business logic

layout call

Any heavy logic should go to helper files.

✔ Use layouts for all HTML

Don’t echo long HTML in the page file.
Only pass variables.

✔ Keep universes independent

Never load pages from other universes.

✔ Avoid global variables

Pass data explicitly through $data or local vars.

✔ Use strict typing

Every page should start with:

declare(strict_types=1);


This enforces correctness site-wide.

10. Example Page — Realistic Scenario 
/universes/admin/pages/stats.php

<?php
declare(strict_types=1);

// Meta
$title = "Admin Statistics";

// Logic
$stats = [
    'users' => 1542,
    'payments' => 438,
    'requests_today' => 291,
];

// Pass to layout
$data = $stats;

require __DIR__ . '/../layouts/admin.php';

Layout then handles everything else.

👉 Next Page: Shared Components

