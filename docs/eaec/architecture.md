# EAEC Architecture (v0.1)

> Four layers, one codex. Documents and schemas now; runtime plugins later.

## Layer 1 — Foundation (Core)

- **Tactics**: 8 TAC tactics as atomic, typed assets (YAML/JSON).
- **Relationships**: depends_on/supports graphs.
- **Metrics**: flow/quality/agentic/reuse categories.
- **Contracts**: validation pre/post‑conditions; fitness functions (spec).

## Layer 2 — Evolution Engine

- **Feedback**: collection templates, issue labels, survey specs.
- **Learning**: pattern recognition (planned), experiment registry.
- **Adaptation**: rules for context‑aware tactic selection (spec).

## Layer 3 — Platform Infrastructure

- **APIs/SDKs**: OpenAPI draft; client stubs (later).
- **Plugins**: spec + template; registry manifest.
- **Governance**: ADRs, RFCs, CI checks, contribution model.

## Layer 4 — Intelligence Amplification

- **Orchestration Patterns**: tactic combo playbooks.
- **Recommendations**: context‑aware prompts/contracts (planned).
- **Optimization**: telemetry‑driven tuning (planned).

### Interfaces

- *Schema Contract*: `codex/tactics/_meta/tactic.schema.json`
- *Validation Path*: CI converts YAML → JSON → AJV validate
- *Governance Path*: ADR + Charter + CI gates
