# Signal Interpretation and Evidence

## Purpose

This document records the evidence principles for interpreting usage and journey signals. It does not define an implemented analytics method or event schema.

## Observation versus explanation

A future analysis should distinguish:

- **Observed signal:** an event or behavior recorded by a defined source.
- **Derived measure:** a metric calculated from documented observations and definitions.
- **Context:** product, journey, device, timing, or other relevant conditions, where lawfully and appropriately available.
- **Hypothesis:** a possible explanation for a pattern.
- **Validated finding:** an explanation supported by an appropriate evaluation method and evidence.

Do not collapse these categories into a single definitive explanation.

## Interpretation areas

| Area | Evidence-aware framing |
|---|---|
| Friction | A pattern may indicate difficulty or an obstacle; alternative explanations must be considered. |
| Confusion | A pattern may indicate unclear content or interaction; the signal does not prove a user's mental state. |
| Trust | Usage may raise questions about confidence or perceived reliability; trust is not directly observed from an event alone. |
| Fatigue | Repetition, effort, or drop-off may motivate investigation; fatigue is not diagnosed from behavior. |
| Conversion | Requires a clearly defined outcome and measurement window. |
| Abandonment | Requires a defined journey boundary and a defensible distinction between exit, pause, and completion elsewhere. |

## Causality and uncertainty

Correlation does not establish causation. A change in conversion or abandonment may coincide with many factors. Any causal claim requires an appropriate design, assumptions, and evidence; none is selected here.

Future reports should expose uncertainty, missing data, alternative explanations, sample limitations, and the time/context in which an observation was made.

## Privacy and sensitive inference

Before real data is processed, define lawful basis, notice/consent where applicable, purpose limitation, minimization, access, retention, deletion, aggregation, and safeguards against sensitive inference. Avoid individual-level psychological labels or conclusions.

Use synthetic data only in this public repository.
