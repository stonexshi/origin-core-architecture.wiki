The Deployment & Environment Model in Origin-Core defines how the framework remains stable, portable, and predictable across development, testing, staging, and production. Because Origin-Core avoids runtime metadata, global registries, dependency injection containers, and hidden auto-discovery, deployment becomes a simple file-level operation instead of a complex build pipeline. This chapter describes the exact principles and process that ensure a consistent environment regardless of server configuration.

Step 1: Filesystem-Based Deployment
Origin-Core is deployed entirely by copying the filesystem. There is no build step, compilation phase, or framework bootstrap that alters files at runtime. The directory structure under /core, /universes, /modules, /assets, and /env is treated as authoritative. Deploying the application simply means syncing files to a server using rsync, Git, ZIP upload, or direct SSH copy. Because file paths are deterministic, the framework does not need environment variables to resolve locations.

Step 2: Strict Environment Separation
All environment-specific configuration resides inside /env/<mode>.php. Typical modes include:
env/dev.php
env/prod.php
env/test.php

Each file returns a pure PHP array containing:
- database credentials,
- cache settings,
- debug flags,
- asset versioning info,
- feature toggles.

Example:

return [
  'debug' => false,
  'db' => [
    'host' => 'localhost',
    'user' => 'root',
    'pass' => '***',
    'name' => 'app'
  ]
];

The framework loads a single mode at startup, never merges modes and never loads multiple files. This ensures no configuration bleed.

Step 3: Selecting the Active Environment
The environment is chosen by a single constant defined in index.php:

define('OC_ENV', 'prod');

Because the environment cannot change during execution, deployments remain stable and predictable even under load-balanced or multi-node setups.

Step 4: No Environment Logic Inside Pages
Pages cannot inspect the environment, cannot branch on dev vs prod, and cannot embed debug logic. This prevents environment-specific behavior from leaking into business logic.

For example, this is forbidden:

if (OC_ENV === 'dev') {
   echo "Debug info";
}

Instead, debugging must occur in tools, not Pages. This keeps Pages deterministic and prevents production leaks.

Step 5: Asset Environment Strategy
Assets under /assets/ are served directly by the web server. Deployment rules:
- Files are versioned using static names,
- No build pipeline rewrites asset paths,
- No bundler or minifier modifies output at runtime.

A simple version stamp may be appended via ctx:

<script src="/assets/app.js?v=123"></script>

This prevents cache conflicts without complex tooling.

Step 6: Database Migrations
Because Origin-Core does not use ORMs or schema generators, migrations remain explicit. A migration is a SQL file under /migrations/ with a timestamped filename:

20250101_add_users_table.sql
20250103_add_index_order.sql

Deploying a new environment requires:
1) running SQL files manually, or
2) using a simple migration runner script.

This approach eliminates accidental schema drift and unpredictable ORM behavior.

Step 7: Error Mode Differences
In dev mode:
- stack traces may be shown,
- verbose error messages are allowed,
- logging is more detailed.

In prod mode:
- errors are sanitized,
- the Error Layout is used,
- debugging output is fully suppressed.

Because Pages cannot choose which behavior applies, the system avoids inconsistent error surfaces.

Step 8: Deployment Process
A typical deployment sequence is:

1) Pull latest code:
git pull origin main

2) Install dependencies:
composer install --no-dev

3) Apply migrations:
mysql < migrations/*.sql

4) Clear OPcache:
systemctl restart php-fpm

5) Sync assets:
rsync -avz assets/ /var/www/assets/

6) Switch OC_ENV to prod:
define('OC_ENV', 'prod');

This process avoids side effects and ensures instant recovery from rollbacks.

Step 9: Server Requirements
Origin-Core requires only:
- PHP 8.1+,
- PDO extension,
- a writable log directory,
- OPcache for performance.

There are no dependencies on:
- Node.js,
- Redis,
- Supervisor,
- Nginx modules,
- containers.

This makes deployment viable even on shared hosting or lightweight VPS environments.

Step 10: Zero-Downtime Deployment
Because deployment is filesystem-based, zero-downtime deploys are easy:
- deploy to /releases/<timestamp>,
- symlink /current → /releases/<timestamp>,
- reload PHP-FPM,
- remove old releases after a retention period.

No running process is affected by the switch since stateless requests have no memory.

Step 11: Rollback Strategy
Rollback is as simple as:
1) switching the symlink back to a previous release,
2) restoring a backup of the database if migrations were destructive.

Because the framework has no runtime state, old versions run immediately after rollback without additional cleanup.

Step 12: Multi-Server Scaling
All Nodes:
- share the same codebase,
- load the same env/prod.php,
- do not share caches or global state.

Load balancing is trivial:
Node A, B, C all serve independent stateless requests. No coordination needed.

Step 13: Deployment Safety Model
The architecture prevents:
- environment variables leaking into logic,
- dev-mode behavior reaching production,
- cross-node inconsistencies,
- accidental mutation of configuration.

Each environment remains self-contained.

Step 14: Local Development Model
In dev mode:
- errors are visible,
- profiler tools can be added,
- asset changes appear immediately.

Because no compilation or bundle step exists, development is instantaneous.

Step 15: Final Deployment Philosophy
Origin-Core treats deployment as:
- a pure file sync,
- a configuration switch,
- a stateless execution restart.

No runtime magic, no fragile pipelines, no environment surprises.

This ensures stable long-term operations across all Universes and projects built on the framework.
