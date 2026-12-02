# Contradiction Detection Engine

Detects conflicting claims, dates, stratigraphic relations, citation laundering, and post-depositional distortions across the knowledge graph.

## Core Subparts

1. **Stratigraphic & Topological Validator**
   - Harris Matrix directed cycle detection and superposition/interface consolidation.
2. **Chronological & Asymmetric Bound Validator**
   - Date-vs-date clashes, Terminus Post Quem (TPQ) / Terminus Ante Quem (TAQ) bounds, and Material Offset kernels (old-wood, marine reservoir $\Delta R$).
3. **Cross-Modal & Formation (N-Transform) Validator**
   - Visual typology vs. archaeometric provenance conflicts and post-depositional disturbance auditing (bioturbation, floriturbation, cryoturbation/argilliturbation, geochemical leaching).
4. **Citation & Interpretive Conflict Resolver**
   - Eq. 2A Root Lineage Projection against citation laundering and Review-Only flagging for scholarly interpretive divergence.

---

## Deferred Design Notes (To Revisit Later)

- **Evaluation-Time Scale & Framework Reconciliation:** While Fundamental Infra stores lossless structural fields (`raw_match`, `astro_year`, unit/scale tags), dynamic chronological comparisons—such as calibrating raw $^{14}\text{C}$ BP against calendar years (IntCal20 / OxCal CQL2), checking `PeriodO` cultural-period overlap, and applying reservoir/old-wood offsets—should be evaluated here at contradiction time rather than baked permanently into ingestion.
