# atto-sharding.rs

Partition ownership and rebalancing. A public, independently adoptable component of [Atto Open Infra](https://github.com/atto-open-infra). Initial design; capabilities are planned, not verified.

## Architecture and interfaces

Define versioned partition maps, routing keys, split/merge and staged transfer. Fence old owners before activating new writers.

Expose typed Rust APIs with explicit errors, versioned data formats and bounded resource consumption. Propagate cancellation and deadlines where applicable.

## Proposed dependencies

- [atto-placement.rs](https://github.com/atto-open-infra/atto-placement.rs)
- [atto-fencing.rs](https://github.com/atto-open-infra/atto-fencing.rs)

No private Atto Infra dependencies. Product-specific management and billing are out of scope.

## Correctness and qualification

No overlapping writable shard ownership; test interrupted cutover. Document failure assumptions, safety and liveness. Add deterministic simulation, negative tests, concurrency tests and formal models where applicable. Publish conformance evidence and distinguish unexecuted tests from passing tests.

## Language policy

Rust first; progressively adopt Atto as compiler and runtime support mature. Atto guest code must be fully AOT compiled and zero-GC capable, with deterministic reclamation and single/multithread parity where applicable.

**Python is blacklisted.** No Python source, scripts, tests, benchmarks, notebooks, generators, build tooling, CI automation or Python runtime/package dependencies. Use Rust, Atto, shell or declarative tooling.

## Roadmap

1. Specify interfaces and invariants.
2. Implement Rust reference and deterministic tests.
3. Qualify failure recovery, resource bounds and interoperability.
4. Add Atto implementations or bindings and compare conformance.

## Contributing

Build instructions will be published when code exists. Use pull requests and identify AI model/flavor in AI-assisted commits and PR metadata. Do not claim production readiness without evidence.

## Mandatory implementation gates

- Define versioned contracts, explicit failure assumptions and compatibility before implementation.
- Atto execution is fully AOT; no interpreter fallback. JIT is limited to optimization and instrumentation. Static and dynamic linking and dispatch are permitted.
- Enforce deterministic reclamation, bounded memory and cancellation cleanup; qualify single-threaded and multithreaded execution where applicable.
- Pin and review dependencies, use least-privilege CI, prohibit secret leakage and require reproducible negative tests.
- Enforce the Python blacklist in CI, including tracked source and build dependencies; documentation alone is not enforcement.
- Record AI model/flavor in commits and PR metadata. Require reviewed changes and explicit evidence before release.

## OpenTelemetry contract

Use the proposed shared [atto-telemetry.rs](https://github.com/atto-open-infra/atto-telemetry.rs) instrumentation API where applicable. Instrument rebalance duration, shard movement and stale epoch rejection. Propagate bounded W3C trace context across asynchronous and remote operations; use span links for durable execution segments. Keep metric labels bounded, redact sensitive data, isolate tenants, and use bounded nonblocking buffers with explicit drop counters. Export via optional OTLP; collector failure must not compromise correctness. Durable security audit records are separate from best-effort telemetry. Qualify disabled instrumentation, exporter failure, overhead and resource bounds. Avoid dependency cycles and private dependencies.
