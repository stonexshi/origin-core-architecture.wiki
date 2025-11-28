# Origin-Core — Chapter 4: Shared Components

The Shared Components System is the reusable computation layer of Origin-Core.  
Pages handle request logic, Layouts handle rendering, and Shared Components provide **stateless, deterministic business logic** shared across all Universes.

This chapter explains:

- What Shared Components are
- Directory structure
- Component loader
- Stateless & pure design
- Usage inside Universes
- Best practices
- Real examples

--------------------------------------------------------------------------

## 1. What Are Shared Components?

Shared Components are pure PHP modules stored in `/core/components/`.  
They contain reusable logic such as:

- geo utilities  
- string/number formatting  
- security helpers  
- device detection  
- validators  
- data processing  

Shared Components must follow these principles:

✔ Stateless  
✔ Pure functions  
✔ No HTML output  
✔ No request superglobals  
✔ No dependency on Universes

Examples:

```
/core/components/geo.php
/core/components/format.php
/core/components/security.php
```

--------------------------------------------------------------------------

## 2. Directory Structure

Recommended structure:

```
/core/components/
    ├── geo.php
    ├── time.php
    ├── format.php
    ├── security.php
    └── device.php
```

Each component handles one responsibility.

--------------------------------------------------------------------------

## 3. Component Loader

All components are auto-loaded by `/core/loader.php`:

```php
<?php
declare(strict_types=1);

$files = glob(__DIR__ . '/components/*.php');
foreach ($files as $f) {
    require_once $f;
}
```

This ensures:

- Every Universe can use all components
- No manual includes needed
- Predictable loading order
- Zero boilerplate

--------------------------------------------------------------------------

## 4. Component Design Rules

### ✔ Rule 1 — Stateless  
No global state, no cached memory.

### ✔ Rule 2 — Pure Functions  
Input → Output  
No side effects.

### ✔ Rule 3 — No HTML  
Components must not echo UI.

### ✔ Rule 4 — No Request Superglobals  
Forbidden:
```
$_GET
$_POST
$_SERVER
```

All data must be explicitly passed.

### ✔ Rule 5 — No Universe-Dependent Logic  
Components must not load any `/universes/...` file.

--------------------------------------------------------------------------

## 5. Example Component — Geo Utilities

```php
<?php
declare(strict_types=1);

function geo_country(float $lat, float $lng): ?string
{
    if ($lat === 0.0 && $lng === 0.0) {
        return null;
    }

    // Example logic only
    if ($lat > 10 && $lng > 100) {
        return 'TH';
    }

    return 'US';
}

function geo_distance(
    float $lat1, float $lng1,
    float $lat2, float $lng2
): float {
    $R = 6371;
    $dLat = deg2rad($lat2 - $lat1);
    $dLng = deg2rad($lng2 - $lng1);

    $a = sin($dLat/2)**2 +
         cos(deg2rad($lat1)) *
         cos(deg2rad($lat2)) *
         sin($dLng/2)**2;

    return $R * 2 * asin(min(1, sqrt($a)));
}
```

--------------------------------------------------------------------------

## 6. Example Component — Security Utilities

```php
<?php
declare(strict_types=1);

function sec_token(int $len = 32): string
{
    return bin2hex(random_bytes($len));
}

function sec_hash(string $value): string
{
    return password_hash($value, PASSWORD_ARGON2ID);
}

function sec_verify(string $value, string $hash): bool
{
    return password_verify($value, $hash);
}
```

--------------------------------------------------------------------------

## 7. Using Components Inside Pages

```php
<?php
declare(strict_types=1);

$token   = sec_token();
$country = geo_country(11.1, 102.3);

$title = "Demo Page";
$data = [
    'token'   => $token,
    'country' => $country,
];

require __DIR__ . '/../layouts/main.php';
```

Universes never manually load components; they are auto-loaded globally.

--------------------------------------------------------------------------

## 8. Multi-Universe Sharing

All Universes have access to the same components:

```
/?u=main&p=home
/?u=admin&p=dashboard
/?u=api&p=v1_user
```

Every Universe may call:

```
geo_distance(...)
sec_token(...)
format_bytes(...)
detect_device(...)
```

This keeps Universes clean and focused.

--------------------------------------------------------------------------

## 9. Anti-Patterns (Do NOT do this)

❌ Reading `$_SERVER`, `$_GET`, `$_POST` inside components  
❌ Outputting HTML  
❌ Including Universe layouts  
❌ Running SQL queries here  
❌ Storing global state  
❌ Building UI inside components  

Components = logic only.

--------------------------------------------------------------------------

## 10. Summary

- Shared Components hold reusable logic  
- Located in `/core/components/`  
- Auto-loaded by `loader.php`  
- Stateless, pure, deterministic  
- Universes call them freely  
- Clean separation of concerns  
- Essential for large-scale systems  

--------------------------------------------------------------------------

Next Chapter:  
**Origin-Core — Chapter 5: Request Flow**
