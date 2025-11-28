The Caching & Optimization Model in Origin-Core defines how performance improvements are implemented without introducing global state, unpredictable behavior, or cross-Universe interference. Unlike traditional frameworks that include baked-in caching layers, Origin-Core treats caching as an optional, explicit, and strictly controlled tool. This ensures that performance enhancements never compromise architectural clarity or system integrity.

Step 1: No Global Caches
Origin-Core does not provide:
- global cache services,
- memory-resident registries,
- autoloaded cache containers,
- implicit query or ORM caching.

This rule prevents accidental staleness, data leaks, and timing-based inconsistencies across Universes.

Step 2: Explicit Local Caching Only
Caching may only occur:
- inside a Page,
- inside a pure shared component,
- inside a single request lifecycle,
- or inside controlled storage with explicit keys.

Example: simple in-memory memoization within a Page:

static $local = [];
if (!isset($local[$id])) {
    $local[$id] = expensive_computation($id);
}
$result = $local[$id];

This cache remains isolated, predictable, and fully contained.

Step 3: File-Based Micro-Caching (Optional)
For deterministic data that rarely changes, Pages may use file-based micro-caches:

$cacheFile = "/tmp/cache_user_{$id}.json";
if (is_file($cacheFile)) {
    return json_decode(file_get_contents($cacheFile), true);
}

$data = compute_user_data($id);
file_put_contents($cacheFile, json_encode($data));
return $data;

Rules:
- Files must be sandboxed per-Universe.
- Sensitive data must never appear in cache files.
- Cache invalidation must be intentional.

Step 4: Pure Shared Component Optimization
Shared components in /core/components/ remain stateless, but they may include local static memoization to reduce repeated computation:

function geo_fast(float $a): float {
    static $memo = [];
    if (isset($memo[$a])) return $memo[$a];
    return $memo[$a] = sin($a);
}

This preserves purity while reducing runtime cost for repeated calls.

Step 5: Header-Level Optimization
Pages may instruct clients or CDNs to cache static data via headers:

header("Cache-Control: max-age=3600");

Layouts may also include:
- static asset versioning,
- hashed filenames,
- long-term caching policies for CSS/JS.

Step 6: No Server-Side Session Caching
Session data is not cached at the application level. Each request resolves session state from the session backend (files, Redis, etc.). This prevents session desynchronization and unpredictable behavior in multi-server deployments.

Step 7: No Query Caching by Default
Origin-Core does not implement automatic SQL caching. Pages must explicitly choose when to optimize repeated queries. Example:

$stmt = $pdo->prepare("SELECT ...");
$stmt->execute();

If caching is needed, Pages explicitly decide:

function query_with_cache(PDO $pdo, string $sql, array $params): array {
    $key = md5($sql . json_encode($params));
    $file = "/tmp/sql_{$key}.json";

    if (is_file($file)) {
        return json_decode(file_get_contents($file), true);
    }

    $stmt = $pdo->prepare($sql);
    $stmt->execute($params);
    $result = $stmt->fetchAll();

    file_put_contents($file, json_encode($result));
    return $result;
}

This avoids hidden query staleness.

Step 8: Client-Side Rendering Optimization
Because Origin-Core generates stable HTML structures, client-side optimization is naturally achieved through:
- browser caching,
- persistent assets,
- minimized DOM diffs,
- predictable layout placement.

No runtime JavaScript framework is required.

Step 9: Avoid Over-Caching
Caching is allowed but must be justified. Over-caching can cause:
- stale data,
- inconsistent state,
- debugging complexity,
- race conditions.

Pages should benchmark expensive operations before adding caches.

Step 10: Clear Cache Boundaries
Caches must follow these boundaries:

- A cache belongs to one Universe.
- A cache belongs to one context.
- A cache belongs to one data domain.
- A cache must never leak across Universes.

No shared global cache pool is permitted.

Step 11: Performance-Safe Indexing Strategy
Database optimization is achieved through SQL techniques instead of ORM magic:
- proper indexing,
- pagination strategies,
- selective JOIN usage,
- avoiding N+1 patterns through explicit queries.

Origin-Core avoids hiding these details behind abstraction layers.

Step 12: Deployment-Level Optimization
Origin-Core supports external caching layers *outside the framework*, such as:
- CDN caching,
- reverse proxies,
- opcode caching (OPcache),
- HTTP caching layers.

Because Origin-Core is stateless, horizontal scaling with caching layers is naturally safe and predictable.

Final Summary
The Caching & Optimization Model in Origin-Core prioritizes architectural simplicity, clarity, and stability. Caching is optional, explicit, isolated, and fully controlled by the developer. No hidden behavior exists. By enforcing strict boundaries, Origin-Core avoids staleness, cross-Universe contamination, and unpredictable side effects, enabling clean performance optimization across all deployment environments.
