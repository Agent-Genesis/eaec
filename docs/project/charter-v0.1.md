---
title: "EAEC v0.1 — Project Charter"
id: eaec-charter-v0-1
version: 1.0.0
owner: "Omar El Mountassir"
updated: 2025-10-04
root_freeze: v0.1
classification: "Innovation / Platform"
ssot_uris:
  - "file://~/Projects/experimental/eaec/"
  - "git+https://github.com/<org-or-user>/eaec.git#mirror-pending"
---

## 1) Objectives

Create the foundational nucleus of EAEC (Evolutionary Agentic Engineering Codex): formalize initial TAC tactics,
define architecture, and establish measurement/evolution scaffolds.

## 2) Scope

**IN**:

- Vision
- Principles
- Architecture (4 layers)
- 3 tactic schemas + relationships
- KPI framework + collection templates
- repo + governance setup.

**OUT**: Runtime implementations; plugins; community features; external integrations.

## 3) Roles

- **product_owner**: Omar El Mountassir
- **architect**: Omar El Mountassir
- **lead_implementor**: Claude Code
- **reviewer**: Omar El Mountassir
- **quality_gate**: Omar El Mountassir

### Responsibilities

**Omar**: vision/strategy; architecture approval; root-freeze; quality gates.  
**Claude Code**: implement approved designs; author docs/schemas; set up measurement scaffolds.

## 4) Acceptance Criteria

- **documents**: `vision.md` peer-reviewed; `architecture.md` covers all 4 layers; `principles.md` ≥5 axioms.
- **schemas**: 3 TAC tactics modeled with YAML/JSON schemas; relationships documented; validation rules defined.
- **measurement**: KPI framework; baselines identified; collection templates available.
- **quality**: markdown/yaml/json pass CI; schema validation job green.

## 5) Constraints

Preserve TAC value/structure; no regressions to TAC repo; OS-compatible licensing from day-1; fixed 4-week window.

## 6) Assumptions

TAC principles stable; Claude Code available; no blocking external deps; GitHub available.

## 7) Dependencies

Read-only access to TAC repo; lint/validators; Git/GitHub.

## 8) Risks & Mitigations

- Scope creep (H/M): strict v0.1 scope + parking lot.
- Over-engineering (M/H): docs-first, impl later.
- Perfectionism paralysis (M/H): time-boxed decisions; push to v0.2+.

## 9) Environment

VCS: Git/GitHub • Langs: MD/YAML/JSON  
Tools: markdownlint, yamllint, ajv-cli (JSON Schema), Claude Code.

## 10) Milestones

W1: repo + root-freeze; draft vision/principles.  
W2: architecture; 3 tactic schemas; relationships.  
W3: measurement framework; evolution mechanisms (docs); feedback templates.  
W4: CI green; review; release v0.1.

## 11) Glossary

See `docs/eaec/glossary.md` (living).

## 12) Governance

ADR process active; this charter changes require ADR or minor version bump.
