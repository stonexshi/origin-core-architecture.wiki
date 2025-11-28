The Asset Pipeline & Front-End Delivery Model in Origin-Core defines how CSS, JavaScript, images, and static resources are organized, versioned, and delivered without relying on heavy bundlers or complex build systems. The framework follows a minimalistic, deterministic, and cache-friendly approach that prioritizes clarity, stability, and performance.

Step 1: Deterministic Asset Locations
Assets live in stable, predictable paths:

/assets/css/
/assets/js/
/assets/img/
/assets/vendor/

Modules may also provide assets under:

/modules/payment/assets/
/modules/analytics/assets/

Layouts load module assets intentionally, ensuring no global pollution.

Step 2: No Build Tools Required
Origin-Core does not require:
- Webpack,
- Vite,
- Laravel Mix,
- npm-based bundlers.

Developers may use them optionally, but the core remains independent and functional without any build steps.

This keeps front-end delivery simple and deployment-friendly.

Step 3: Versioned Asset Strategy
Assets include version query strings or content hashes to ensure safe browser caching:

<link rel="stylesheet" href="/assets/css/base.css?v=3">
<script src="/assets/js/app.js?v=7"></script>

In production, assets may be fingerprinted:

/assets/css/base.83af20.css
/assets/js/app.129f9d.js

Layouts include these paths explicitly, enabling long-term client caching.

Step 4: No Automatic Injection
Origin-Core never auto-injects CSS/JS into Layouts. All asset inclusion is intentional. This prevents:
- hidden dependencies,
- unpredictable front-end behavior,
- module assets loading in wrong Universes.

Step 5: Layout-Level Asset Loading
Layouts control which assets appear in the final document:

function layout_base(string $content, array $ctx): string {
    return "&lt;!doctype html&gt;
&lt;html&gt;
&lt;head&gt;
  &lt;meta charset='utf-8'&gt;
  &lt;link rel='stylesheet' href='/assets/css/base.css'&gt;
&lt;/head&gt;
&lt;body&gt;
  {$content}
  &lt;script src='/assets/js/app.js'&gt;&lt;/script&gt;
&lt;/body&gt;
&lt;/html&gt;";
}

Pages cannot load assets directly. They only return content fragments.

Step 6: Asset Isolation per Universe
Universes may include Universe-local assets:

/universe/shop/assets/shop.css

Layouts decide whether to load Universe assets:

if ($ctx['universe'] === 'shop') {
    echo "&lt;link rel='stylesheet' href='/universe/shop/assets/shop.css'&gt;";
}

This preserves full universe separation.

Step 7: CDN & Reverse Proxy Compatibility
Because Origin-Core uses fixed, deterministic paths:
- CDNs can cache assets aggressively,
- reverse proxies can distribute traffic,
- browsers use long-lived cache entries safely.

Deployments remain predictable across environments.

Step 8: Minimal JavaScript Philosophy
Origin-Core avoids large client-side frameworks by default. JavaScript is optional and applied only where necessary. Advantages include:
- smaller bundles,
- faster rendering,
- fewer dependencies,
- more reliable long-term maintenance.

Apps requiring heavy front-end logic may add their own frameworks within module contexts.

Step 9: Security Rules for Assets
Assets must never:
- include dynamic PHP execution,
- leak secrets via inline scripts,
- embed raw error traces,
- be built from unsafe user input.

Inline scripts are discouraged. External JS files improve security and simplify CSP enforcement.

Step 10: CSP-Compatible Asset Delivery
Layouts may enforce strict Content Security Policies:

&lt;meta http-equiv="Content-Security-Policy" content="default-src 'self'; script-src 'self'; style-src 'self'"&gt;

The deterministic asset layout makes CSP adoption trivial.

Step 11: Image Optimization Strategy
Images live in /assets/img and follow:
- predictable naming,
- optional WebP/AVIF variants,
- optional lazy-loading via client attributes:

&lt;img src="/assets/img/photo.webp" loading="lazy"&gt;

No runtime image processing occurs inside Origin-Core.

Step 12: Optional Module Asset Bundles
Modules may ship self-contained bundles:

/modules/payment/assets/payment.css
/modules/payment/assets/payment.js

Layouts must explicitly load them when module features are active.

Step 13: No Runtime Asset Compilation
Origin-Core does not compile assets at request time. All assets are static, making deployments:
- fast,
- predictable,
- reproducible,
- easy to audit.

Step 14: Deployment Optimization (Optional)
Production environments may use:
- minified CSS/JS,
- gzip or Brotli compression,
- CDN edge caching,
- hashed filenames for invalidation.

These optimizations occur outside the core framework.

Final Summary
The Asset Pipeline & Front-End Delivery Model in Origin-Core prioritizes:
- deterministic paths,
- explicit loading,
- zero automatic magic,
- isolation between Universes,
- stable long-term caching,
- CDN compatibility,
- minimal client-side footprint.

By avoiding complex bundlers and hidden runtime transformations, Origin-Core delivers a clear, maintainable, and high-performance front-end pipeline that remains stable across deployments and easy to extend through modules or Universes.
