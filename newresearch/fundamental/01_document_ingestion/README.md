# 01 — Document Ingestion

Archive intake, raw source preservation, page tracking, and external corpus connectors.

## Scope & Responsibilities
- Lossless archival intake of PDFs, monographs, grey literature, DOCX field notes, and tabular datasets (`.pdf.zst` preservation and page metadata).
- Batch dataset loaders and external repository connectors (e.g., XRONOS, Open Context, Nomisma, PeriodO, Zotero).
- Enforcing class-based ingestion policies (e.g., pausing unverified automated ingestion on degraded scans per `desktop/HANDOFF.md`).

## Current State & Gaps
- **Built (`desktop/`):** `ingestion_manager.hpp`, `.pdf.zst` lossless upload pipeline, and page tracking (`PLAN.md`).
- **Built (`experimental/`):** C++20 dataset loaders (`neonet_loader.hpp`, `palaeolithic_loader.hpp`, `xronos_loader.hpp`, `track4_field_notes_loader.hpp`, `batch2_loaders.hpp`, `batch3_loaders.hpp`).
- **Pending:** Unified ingestion connectors for live external APIs (XRONOS, OpenAlex, SciFact, Zotero) wired into the C++20 core.
