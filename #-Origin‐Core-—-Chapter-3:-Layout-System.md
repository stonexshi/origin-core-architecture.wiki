```text
# Origin-Core — Chapter 3: Layout System

The Layout System is responsible for rendering the final HTML output of a Page in Origin-Core.  
Layouts define **structure**, while Pages define **logic**.  
This creates a clear separation of concern without any framework, template engine, or magic.

This chapter explains:

- What a Layout is
- How Layouts are structured
- How Page → Layout data is passed
- How multiple Layouts coexist inside a Universe
- Best practices
- Real examples

--------------------------------------------------------------------------

1. What Is a Layout?

A Layout is a PHP file that contains the **HTML structure** for a Page.

A Layout:

- wraps the content rendered by the Page  
- receives variables defined inside the Page  
- outputs the final HTML  
- defines the UI skeleton of the Universe  

A Page executes logic → then loads a Layout to render UI.

Example Layout path:

/universes/main/layouts/main.php

Each Universe may have one or multiple Layouts.

--------------------------------------------------------------------------

2. Layout File Structure

A typical Layout file looks like this:

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <title><?= htmlspecialchars($title ?? 'Untitled') ?></title>
    <meta name="description" content="<?= htmlspecialchars($description ?? '') ?>">
</head>

<body>
    <header>
        <h1>Origin-Core</h1>
    </header>

    <main>
        <?= $content ?? '' ?>
    </main>
</body>
</html>

This is pure PHP + HTML.  
No templating engine.  
No build step.  
No rendering magic.

--------------------------------------------------------------------------

3. Data Flow: Page → Layout

A Page defines variables:

$title = "Dashboard";
$data  = ['users' => 1542];

Then loads the Layout:

require __DIR__ . '/../layouts/main.php';

The Layout automatically receives:

- $title  
- $description  
- $data  
- $content (if Page sets it)  
- any other variable defined in the Page before require  

This is PHP’s native scoping — simple and predictable.

--------------------------------------------------------------------------

4. Rendering Strategy

Origin-Core supports two Layout rendering strategies:

───────────────────────────────────────────────
A. **Direct Render (simple Pages)**  
───────────────────────────────────────────────

Page:

<?php
$title = "Home";
$data  = ['name' => 'Stone'];

require __DIR__ . '/../layouts/main.php';

Layout receives $title and $data directly.

───────────────────────────────────────────────
B. **Buffered Render (complex Pages)**  
───────────────────────────────────────────────

Page:

<?php
$title = "Statistics";
ob_start();
?>
<h2>Users: <?= $stats['users'] ?></h2>
<h2>Requests: <?= $stats['requests_today'] ?></h2>
<?php
$content = ob_get_clean();
require __DIR__ . '/../layouts/admin.php';

This way, $content holds "inner HTML" captured by output buffering.

Used for admin panels or complex UI.

--------------------------------------------------------------------------

5. Multiple Layouts in a Universe

A Universe can have:

/layouts/main.php  
/layouts/admin.php  
/layouts/mobile.php  
/layouts/minimal.php  

Example use:

if ($isMobile) {
    require __DIR__ . '/../layouts/mobile.php';
} else {
    require __DIR__ . '/../layouts/main.php';
}

Each Layout defines a different UI structure.

--------------------------------------------------------------------------

6. Layout Isolation Rules

To keep Universes clean:

❌ A Layout must NOT load another Universe’s Layout  
✔ Allowed: /universes/main/layouts/main.php  
❌ Forbidden: ../admin/layouts/admin.php

❌ A Layout must NOT contain business logic  
✔ Allowed: print $data  
❌ Forbidden: run database queries here

❌ A Layout must NOT generate URLs for another Universe

Layouts define UI only. Never logic.

--------------------------------------------------------------------------

7. Example: Realistic Layout

File:
/universes/admin/layouts/admin.php

<!DOCTYPE html>
<html>
<head>
    <title>Admin — <?= htmlspecialchars($title ?? '') ?></title>
</head>

<body>
    <nav>
        <a href="/?u=admin&p=dashboard">Dashboard</a>
        <a href="/?u=admin&p=stats">Statistics</a>
    </nav>

    <section class="content">
        <?= $content ?? '' ?>
    </section>
</body>
</html>

Simple, readable, transparent.

--------------------------------------------------------------------------

8. Best Practices

✔ Use one main layout per Universe  
✔ Keep layouts clean and free of logic  
✔ Use buffering for complex content  
✔ Always escape variables (`htmlspecialchars`)  
✔ Do not include scripts inside Pages — put them inside Layouts  
✔ Avoid global variables  
✔ Do not mix Layouts between Universes  
✔ Use minimal markup to keep things maintainable  

--------------------------------------------------------------------------

9. Anti-Patterns (Do NOT do this)

❌ Querying the database inside a Layout  
❌ Generating JSON responses inside a Layout  
❌ Including layouts inside layouts  
❌ Business logic inside HTML  
❌ Using require on another Universe’s layouts  
❌ Creating giant, multi-purpose layouts with condition spaghetti  

Origin-Core enforces **clarity over cleverness**.

--------------------------------------------------------------------------

10. Summary

- Pages = Logic  
- Layouts = HTML structure  
- Data flows from Page → Layout  
- Layouts are isolated inside each Universe  
- Rendering is deterministic and transparent  
- No framework, no magic, no templating engine  

--------------------------------------------------------------------------

Next Chapter:
Origin-Core — Chapter 4: Shared Components
```
