# 04 — Claim & Evidence Extraction

Binding extracted mentions to target entities and constructing verifiable claim-evidence tuples.

## Scope & Responsibilities
- Linking candidate values (dates, dimensions, counts, materials) to the exact archaeological object or stratum (`Sample_ID`, `Lab_Code`, `Age`, `Error`, `Material`, `Stratigraphic_Unit` per `research/04`) without syntactic drift across neighboring numbers.
- Preventing unit loss (e.g., rejecting bare `40` when the source states `40 miles`) and separating extraction (`Step 3`) from attribution (`Step 4`).
- Using local 7B LLM constrained decoding (GBNF grammar) as an untrusted proposal generator strictly audited by deterministic checks.

## Current State & Gaps
- **Built (`desktop/`):** Two-Tier Hybrid Attribution (`candidate_generator.hpp` C++ fast path + `Qwen2.5-7B-Instruct-Q4_K_M.gguf` fallback via `llama.cpp` for ambiguous multi-date clauses).
- **Pending:** Executing the sealed 60-case Step 4 benchmark (`step4_sealed_benchmark.json`), enforcing unit-loss rejection gates, and wiring GBNF-constrained 7B extraction into the `experimental/` C++20 spine.
