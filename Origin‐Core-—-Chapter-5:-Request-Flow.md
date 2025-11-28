# Origin-Core — Chapter 5: Request Flow

The Request Flow describes how Origin-Core processes every incoming HTTP request.  
No frameworks, no middleware, no containers — just deterministic, transparent steps.

This chapter explains:

- The full request lifecycle
- How the router works
- URL parameter mapping
- Universe selection
- Page resolution
- Layout rendering
- Where Shared Components join
- Security invariants
- Real end-to-end example

--------------------------------------------------------------------------

## 1. Overview

Origin-Core processes every request in this exact order:

1. Load core bootstrap  
2. Load shared components  
3. Parse URL parameters  
4. Resolve Universe  
5. Resolve Page  
6. Execute Page logic  
7. Render Layout  
8. Output response  

Nothing is hidden.  
Nothing is automatically injected.  
Everything is visible and auditable.

--------------------------------------------------------------------------

## 2. Entry Point

All requests enter through:

```
/core/router.php
```

This file performs:

- Universe selection  
- Page selection  
- Path resolution  
- Page execution  
- Layout rendering  

The entire request pipeline fits in one file.

--------------------------------------------------------------------------

## 3. URL Pattern

Origin-Core uses two URL parameters:

```
u = universe name  
p = page name
```

Example request:

```
/?u=admin&p=dashboard
```

Maps to:

```
/universes/admin/pages/dashboard.php
```

Fallbacks:

- Missing `u` → use `main`
- Missing `p` → use `home`

--------------------------------------------------------------------------

## 4. Universe Resolution

Router logic:

```php
declare(strict_types=1);

$u = $_GET['u'] ?? 'main';
$universePath = ROOT . "/universes/$u";

if (!is_dir($universePath)) {
    $u = 'main';
    $universePath = ROOT . "/universes/main";
}
```

Universe rules:

- Universe must be a directory  
- Invalid universe → gracefully fallback  
- No registration system  
- Create a folder → Universe instantly exists  

--------------------------------------------------------------------------

## 5. Page Resolution

Router logic:

```php
$p = $_GET['p'] ?? 'home';
$pageFile = "$universePath/pages/$p.php";

if (!is_file($pageFile)) {
    $pageFile = "$universePath/pages/home.php";
}
```

Resolution rules:

- `p` maps directly to a PHP file  
- Pages live only inside their Universe  
- Invalid pages always fall back to `home.php`  
- No routing tables or annotations  

--------------------------------------------------------------------------

## 6. Executing the Page

Router executes:

```php
require $pageFile;
```

At this point:

- Page runs its business logic  
- Page sets metadata (`$title`, `$description`)  
- Page prepares `$data` or `$content`  
- Page decides which Layout to load  

No middleware.  
No filters.  
No automatic dependency injection.

--------------------------------------------------------------------------

## 7. Layout Rendering

Pages finish with:

```php
require __DIR__ . '/../layouts/main.php';
```

Layouts automatically receive all variables previously defined:

- `$title`
- `$description`
- `$data`
- `$content` (if buffering is used)
- any custom Page variables

This is native PHP scoping — simple and deterministic.

--------------------------------------------------------------------------

## 8. Shared Components in the Flow

Before Universe/Page resolution, router loads:

```
/core/loader.php
```

This auto-loads:

```
/core/components/*.php
```

Meaning every Page has immediate access to:

```
geo_distance()
sec_token()
format_bytes()
detect_device()
```

No import statements, no namespaces.

--------------------------------------------------------------------------

## 9. Full Lifecycle Example

Request:

```
/?u=admin&p=stats
```

Execution steps:

1. index.php loads router  
2. loader.php loads Shared Components  
3. u=admin → resolve Universe  
4. p=stats → resolve Page  
5. Load `/universes/admin/pages/stats.php`  
6. Page computes statistics  
7. Page sets `$data`  
8. Page loads `admin.php` layout  
9. Layout renders HTML  
10. Output sent to browser  

Every step is discrete and visible.

--------------------------------------------------------------------------

## 10. Security Invariants

Origin-Core enforces several non-negotiable rules:

✔ Universes cannot access each other  
✔ Layouts cannot perform business logic  
✔ Shared components cannot read `$_GET` / `$_POST` / `$_SERVER`  
✔ Router never uses raw input for paths  
✔ No dynamic includes from user input  
✔ No cross-universe routing  
✔ Default fallbacks always safe  

Security is a side effect of simplicity.

--------------------------------------------------------------------------

## 11. Anti-Patterns (Never Do This)

❌ Using user input as a filename  
❌ SQL queries inside layouts  
❌ Loading pages across universes  
❌ Templating engines inside components  
❌ Storing state inside Shared Components  
❌ Overriding router logic with conditions  
❌ Creating complex routing systems  

Origin-Core = clarity > cleverness.

--------------------------------------------------------------------------

## 12. Summary

- Router resolves Universe and Page  
- Page executes logic  
- Layout renders HTML  
- Shared Components provide computation  
- Flow is deterministic, auditable, and framework-free  

This is the foundation for all Universes inside Origin-Core.

--------------------------------------------------------------------------

Next Chapter:  
**Origin-Core — Chapter 6: Universe Security Model**
