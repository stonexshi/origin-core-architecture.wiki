# Origin-Core — Chapter 5: Shared Components System

The Shared Components System consists of pure functional computation units used across Universes, Pages, Layouts, and Modules. Shared Components accept structured inputs and return deterministic outputs with no side effects.

Shared Components cannot read or write superglobals, environment variables, filesystem state, or configuration maps. They must avoid IO, randomness, or implicit dependencies. Shared Components must behave identically across machines and environments.

Each Shared Component is a self-contained module providing stable computation primitives such as parsing, formatting, geographic utilities, validators, hashing, normalization, and data transformation.

Shared Components must not depend on request context or runtime execution pipeline. They represent the most stable and reusable architectural layer and must follow absolute purity, deterministic output, and consistent signature rules.
