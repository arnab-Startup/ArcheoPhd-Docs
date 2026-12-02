# 03 — Entity Identification (Canonicalization)

Mention-level entity extraction paired with cross-document alias normalization and lifecycle event separation.

## Scope & Responsibilities
- Mention-level extraction enforcing the **Never-Repair** invariant (`raw_match` equals the exact substring in the source text).
- Canonicalizing cross-document naming variants (e.g., reconciling *"Locus 4"*, *"Loc. IV"*, *"Layer 4"*, trench codes, site names, and stratum interfaces) into stable entity IDs.
- Enforcing **Schiffer Event Coreference** (`E_production`, `E_use`, `E_deposition`) and lossless **astronomical year normalization** (`1 BCE = 0`, `N BCE = -(N-1)`), keeping uncalibrated $^{14}\text{C}$ BP explicitly tagged (`UNCALIBRATED_RADIOCARBON_BP`).

## Current State & Gaps
- **Built (`desktop/`):** `entity_extractor.hpp` (Spec v2.0 mention-level extractor for measurements, loci, strata, dates, negative-context filtering, and `astro_year` mapping).
- **Built (`experimental/`):** Stratum-interface consolidation in Batch 2 benchmarks.
- **Pending:** Cross-document alias resolution linking variants across separate PDFs/excavation seasons and automated artifact lifecycle event separation at ingest time.
