# 06 — Source and Citation Provenance

Tracing every secondary assertion back to primary empirical measurements to prevent bibliometric echo chambers.

## Scope & Responsibilities
- Separating primary empirical observations (`CRMsci: S4 / S21`) from secondary scholarly citations (`CRMinf: I7 Belief Adoption -> I12 Adopted Belief`) via `J7 is based on evidence from` traversal (`research/02`).
- Preventing circular consensus inflation where 10 papers citing 1 outdated date look like 10 independent proofs.
- Preserving page numbers, primary archive links, and extraction run provenance (`CRMdig: D10 / D14`).

## Current State & Gaps
- **Built (`experimental/`):** Eq. 2A Lineage Overlap Discount Matrix (Root Lineage Projection), verified at `0.000000%` phantom inflation across 8-hop AADR ancient DNA and 25-hop citation DAG benchmarks.
- **Built (`desktop/`):** Literature graph tracking and BibTeX citation generation with page tracking (`export_engine.hpp`).
- **Pending:** Live DOI / Zotero / OpenAlex ingestion wiring so multi-hop citation graphs populate automatically from user libraries.
