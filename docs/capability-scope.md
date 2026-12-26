# Capability Scope and Boundaries

This document separates the public concept from implementation claims and unresolved decisions.

## Established concept

| Dimension | Evidence-backed scope |
|---|---|
| Domain | Digital products. |
| Inputs at concept level | Usage and journey signals. |
| Interpretation areas | Friction, confusion, trust, fatigue, conversion, abandonment. |
| Intended outcome | Identify experience improvements. |

## Not established

- Target user roles, customer segments, or access-control model.
- Event taxonomy, tracking SDK, instrumentation, data pipeline, or identity resolution.
- Metrics, funnels, journey representation, attribution, or cohort definitions.
- Analytics algorithms, AI models, causal-inference methods, or recommendation logic.
- User-level profiling, sensitive-trait inference, or psychological diagnosis.
- Experimentation, A/B testing, automated personalization, or interventions.
- Product analytics integrations, data sources, vendors, hosting, or architecture.
- Privacy, consent, retention, deletion, aggregation, and security implementation.

## Interpretation boundaries

Usage signals are observations, not proof of intent or cause. Trust and fatigue are especially indirect: treat them as hypotheses about experience patterns requiring appropriate evidence and validation, never as certain claims about an individual.

Do not present correlation as causation or infer sensitive personal characteristics from behavioral traces.

## Privacy boundaries

Before processing real usage data, define lawful basis, notice/consent where applicable, purpose limitation, data minimization, access, retention, deletion, aggregation, and safeguards against sensitive inference. Public examples and tests must use synthetic data only.

## Evidence language

Use **planned** for proposed requirements, **implemented** only when repository code and tests demonstrate behavior, and **verified** only when defined acceptance evidence has passed. Passing software tests does not establish improved user experience or causal impact.
