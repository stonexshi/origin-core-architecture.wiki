The Performance Model in Origin-Core defines how the framework achieves predictable speed, low overhead, and clean scaling across Universes without introducing complex caching layers or heavyweight abstraction. The model assumes that performance comes from simplicity, stateless execution, deterministic file structure, and eliminating unnecessary layers between a request and the Page that processes it. Instead of large optimization mechanisms, Origin-Core uses architectural rules that allow the system to remain fast even as Universes grow independently.

Origin-Core avoids global state and persistent objects, which removes the risk of stale memory, inconsistent caches, or cross-request contamination. Every request rebuilds the execution environment from scratch using minimal bootstrap steps. Because Universes are lightweight and Pages are stateless, the framework avoids the overhead typically associated with full-stack frameworks that maintain runtime objects, injectors, containers, or long-lived registries. The cost of startup remains constant, predictable, and independent of Universe count.

The routing system contributes to performance by being deterministic and free of dynamic discovery. There is no reflection, no recursive directory scanning, and no runtime metadata parsing. Routes map directly to Page entry points using static resolution rules. A URI resolves to a Page in O(1) time, ensuring that request handling remains fast even in large applications. The router does not interpret business rules, reducing unnecessary branching and ensuring that no Universe can slow down another through routing logic.

Page execution is optimized through strict boundaries. A Page performs only logic, validation, and computation. It does not load global environments, UI frameworks, or dynamic layout components. The Page returns only the content fragment and a minimal context array. This separation ensures that the Page runtime remains compact and that data processing costs remain local to that Page, regardless of how complex other Universes may be.

Layouts further reinforce performance efficiency. Because Layouts are pure render functions without business logic, they apply only static structure, shared CSS/JS bundles, and metadata. They do not invoke additional queries or perform dynamic lookups. Layouts are cached naturally by browsers, reducing repeated downloads and ensuring fast client-side rendering. Their deterministic structure also makes server-side rendering consistently fast.

Shared components in /core/components/ are intentionally designed as pure functions. They accept input, return output, and retain no memory. This eliminates the need for warm-up, object instantiation, or dependency injection. A call to a shared component executes instantly with zero side effects, making them suitable for performance-critical code paths.

Filesystem access is optimized by rigid naming rules. Because file paths are predictable, the framework avoids ambiguous resolution or multi-branch scanning. A layout name resolves to /core/layouts/<name>.php. A Page name resolves to its Universe folder. This ensures that PHP’s opcode cache can store and reuse file paths efficiently. When deployed with OPcache, Origin-Core gains near-zero overhead on file loading, making the runtime extremely fast on production servers.

If a Universe requires further performance enhancement, Origin-Core allows explicit caching through small, controlled mechanisms placed directly at the Page or component level. For example, a Page may implement lightweight memoization or use precomputed lookup tables. Because caching is not baked into the framework, developers avoid the performance pitfalls of global caches that can become stale or inconsistent across Universes.

A minimal example of an optimized shared-component function looks like this:

function geo_distance(float $lat1, float $lng1, float $lat2, float $lng2): float {
    $dlat = deg2rad($lat2 - $lat1);
    $dlng = deg2rad($lng2 - $lng1);
    $a = sin($dlat/2)**2 + cos(deg2rad($lat1))*cos(deg2rad($lat2))*sin($dlng/2)**2;
    return 6371 * 2 * asin(sqrt($a));
}

This function is stateless, deterministic, and runs in constant time. It does not need preparation, configuration, or injected dependencies. Such routines exemplify the performance philosophy of Origin-Core: every operation must be simple, contained, and self-sufficient.

On the rendering side, the use_layout mechanism also contributes to speed. It resolves files using sanitized names and executes them directly without intermediate abstraction. A simplified loader demonstrates this efficiency:

function use_layout(string $name, string $html, array $ctx): string {
    $safe = preg_replace('/[^a-z0-9_]/i', '', $name);
    require_once __DIR__ . "/{$safe}.php";
    $fn = "layout_{$safe}";
    return $fn($html, $ctx);
}

Because this loader performs no dynamic mapping, no DI container activity, and no metadata scanning, its execution cost remains minimal regardless of project size.

Performance in Origin-Core also benefits from the absence of background processes. The model is request-driven: work happens only when needed. There are no daemons, no periodic jobs within the framework, and no resource-consuming orchestration at runtime. This approach minimizes CPU and memory usage and improves predictability under load.

At the database level, Origin-Core encourages Pages to prepare queries explicitly rather than relying on ORM layers that introduce overhead. A Page may execute simple, optimized queries such as:

$stmt = $pdo->prepare("SELECT * FROM users WHERE id = ?");
$stmt->execute([$id]);
$user = $stmt->fetch();

Because the framework imposes no abstractions, developers maintain fine-grained control over database performance and can tune each query as needed.

In large multi-Universe deployments, the performance model ensures isolation. One Universe generating heavy load cannot degrade others because no Universe shares execution state or caching layers. Each request is independent, and overhead is contained. This design allows the system to scale horizontally across multiple workers or servers without cross-Universe interference.

In summary, the Performance Model of Origin-Core emphasizes simplicity, stateless execution, deterministic routing, lightweight rendering, pure shared components, and minimal filesystem resolution. These principles form a foundation that allows even complex multi-Universe applications to remain fast, predictable, and easy to optimize. Instead of relying on massive caching systems or heavy runtime orchestration, Origin-Core achieves performance through architectural clarity and strict boundaries, enabling clean scaling and consistent responsiveness across all environments.
