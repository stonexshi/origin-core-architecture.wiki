The Configuration & Environment Model in Origin-Core defines how runtime settings, environment variables, and system-level options are loaded and applied without creating global mutable state or introducing hidden dependencies. Configuration is intentionally simple, static, and read-only. This ensures that all Universes operate predictably while maintaining strict separation of concerns.

Step 1: Centralized Environment Loading
Environment variables are loaded once at bootstrap from sources such as:

/core/env.php
.env (optional)
server-level environment variables

Example env loader:

function core_env(string $key, $default = null) {
    static $env = null;
    if ($env === null) {
        $env = require __DIR__ . '/env.php';
    }
    return $env[$key] ?? $default;
}

This ensures configuration is resolved deterministically with no dynamic mutation at runtime.

Step 2: Read-Only Environment Rules
Environment values must remain immutable during request execution. Pages, Universes, and shared components may read configuration, but they cannot change it. This prevents inconsistent behavior or configuration drift.

Step 3: Per-Environment Modes
The system supports multiple high-level modes:

APP_ENV=production
APP_ENV=staging
APP_ENV=development

Mode selection influences:

- error visibility  
- logging verbosity  
- caching behavior  
- security strictness  
- debugging tools availability  

Example usage:

if (core_env('APP_ENV') === 'production') {
    ini_set('display_errors', '0');
}

Step 4: No Global Config Objects
Origin-Core does not use global configuration registries or mutable container objects. All configuration is accessed through static loader functions such as core_env(). This prevents accidental cross-Universe contamination.

Step 5: Lightweight Configuration Files
Configuration files under /core are simple PHP arrays. Example:

return [
    'db_host' =&gt; '127.0.0.1',
    'db_name' =&gt; 'origin',
    'db_user' =&gt; 'root',
    'db_pass' =&gt; '',
];

This keeps configuration fully compatible with opcode caching, improving performance in production.

Step 6: Universe-Specific Configuration
A Universe may define a local config file:

/universe/shop/config.php
/universe/admin/config.php

Pages inside that Universe load it explicitly:

$config = require __DIR__ . '/config.php';

This ensures complete isolation between Universes and avoids shared accidental dependencies.

Step 7: Secure Secrets Management
Secrets such as API keys must never appear in Page code. They belong in environment configuration, not in version-controlled files. During production deployments, secrets may come from:

- server environment variables  
- deployment injectors  
- encrypted secrets files  

Pages may read them via core_env(), ensuring safe boundaries.

Step 8: Deterministic Database Configuration
Database credentials are resolved once at bootstrap. Example:

$pdo = new PDO(
    'mysql:host=' . core_env('DB_HOST') . ';dbname=' . core_env('DB_NAME'),
    core_env('DB_USER'),
    core_env('DB_PASS'),
    [PDO::ATTR_ERRMODE =&gt; PDO::ERRMODE_EXCEPTION]
);

This prevents Universes from altering connection parameters.

Step 9: No Runtime Mutations
Origin-Core strictly prohibits code such as:

core_env('APP_ENV', 'development'); // ❌ not allowed

Configuration is read-only and must not be overwritten.

Step 10: Environment-Based Feature Flags (Optional)
Features may be toggled
