# ProductBehaviorMesh

**Digital-product behavior intelligence that interprets usage and journey signals to explain friction, confusion, trust, fatigue, conversion, and abandonment and identify experience improvements.**

ProductBehaviorMesh explores how digital-product usage and journey signals can help explain experience patterns and identify opportunities for improvement.

This repository is at the product-discovery and documentation stage. It does **not** establish an implemented analytics platform, event-collection system, tracking SDK, user-profiling capability, or automated intervention.

## Product direction

The bounded concept is interpretation of usage and journey signals in relation to:

- **Friction:** points where a product experience may be difficult or obstruct progress.
- **Confusion:** patterns that may indicate unclear content, controls, or next steps.
- **Trust:** experience signals that may warrant investigation of confidence, reliability, or perceived safety.
- **Fatigue:** patterns that may indicate effort, repetition, or burden during an experience.
- **Conversion:** progression toward a defined product outcome.
- **Abandonment:** interruption or exit before a defined outcome.

These are areas for evidence-based interpretation, not direct measurements of a person's internal state. Trust and fatigue in particular must be treated as hypotheses about experience patterns, not diagnoses or certain inferences about individuals.

## Evidence and interpretation

A usage or journey signal alone does not establish why a person behaved a certain way. A future analysis must distinguish observable events, derived measures, contextual assumptions, alternative explanations, and hypotheses requiring further validation. Correlation must not be presented as causation.

No event schema, measurement definition, analytical method, model, or causal-inference approach is established.

## Current status

The work in this repository is documentation and product discovery. No user tracking, data ingestion, analytics pipeline, experimentation system, recommendation engine, segmentation, profiling, or automated user intervention is implemented or claimed.

No personal or confidential usage data is included in this repository.

See [product overview](docs/product-overview.md), [capability scope](docs/capability-scope.md), [signal interpretation and evidence](docs/signal-interpretation-and-evidence.md), and the [execution specification](docs/EXECUTION-SPECIFICATION.md).

## Product documentation

- [Product overview](docs/product-overview.md)
- [Capability scope and boundaries](docs/capability-scope.md)
- [Signal interpretation and evidence](docs/signal-interpretation-and-evidence.md)
- [Hypothesized workflows](docs/user-journeys.md)
- [Product discovery questions](docs/product-discovery-questions.md)
- [Execution specification](docs/EXECUTION-SPECIFICATION.md)
- [Documentation index](docs/product-documentation-index.md)
- [Product positioning](docs/project-positioning.md)

## Privacy and responsible interpretation

Before real usage data is processed, define lawful basis, notice/consent where applicable, data minimization, purpose limitation, access, retention, deletion, aggregation, and safeguards against sensitive inference. Public examples and tests must use synthetic data only. Do not publish user identifiers, session records, customer data, or confidential product analytics.

## Repository engineering baseline

The inherited engineering baseline and agent-work governance remain available while product requirements are discovered.

- The canonical public Agent Skills catalog is at [.agents/skills/README.md](.agents/skills/README.md).
- Repository-specific agent guidance is in [AGENTS.md](AGENTS.md).
- The inherited Pending Work recovery contract is documented in [docs/architecture/pending-work-recovery.md](docs/architecture/pending-work-recovery.md); it describes repository engineering workflow, not a behavior-intelligence capability.
- The Gateway operation-routing contract is documented in [docs/gateway-operation-routing.md](docs/gateway-operation-routing.md). The central Gateway uses an Issue Inbox; the authenticated GitHub integration can create and read Issues for request transport, so the absence of a dedicated Gateway tool is not a tooling blocker.
- The original template README and positioning are preserved at [docs/bootstrap-template-reference.md](docs/bootstrap-template-reference.md) and [docs/bootstrap-template-positioning.md](docs/bootstrap-template-positioning.md).

## License

This repository is licensed under the MIT License. See [LICENSE](LICENSE).
