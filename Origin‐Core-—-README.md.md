# Origin-Core — Minimal Universe-Based Architecture for PHP

Origin-Core is a lightweight, deterministic PHP architecture designed around the concept of **Universes** — isolated execution environments that share zero logic, zero state, and zero runtime coupling.  
It provides a clean, predictable foundation for building multi-domain, multi-product, and multi-context systems without the weight of traditional frameworks.

Origin-Core focuses on:

- Deterministic routing  
- Stateless execution  
- Pure shared components  
- Strict isolation boundaries  
- Minimal filesystem resolution  
- Zero global state  
- High security and predictable performance  
- Universes that behave like independent micro-apps

This repository contains the full architectural blueprint of the system, including Request Flow, Page System, Layout System, Shared Components, Security Model, and developer guidelines.

---

## 🌌 Architecture Overview

Origin-Core is divided into three major layers:

### **1. Universes**
Independent application contexts.  
Each Universe contains its own Pages, logic, and execution rules.  
No Universe can access another.

```
/universe/
    /alpha/
        pages/
        components/
    /beta/
        pages/
        components/
```

### **2. Core Runtime**
Shared infrastructure used by all Universes.

```
/core/
    router.php
    bootstrap.php
    components/
    layouts/
    security/
```

### **3. Public Interface**
Entry points and static assets.

```
/public/
    index.php
    assets/
```

The architecture guarantees:

- No hidden magic  
- No reflection or scanning  
- O(1) routing  
- Strict boundaries  
- Consistent behavior under load  
- Easy scaling across servers and Universes  

---

## 📚 Full Documentation (Chapters)

The GitHub Wiki contains the complete documentation in 24 chapters:

1. Universe System  
2. Directory Structure  
3. Routing System  
4. Page System  
5. Shared Components System  
6. Layout System  
7. Request Flow  
8. Universe Security Model  
9. Error Handling & Logging  
10. Performance Model  
11. Input Validation Model  
12. Context System  
13. State Boundary Rules  
14. Rendering Pipeline  
15. Component Purity Model  
16. Multi-Universe Orchestration  
17. Database Interaction Principles  
18. Asset & Bundle Model  
19. Deployment Model  
20. Caching & Memoization Strategy  
21. CLI & Tools Model  
22. Testing Model  
23. Extensibility Model  
24. Governance & Contribution Rules  

Each chapter is designed as a **single large block** for easy copy-paste into GitHub Wiki pages.

---

## 🚀 Philosophy

Origin-Core is built on five architectural principles:

1. **Isolation**  
   Universes must never influence each other.

2. **Purity**  
   Shared components must be stateless and deterministic.

3. **Determinism**  
   No dynamic resolution, no magic, no hidden behavior.

4. **Minimalism**  
   Small runtime surface, simple file structure, low overhead.

5. **Predictability**  
   Every request follows the same exact path.

---

## 🧩 Key Features

- Universe-based execution  
- Minimal bootstrap  
- Deterministic router  
- Pure shared components  
- Clean Page → Layout separation  
- Isolated error boundaries  
- Secure context model  
- Predictable performance without caching layers  
- OPCache-optimized filesystem resolution  
- Zero global state  
- Built-in guard rails against accidental coupling  
- High-security rendering pipeline  

---

## 📁 Project Structure

```
origin-core/
├── core/
│   ├── router.php
│   ├── bootstrap.php
│   ├── components/
│   ├── layouts/
│   ├── security/
│   └── renderer.php
│
├── universe/
│   ├── alpha/
│   │   └── pages/
│   └── beta/
│       └── pages/
│
└── public/
    ├── index.php
    └── assets/
```

---

## 🛠 Requirements

- PHP 8.2+  
- OPCache enabled (recommended)  
- Any modern web server (Nginx, Apache, Caddy)

No frameworks required.  
No Composer required.  
No dependencies required.

---

## 🔌 Getting Started

Create a Universe:

```
/universe/demo/pages/home.php
```

Implement a Page:

```php
<?php
return function(array $req): array {
    return [
        'layout' => 'base',
        'html'   => "<h1>Hello World</h1>",
        'ctx'    => ['title' => 'Demo']
    ];
};
```

Define a Layout:

```php
<?php
function layout_base(string $content, array $ctx): string {
    $title = htmlspecialchars($ctx['title'] ?? 'Origin-Core');
    return "<!doctype html>
    <html><head><title>{$title}</title></head>
    <body>{$content}</body></html>";
}
```

Route it:

```php
$ROUTES = [
    '/' => ['universe' => 'demo', 'page' => 'home']
];
```

Done.

---

## 🌐 Deployment

Place `/public` as the webroot and ensure that:

- `index.php` delegates all requests to router  
- `core` and `universe` directories are **not** publicly accessible  
- OPCache is enabled for maximum speed  

Origin-Core is production-safe without extra configuration.

---

## 🔒 Security Model

- No Universe can access another  
- No shared mutable state  
- No dynamic file execution  
- No raw request variables in Layouts  
- Sanitized context model  
- Strict error boundaries  
- CSP-friendly output  
- Stateless-by-design runtime  

Security is structural, not optional.

---

## 🧪 Testing

Origin-Core encourages:

- Pure function testing for shared components  
- Page-level testing with request arrays  
- Layout testing via string comparison  
- Universe isolation tests  

No framework dependency means tests run instantly.

---

## 🧱 Extending

You can safely extend Origin-Core by:

- Adding Universes  
- Adding Pages  
- Adding Layouts  
- Adding pure components  
- Adding new routing rules  

Always avoid global state and cross-Universe logic.

---

## 📜 License

MIT License.

Origin-Core is free for commercial and personal use.

---

## 🧭 Contribution

Pull requests are welcome.  
Please follow the Contribution Governance chapter in the Wiki for structure and guidelines.

---

## 🪐 Summary

Origin-Core is a minimal, deterministic, Universe-based architecture designed for:

- Multi-product platforms  
- Multi-tenant systems  
- Complex domain separation  
- Developers who want full control  
- Teams that prioritize reliability and security  

Its strength comes not from complexity, but from **architectural clarity**.

