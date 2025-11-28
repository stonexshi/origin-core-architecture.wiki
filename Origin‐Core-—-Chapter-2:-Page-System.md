```text
# Origin-Core — Chapter 2: Page System

The Page System is the execution layer of every Universe in Origin-Core.  
A “page” is the smallest functional unit in the architecture — similar to a route, controller, and view combined into one simple, readable PHP file.

This chapter explains:

- What a page is
- How pages work
- How routing maps to pages
- How layouts integrate
- How data flows
- Best practices

--------------------------------------------------------------------------

1. What Is a Page?

A Page in Origin-Core is simply a PHP file that:

- receives the request  
- runs business logic  
- optionally loads a layout  
- outputs HTML or JSON  

There are no classes, controllers, annotations, middlewares, or framework magic.

Example Path:
/universes/main/pages/home.php

Example Visit:
/?u=main&p=home

This file executes immediately.  
Pages are intentionally simple and transparent.

--------------------------------------------------------------------------

2. Page File Structure

A typical Page file looks like this:

<?php
declare(strict_types=1);

$title = "Welcome to Origin-Core";
$description = "Minimal Universe Architecture in PHP";

// Business logic
$data = [
    "time" => date('Y-m-d H:i:s'),
];

require __DIR__ . '/../layouts/main.php';

Responsibilities of a Page:

- Set metadata and variables  
- Fetch or compute data  
- Pass data to layout  
- Trigger rendering  

--------------------------------------------------------------------------

3. How Routing Maps to Pages

Origin-Core uses the URL pattern:

?u=<universe>&p=<page>

Examples:
?u=admin&p=dashboard  
→ /universes/admin/pages/dashboard.php  

If p is omitted:
→ /universes/main/pages/home.php

--------------------------------------------------------------------------

4. Page Lifecycle

Every Page runs through four deterministic phases:

1. Load → via core router  
2. Execute → run business logic  
3. Render → load layout  
4. Output → produce HTML or JSON  

No pre-processing hooks.  
No post-processing filters.  
No hidden pipeline.  
Everything is visible inside the Page.

--------------------------------------------------------------------------

5. Using Layouts

Layouts are optional but recommended.  
A Layout is a PHP file containing the HTML structure.

Example Page:

$data = ['name' => 'Stone'];
require __DIR__ . '/../layouts/main.php';

Example Layout:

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

- $title
- $description
- $data
- any variables defined in the Page

The pattern is simple and explicit.

--------------------------------------------------------------------------

6. Returning JSON (API Pages)

Pages can emit raw JSON:

<?php
declare(strict_types=1);

header('Content-Type: application/json');

echo json_encode([
    'status' => 'ok',
    'time'   => time(),
]);

This is how API Universes operate.

--------------------------------------------------------------------------

7. Handling Request Data

Use pure PHP superglobals:

$name = $_POST['name'] ?? '';
$id   = $_GET['id'] ?? null;

Example sanitization:

$safeName = htmlspecialchars($name, ENT_QUOTES, 'UTF-8');

--------------------------------------------------------------------------

8. File Naming Rules

Page filenames:

- must end with .php  
- should be lowercase  
- should avoid spaces  
- should prefer _ over -  

Examples:

✔ home.php  
✔ settings.php  
✔ user_profile.php  

✘ UserProfile.php  
✘ admin-dashboard.php  

--------------------------------------------------------------------------

9. Best Practices

✔ Keep Pages small  
Place heavy logic into helper files.

✔ Use layouts for HTML  
Do not echo long HTML strings inside the Page.

✔ Keep universes independent  
Never load another Universe’s pages or layouts.

✔ Avoid global variables  
Pass values explicitly through $data.

✔ Always use strict types  
Every Page should begin with:

declare(strict_types=1);

--------------------------------------------------------------------------

10. Example Page (Realistic Scenario)

File:
/universes/admin/pages/stats.php

<?php
declare(strict_types=1);

// Meta
$title = "Admin Statistics";

// Logic
$stats = [
    'users'          => 1542,
    'payments'       => 438,
    'requests_today' => 291,
];

// Pass to layout
$data = $stats;

require __DIR__ . '/../layouts/admin.php';

The Layout handles presentation; the Page handles logic.

--------------------------------------------------------------------------

Next Chapter:
Origin-Core — Chapter 3: Layout System
```
