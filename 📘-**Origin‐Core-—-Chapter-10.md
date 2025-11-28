10.1 Overview

Shared Components (SCs) are universe-scoped computational units designed to:

encapsulate reusable logic

provide deterministic outputs

avoid side effects

support cross-page interoperability

enable a unified model for input → transform → output

SCs are intentionally more strict than PHP classes and more lightweight than services.

They behave like pure functions with controlled lifecycle, not like controllers.

10.2 Component Structure

Every SC consists of:
/sc/
  ComponentName/
    ComponentName.php       (core logic)
    ComponentName.schema.php (input/output contract)
    ComponentName.test.php   (optional)

The Kernel loads them through an internal registry:
SC::load('UserProfile');
SC::run('RiskScore', $input);

No dynamic include, no eval, no magic autoload.

10.3 Component Contract (Schema)

Each SC defines a strict schema:
class RiskScoreSchema {
    public const INPUT = [
        'ip_class' => 'string',
        'vpn_flag' => 'bool',
        'freq'     => 'int',
        'device'   => 'string|null'
    ];

    public const OUTPUT = [
        'score'    => 'int',
        'level'    => 'string',
        'reasons'  => 'array'
    ];
}

Rules:

Inputs not listed → rejected

Missing required fields → rejected

Unknown outputs → forbidden

Output must match schema type exactly

Schema violations will trigger: Error(U10-SCHEMA-xx)

10.4 Deterministic Execution Model

SCs must not:

mutate global state

access session

write logs themselves

send headers

read env variables directly

query random unless seeded

All SC executions are deterministic: same input → same output

Randomness must be injected by the Kernel (seeded).

10.5 Component Lifecycle

An SC has a 5-step lifecycle:

Step 1 — Resolve

Kernel finds the component by name.

Step 2 — Validate Input

Input is validated against schema.

Step 3 — Instantiate

Component instance is created: $c = new RiskScore($validated);

Step 4 — Execute

Pure compute: $result = $c->compute();

tep 5 — Validate Output

Before returning, output must match schema.

10.6 Internal Communication Protocol

SCs communicate through ports, not direct calls.

Port Types
Port                                        Purpose
input                                      validated input
output                                     normalized result
ctx                                        read-only execution context (RID, universe, locale)
dep                                        registered SC dependencies

Example:
class UserEnrichment {
    public function compute() {
        $geo = $this->dep->run('IPGeo', ['ip_class' => $this->input['ip']]);
        $risk = $this->dep->run('RiskScore', [...]);

        return [
            'geo'  => $geo,
            'risk' => $risk
        ];
    }
}


Direct SC-to-SC calls are forbidden.

Everything must use $this->dep->run() so the Kernel can:

trace

log

isolate

validate dependencies

10.7 Component Locking Rules

To avoid circular logic:

A component cannot depend on itself

SC dependency graph must be acyclic

Kernel statically validates the graph on boot

Dynamic dependency injection is not allowed

If cycle is detected: Error(U10-CYCLE-01)


10.8 Cross-Page Consistency

Pages can attach SC results: $this->useSC('UserProfile');

Rules:

Page cannot mutate SC output

SC output is immutable for the duration of the request

Output may be passed to layout or renderer

SC results can be memoized per request for performance

10.9 Caching Rules

SC caching is deterministic:

must use hash(input + component_name)

cannot cache partial state

must expire on schema change

no disk write unless enabled

default cache is in-memory (request-local)

Cache invalidation fingerprints are generated from: schema_version + component_version + universe_version

10.10 Testing Shared Components

Each SC has optional test spec: sc/ComponentName/ComponentName.test.php


Test rules:

pure inputs → pure outputs

no need for mock sessions

no layout involved

cross-component tests run through the Kernel

Example test:
$result = SC::run('RiskScore', [
    'ip_class' => 'A1',
    'vpn_flag' => true,
    'freq'     => 12,
]);

Expected to match output schema exactly.

10.11 Error Model for SCs

SC failures produce:
Error                         Trigger
U10-IN-01                    invalid input key
U10-IN-02                    type mismatch
U10-SCHEMA-01                output mismatch
U10-DEP-01                   dependency unavailable
U10-CYCLE-01                 circular dependency
U10-EXEC-01                  compute() threw exception
