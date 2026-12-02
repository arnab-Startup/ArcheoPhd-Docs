# 02 — Text and Table Extraction

Structured parsing of prose, multi-column layouts, appendix tables, and scientific discourse stance.

## Scope & Responsibilities
- Extracting structured text chunks and tabular rows from multi-column excavation reports without scrambling column alignment or reading order.
- Preserving footnotes, captions, and cross-page evidence spans.
- Classifying 4-way scientific discourse stance (`Asserted`, `Hedged`, `Refuted`, `Quoted_Third_Party`) mapped to `CRMinf: I6 Belief Value` to prevent negated claims from entering the graph as facts (`research/04`).

## Current State & Gaps
- **Built / Audited:** `desktop/` benchmarked tabular column failure cases (`rajan_p110`) and negative-context exclusions; `research/04` specifies the 4-way discourse stance framework.
- **Pending:** Multi-page archaeological table extraction (merged cells, stratigraphic matrices) with GBNF-constrained 7B LLM fallback and production discourse-stance tagging.
