# 08 — Storage and Retrieval Infrastructure

Local compressed persistence, user-controlled storage layout, and hybrid lexical + semantic retrieval.

## Scope & Responsibilities
- **User-Chosen Data Root Architecture:** Keeping libraries, models, and indexes under user control with active cloud-sync leakage detection (OneDrive, Dropbox, iCloud, Google Drive) and missing-drive recovery (`PLAN.md`, `desktop/README.md`).
- High-ratio local compression (`Zstd` text `.zst`, `Int8` quantized vectors `.qvec`) with zero external database servers.
- Hybrid retrieval fusing semantic vector search and lexical BM25 keyword matching (`hybrid_search.hpp`, `lexical_index.hpp`, `vector_index.hpp`).

## Current State & Gaps
- **Built (`desktop/`):** `data_root.hpp`, `storage.hpp`, `vector_index.hpp`, Zstd/Int8 compression, and BM25 hybrid retrieval verified in Phase 1.
- **Built (`experimental/`):** High-throughput in-memory C++20 indexing evaluated at 300k–405k records/sec.
- **Pending:** Persistent disk-backed serialization for the `experimental/` C++20 epistemic core and unified `.archaeophd.json` portable archives.
