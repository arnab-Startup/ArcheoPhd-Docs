# 05 — Ontology-Based Structuring

Structuring extracted records onto international heritage semantics (CIDOC CRM family) so observations remain decoupled from interpretations.

## Scope & Responsibilities
- Enforcing the **4-Tier Ontological Model** (`research/08`):
  1. *Physical Reality:* `E18 Physical Thing`, `A8 Stratigraphic Unit`, `A2 Volume`, `A3 Interface` (`AP11` physical contact).
  2. *Field/Lab Measurement:* `CRMsci` `S4 Single Observation`, `S21 Measurement`, `S10 Material Substantial`.
  3. *Digital Pipeline Provenance:* `CRMdig` `D10 Software Execution`, `D29 Annotation Object`.
  4. *Scholarly Argumentation:* `CRMinf` `I2 Belief`, `I4 Proposition Set`, `I5 Inference Making`, `I6 Belief Value`, `I7 Belief Adoption`.
- Guaranteeing stratigraphic revisability (`AP11` immutable physical contact vs. revisable `AP13` temporal ordering + `AP13.2 justified by`).

## Current State & Gaps
- **Specified:** Full 4-Tier schema and 3-Axis Epistemological Vector documented in `research/08_cidoc_crm_ontological_specification/README.md`.
- **Pending:** Full runtime JSON-LD serializer/validator and direct export mapping to the European Collaborative Cloud for Cultural Heritage (ECCCH HDTO).
