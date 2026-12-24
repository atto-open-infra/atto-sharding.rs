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
