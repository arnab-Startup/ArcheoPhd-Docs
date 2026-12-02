# Fundamental Infrastructure

Foundational data pipeline, ontological structuring, and epistemic memory substrate supporting ArchaeoPhD's three main intelligence engines (Contradiction Detection Engine, Research Gap Analysis Engine, and Research Assistant).

---

## Agreed Core Components (10-Item Baseline)

1. **[01 — Document Ingestion](01_document_ingestion/README.md)**
   - Archive intake, raw PDF preservation, page tracking, and connectors for external corpora/reference archives.
2. **[02 — Text and Table Extraction](02_text_and_table_extraction/README.md)**
   - Structured extraction of prose, multi-column text, appendices, and complex tabular layouts, including discourse-stance classification (`Asserted`, `Hedged`, `Refuted`, `Quoted_Third_Party`).
3. **[03 — Entity Identification (Canonicalization)](03_entity_identification_canonicalization/README.md)**
   - Mention-level extraction (`Never-Repair` raw span preservation) paired with cross-document alias normalization (e.g., mapping locus, site, and trench variants to canonical IDs) and lifecycle event separation (production vs. use vs. deposition).
4. **[04 — Claim & Evidence Extraction](04_claim_and_evidence_extraction/README.md)**
   - Binding attributes to entities into verified claim-evidence tuples (`Sample–Lab Code–Date–Error–Material–Stratum`) without syntactic drift or unit stripping.
5. **[05 — Ontology-Based Structuring](05_ontology_based_structuring/README.md)**
   - Mapping records to the 4-tier CIDOC CRM family (`E18/A8` physical context, `S4/S21` field/lab measurements, `D10/D29` digital pipeline provenance, `I2/I5/I7` scholarly inference and belief).
6. **[06 — Source and Citation Provenance](06_source_and_citation_provenance/README.md)**
   - Tracing adopted interpretations (`CRMinf: I7`) back to independent primary empirical anchors (`CRMsci: S4/S21`) to prevent citation laundering and consensus inflation.
7. **[07 — Knowledge Graph Construction and Indexing](07_knowledge_graph_and_indexing/README.md)**
   - Building and indexing the stratigraphic DAG (Harris Matrix), claim hypergraph, centrality metrics, and cross-modal links.
8. **[08 — Storage and Retrieval Infrastructure](08_storage_and_retrieval_infra/README.md)**
   - Local compressed persistence (Data Root architecture, Zstd/quantized vectors) and hybrid retrieval (vector similarity + lexical BM25).
9. **[09 — Multimodal Ingestion and Visual Grounding *(includes OCR)*](09_multimodal_ingestion_and_visual_grounding/README.md)**
   - Dual-engine OCR for scanned monographs, raster bounding-box crops (`CRMdig: D29`) for auditability, section drawings, and artifact image embeddings for visual typology.
10. **[10 — Epistemic State & Memory Management](10_epistemic_state_and_memory/README.md)**
    - Tracking confidence/uncertainty (`b, d, u`) via the 3-axis epistemological vector, active compression of routine background records, and $\mathcal{M}_{\text{incub}}$ quarantine for unresolved anomalies.

---

## Deferred Design Questions (To Revisit Later)

Items identified during full-repository review (`PROBLEM_STATEMENT.md`, `V2_COMMERCIALIZATION_BLUEPRINT.md`, `AIRGAP_PRIVACY.md`, `research/01–08`, `desktop/HANDOFF.md`) to finalize later:

1. **Spatio-Temporal & Unit Normalization Split**
   - *Proposal to finalize:* Keep **lossless structural normalization** inside Fundamental Infra (computing `astro_year` alongside untouched `raw_match`, preserving explicit scale/unit tags, and indexing `WGS84` coordinates so Graph Indexing, Gap Analysis, and the Assistant can all query ranges/distances). Keep **dynamic, curve-dependent reconciliation** (calibrating $^{14}\text{C}$ BP $\to$ cal BCE/CE via IntCal20/OxCal, aligning `PeriodO` cultural periods, and testing $\Delta R$/old-wood offsets) inside the **Contradiction Detection Engine** at evaluation time.
2. **Data Sovereignty, Air-Gap & Governance Layer**
   - *Proposal to finalize:* Decide whether to add this as Item #11 in Fundamental Infra or treat it as a mandatory cross-cutting invariant: user-chosen Data Root, cloud-sync leak warnings (OneDrive/Dropbox/iCloud), zero outbound telemetry, CARE/NAGPRA governance, and anti-looting GPS coordinate redaction.
3. **Interoperability & Specialist Solver Middleware**
   - *Proposal to finalize:* Decide whether standard interchange encoders/adapters (`OxCal CQL2`, `Extended Matrix s3dgraphy JSON`, `CIDOC CRM JSON-LD / ECCCH`, `GeoJSON`, `BibTeX/Zotero`) live inside Fundamental Infra or as export modules under the Research Assistant.
