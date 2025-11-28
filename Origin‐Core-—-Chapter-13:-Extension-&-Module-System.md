The Extension & Module System defines how Origin-Core supports additional features, Universes, and reusable logic without modifying the framework core. This model ensures that developers can extend functionality in a controlled, isolated, and predictable manner while preserving the architectural guarantees of Universe boundaries, stateless execution, and pure rendering flows.

Step 1: Strict Core/Extension Separation
The /core directory contains the immutable foundation of the framework. Developers must never modify core files to add features. Instead, new functionality is implemented as external modules stored under:

/modules/feature_x/
/modules/feature_y/

or created as new Universes:

/universe/shop/
/universe/track/
/universe/admin/

This separation ensures forward compatibility and safe upgrades.

Step 2: Module Structure
A module follows a predictable layout:

/modules/payment/init.php
/modules/payment/pages/...
/modules/payment/components/...
/modules/payment/config.php

Each module may define:
- its own Pages
- its own shared components
- its own configuration
- its own assets
- its own initialization logic

Modules cannot override core behavior unless explicitly allowed.

Step 3: Initialization via init.php
A module can register itself using a simple init file:

return [
    'routes' =&gt; [
        '/pay' =&gt; 'payment/payment_page',
    ],
    'components' =&gt; [
        'payment' =&gt; __DIR__ . '/components/payment.php',
    ],
];

Origin-Core loads init.php files during bootstrap, merging module routes and components into the system.

Step 4: Module Routing Rules
Modules contribute Pages but cannot override existing core routes. If a module attempts to redefine a core Page, the framework rejects it:

if (isset($routes[$newRoute])) {
    throw new RuntimeException("Route conflict with core: " . $newRoute);
}

This preserves routing safety and prevents malicious overrides.

Step 5: Component Registration
Modules may expose pure components. These components follow the same purity rules as core components:

function module_payment_create_invoice(array $data): array {
    // compute without global state
}

They are loaded under namespaced identifiers to avoid collisions.

Step 6: Universe-Compatible Extensions
Modules may introduce new Universes, each with isolated Pages and config. For example:

/universe/analytics/
/universe/support/

Each new Universe behaves like a native first-class part of Origin-Core but cannot interfere with other Universes.

Step 7: Asset Isolation
Modules may provide CSS and JS under:

/modules/payment/assets/payment.css
/modules/payment/assets/payment.js

Layouts may load module assets explicitly, but modules cannot inject assets globally or automatically. All asset inclusion must be intentional.

Step 8: Security Boundaries
Modules cannot:
- read core internal variables,
- override core error handling,
- modify core security settings,
- access Universe internals,
- alter configuration at runtime,
- register arbitrary global handlers.

This prevents security breaches caused by third-party addon code.

Step 9: Optional Feature Flags
Modules may use environment flags to enable or disable features safely:

if (core_env('FEATURE_PAYMENT')) {
    load_module('payment');
}

Feature flags must be evaluated only at bootstrap, ensuring consistent behavior across the entire request lifecycle.

Step 10: Upgradable Module Design
Modules must be:
- stateless,
- configuration-driven,
- versioned independently,
- deployable without affecting core functionality.

This allows future updates without breaking existing applications.

Step 11: Extension Points
Origin-Core exposes extension points:

- route registration
- component registration
- Universe creation
- layout overrides (namespaced)
- module-level config injection

Extensions hook into these points but cannot exceed them.

Step 12: Dependency Isolation
Modules cannot depend on each other implicitly. If dependencies exist, they must be declared explicitly in the module init:

'depends' =&gt; ['payment', 'currency'],

The framework ensures dependencies are loaded safely and without cycles.

Final Summary
The Extension & Module System in Origin-Core enables developers to add new features, Universes, components, and logic without modifying the core. Extensions remain isolated, deterministic, and predictable, preserving the stability and security of the platform. Module registration follows strict boundaries, explicit initialization rules, and clear routing and component constraints. This architecture allows the system to grow without sacrificing clarity or maintainability.
