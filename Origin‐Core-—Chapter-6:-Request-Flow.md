The Request Flow defines the full lifecycle of an incoming HTTP request inside Origin-Core, ensuring that routing, security, execution, and rendering occur in a deterministic and isolated sequence. Each step is intentionally minimal and strictly ordered so that Universes cannot interfere with one another and so that Pages operate inside a predictable execution boundary. The Request Flow never performs computation on behalf of Universes; it only coordinates the pipeline and delegates logic to the correct components.

1. Bootstrap Phase
When a request reaches Origin-Core, the system begins with a lightweight bootstrap stage. This includes loading configuration values, initializing essential utilities, setting up autoloading, defining global security policies, preparing shared components, and establishing a clean execution environment. No Universe-specific code executes at this stage. The bootstrap ensures that every subsequent operation occurs inside a controlled, sanitized environment.

2. Routing Resolution
After bootstrap, the request enters the routing layer. The router resolves which Page should handle the request by matching URI patterns, HTTP method, and Universe context. Routing is deterministic and contains no business logic. It does not execute Pages; it only identifies them. The router ensures that every Page belongs to the Universe resolved for the current request and prevents cross-Universe access. If no matching Page exists, routing forwards the request to the error-handling flow.

A simplistic conceptual example of routing resolution might resemble:

    $route = $router->resolve($request);
    if (!$route->valid()) {
        return use_layout('error', '<p>Not Found</p>', ['title' => '404']);
    }
    $pageClass = $route->page;

Routing produces a Page entry point but never interacts with data sources or computation.

3. Security Validation
Before a Page is invoked, the Request Flow applies a strict security layer. This includes session validation, CSRF checks for state-changing requests, method validation, rate limiting, authentication requirements, and any Universe-level access policies. If the request fails any validation requirement, the system stops immediately and transfers control to the error pipeline. This step ensures that Pages always run inside a clean and safe environment free from malformed or unauthorized input.

4. Page Execution
Once routing and security succeed, the system instantiates and executes the target Page. A Page performs logic, loads required data, validates input, processes forms, and prepares the content fragment. Pages do not produce full HTML documents; they return only a content string, a layout name, and a sanitized context array. Page execution remains stateless: no global state is shared between requests, and Pages cannot reach into other Universes. A Page may also indicate that it wants to return JSON instead of HTML.

A conceptual Page return example:

    return [
        'layout' => 'base',
        'html'   => $content,
        'ctx'    => ['title' => 'Dashboard', 'lang' => 'en']
    ];

Page execution ends immediately after returning these values.

5. Renderer Coordination
The renderer bridges Pages with the Layout System. It receives the content fragment, layout name, and context array from the Page and invokes use_layout(). The renderer does not interpret logic or modify content; it only coordinates the rendering process. If the Page specifies a JSON response, the renderer bypasses Layouts entirely and outputs JSON.

A simplified conceptual renderer:

    if ($pageOutput['layout'] === 'json') {
        header('Content-Type: application/json');
        echo json_encode($pageOutput['data']);
    } else {
        echo use_layout($pageOutput['layout'], $pageOutput['html'], $pageOutput['ctx']);
    }

The renderer respects the principle of strict responsibility boundaries.

6. Layout Rendering
The Layout System receives the HTML fragment and wraps it in a complete HTML document. Layouts apply metadata, global assets, shared navigation, headers, footers, accessibility attributes, and theming. Layouts do not read request globals, perform computation, embed business logic, or access sensitive information. Their sole responsibility is pure rendering.

Layouts act as the final step before sending output to the client. Pages cannot override layout rules, preventing accidental leakage of internal logic or system details.

7. Response Delivery
After the Layout produces the final HTML document, the system applies output-stage security steps such as setting security headers, validating content-type, enabling compression, enforcing caching rules, and ensuring safe transport. The response is then written to the client. No further processing occurs after this stage, and the request lifecycle is considered complete.

8. Failure Handling
At any stage—routing, security, execution, or rendering—the Request Flow may detect an error. In such cases, the system does not propagate raw exceptions or stack traces. Instead, the flow redirects control to the error-handling pipeline, which uses dedicated error layouts to provide minimal, safe responses. Even catastrophic failures trigger sanitized fallback rendering, ensuring predictable behavior under all conditions.

9. Invariant Flow Structure
The Request Flow enforces a strict invariant: routing leads to Pages, Pages lead to rendering, and rendering leads to Layouts. No layer performs the role of another, and no shortcuts bypass these boundaries. This ensures unchanged behavior across Universes, protects architectural integrity, and allows developers to understand system behavior at a glance.

The Request Flow, through its deterministic sequence and layered isolation, forms the backbone of Origin-Core’s runtime execution model. By cleanly separating routing, security, logic execution, rendering, and delivery, the system provides strong guarantees of stability, predictability, and safety across all Universes.
