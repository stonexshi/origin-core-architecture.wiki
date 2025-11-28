The Routing Architecture defines how incoming requests resolve to Universes, Pages, and Layouts. Routing must be deterministic and must not depend on runtime state, concurrency, or time-based factors.

Routing is a static mapping table generated at bootstrap. No dynamic route discovery, mutation, or injection is permitted. The routing system matches request paths, methods, and domain rules to stable handler definitions. Route collisions or ambiguous matches must halt deployment.

Routing cannot depend on user session data, cookies, headers other than Host, or domain overlays not declared at build time. Routing results must be reproducible across environments and deployments.

Route resolution cannot execute business logic, mutate state, or perform IO. It must determine the execution target and hand control to the Page System with normalized parameters.


**Previous:** [Origin-Core — Chapter 5: Shared Components System](./Origin-Core-Chapter-5-Shared-Components-System)  
**Next:** [Origin-Core — Chapter 7: Request Flow](./Origin-Core-Chapter-7-Request-Flow)

