The Performance Model of Origin-Core is based on the principle that high performance should emerge from architectural simplicity rather than complex caching frameworks or heavyweight runtime layers. The system is designed so that each request executes with minimal overhead, minimal global state, deterministic file paths, and strict isolation between Universes. This allows even large multi-Universe deployments to scale cleanly while maintaining predictable response times.

Step 1: Stateless Execution
Origin-Core avoids global runtime objects, DI containers, or shared registries. Every request rebuilds the execution environment using only lightweight bootstrap files. No Universe can accumulate memory or state across requests, ensuring constant performance regardless of load patterns.

Step 2: Deterministic Routing
Routing avoids dynamic discovery, reflection, or scanning. Page resolution is always O(1). A URI maps directly to a Page without indirection. This makes routing overhead constant even in applications with hundreds of Pages.

Step 3: Minimal Page Runtime
A Page performs only logic, validation, and data-loading. It never constructs full HTML documents. A Page returns:
- a content fragment (HTML)
- the name of the layout
- a minimal, sanitized context (ctx)

Because Pages stay small and self-contained, the request runtime remains short and predictable.

Step 4: Pure Shared Components
All components under /core/components/ must be pure functions with no side effects. They do not require warm-up or instantiation, and their execution cost is constant.

Example (high-performance shared function):

function geo_distance(float $lat1, float $lng1, float $lat2, float $lng2): float {
    $dlat = deg2rad($lat2 - $lat1);
    $dlng = deg2rad($lng2 - $lng1);
    $a = sin($dlat/2)**2
        + cos(deg2rad($lat1))*cos(deg2rad($lat2))*sin($dlng/2)**2;
    return 6371 * 2 * asin(sqrt($a));
}

This function is fast, deterministic, and requires no external state.

Step 5: Lightweight Layout Resolution
Layouts are resolved using file-based deterministic naming. This enables PHP OPcache to optimize file loading to near-zero overhead.

Example layout loader:

function use_layout(string $name, string $html, array $ctx): string {
    $safe = preg_replace('/[^a-z0-9_]/i', '', $name);
    require_once __DIR__ . "/{$safe}.php";
    $fn = "layout_{$safe}";
    return $fn($html, $ctx);
}

There is no dynamic mapping, no metadata parsing, and no container resolution.

Step 6: Browser-Level Performance Advantages
Because layout documents share consistent assets, browsers benefit from:
- persistent CSS/JS caching
- fewer invalidations
- minimized repaint/reflow during navigation

The framework requires no client-side frameworks for rendering.

Step 7: Database Performance Rules
Origin-Core avoids ORM overhead entirely. Pages must explicitly prepare database queries for maximum efficiency:

$stmt = $pdo->prepare("SELECT * FROM users WHERE id = ?");
$stmt->execute([$id]);
$user = $stmt->fetch();

This avoids unnecessary model hydration, event triggers, or multi-layer abstraction costs.

Step 8: Optional Micro-Caching
Origin-Core allows caching only where explicitly needed and only inside a single Page or component. No global cache exists that could introduce stale reads or cross-Universe interference.

Example lightweight memoization inside a Page:

$cache = [];
$key = $id;
if (!isset($cache[$key])) {
    $cache[$key] = expensive_computation($id);
}
$result = $cache[$key];

Step 9: No Background Processes
The system performs no periodic tasks, no daemons, and no background jobs at the framework level. All CPU time is consumed only for active requests, which ensures predictability and low idle overhead.

Step 10: Horizontal Scalability
Because Universes do not share caches or state, they scale horizontally without contention. A high-load Universe cannot degrade others. The isolation guarantees that:
- no shared memory exists,
- no shared caching exists,
- no shared global registries exist.

Every Universe operates at full speed regardless of the load placed on others.

Final Summary
The Performance Model of Origin-Core depends on:
- stateless request execution,
- deterministic filesystem organization,
- lightweight routing,
- pure shared components,
- minimal Page responsibilities,
- separation of logic and presentation,
- absence of global caching frameworks,
- independence between Universes.

Rather than relying on heavy optimization systems, Origin-Core achieves speed through architectural clarity. Each request path remains short, predictable, and easy to optimize, allowing the system to maintain high performance across all Universes while remaining simple to understand and maintain.
