The Request Flow describes how a user's request travels through the Origin-Core Architecture—from the moment it reaches the server to the moment a universe page renders output.

Origin-Core keeps this flow transparent, deterministic, minimal, and fully visible.
There is no hidden framework logic, no middleware stack, no controller abstraction — everything is pure PHP and directory-based routing.

This page covers:

Full end-to-end request lifecycle

Universe resolution

Page resolution

Execution order

Error handling

Key principles

1. Overview Diagram

Below is the complete request journey inside Origin-Core:
Client Request
     ↓
public/index.php
     ↓
core/router.php
     ↓
Universe Resolver (u=...)
     ↓
Page Resolver (p=...)
     ↓
/universes/<u>/pages/<p>.php
     ↓
Page Logic
     ↓
Layout Rendering
     ↓
Final Output

This is the entire architecture, end to end.

No hidden “magic”.

2. Step-by-Step Request Lifecycle
Step 1 — Client hits index.php

All requests begin here: /public/index.php

This file:

loads constants

initializes environment

loads the core router

Typical example: require __DIR__ . '/../core/router.php';

Step 2 — Router takes control

core/router.php performs:

input validation

universe parameter extraction

page parameter extraction

safety checks

path building

Router determines:
$universe = $_GET['u'] ?? 'main';
$page     = $_GET['p'] ?? 'home';

Step 3 — Universe Resolution

The router checks if the universe exists:
/universes/main/
/universes/admin/
/universes/api/

If the folder doesn’t exist: 404 Universe Not Found

A universe is always a directory.

This ensures physical determinism.

Step 4 — Page Resolution

Given:?u=main&p=home

Router builds: /universes/main/pages/home.php

If the file does not exist: 404 Page Not Found

No fallback, no guesswork.

Step 5 — Boot Sequence (optional)

Before loading the page, the router may include: /core/boot.php

Used for:

session bootstrap

global helpers

constants

security guards

This file is optional but recommended.

Step 6 — Execute the Page

The page file is loaded directly: require $pageFile;

This runs:

request handling

form processing

database operations

business logic

Everything inside this file is executed in order, with no framework magic.

Step 7 — Layout Rendering

The page typically ends with:require __DIR__ . '/../layouts/main.php';

Layouts receive all variables created during page logic.

Layout outputs:

HTML

UI components

fragments

meta tags

This step produces the final rendered content.

Step 8 — Response Delivered

After layout is rendered:

Output buffer ends

Headers are sent

Response returns to client

A full round trip completes in milliseconds thanks to the minimal architecture.

3. Request Flow Example

URL: /?u=api&p=status

low:

index.php → router.php

Universe = api

Page = status.php

Execute api/pages/status.php

Since API pages return JSON, no layout used

Output:
{
  "status":"ok",
  "time": 1764276897
}

Everything is explicit and predictable.

4. Error Handling Flow

Origin-Core handles errors early and loudly.

Missing universe 404: Universe Not Found
Missing page 404: Page Not Found
Forbidden universe (e.g., admin) 403: Access denied by Origin-Core rules.
Example admin gate:
if ($universe === 'admin' && ($_GET['key'] ?? '') !== 'demo') {
    http_response_code(403);
    exit("Access denied by Origin-Core rules.");
}

Fatal errors appear clearly

No framework catches them, making debugging instant and transparent.

5. Security Points in the Flow
✔ Universe access gates

Admin and API universes can enforce their own guard logic.

✔ Input sanitization

Pages should handle:
$id = filter_input(INPUT_GET, 'id', FILTER_SANITIZE_NUMBER_INT);

✔ Layout sanitization

Use helper:
e($value);

✔ No autoloaders → no automatic code execution

Everything is intentional.

6. Why This Request Flow Is Superior

Origin-Core's request pipeline is:

🧠 Deterministic

Every request path is a direct mapping, no indirection.

🐣 Beginner-friendly

Anyone can understand the entire flow in 10 minutes.

⚡ Fast

No framework overhead or lifecycle gymnastics.

🔏 Secure

Minimal attack surface area.

🧩 Extensible

Add new universes or pages without touching the router.

🛠 Debuggable

Every file executed is visible in stack traces.

7. Relationship Between Request Flow & Architecture

The request flow reinforces the architecture:

Universes stay isolated

Router remains minimal

Pages remain simple

Layouts handle rendering

Shared components remain optional

This predictable flow is the backbone of Origin-Core.

👉 Next Page：Universe Security Model