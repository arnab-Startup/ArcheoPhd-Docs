# 10 — Epistemic State & Memory Management

Mathematical tracking of belief, uncertainty, taphonomic weight, long-horizon activation, and anomaly quarantine.

## Scope & Responsibilities
- Replacing flat labels with Subjective Logic 4-tuples (`b, d, u, a`) and the **3-Axis Epistemological Vector** $\langle F_{\text{ext}}, G_{\text{evid}}, C_{\text{schol}} \rangle$.
- **Active Memory Compression:** Compressing >85% of routine concordant background records so large corpora do not drown analytical signal.
- **Incubation Quarantine ($\mathcal{M}_{\text{incub}}$) & Cold Recall ($\Delta \mathcal{T}_+$):** Quarantining unresolved anomalies with zero false leaks, retaining long-term reactivity via heavy-tailed power-law decay, and waking buried anomalies when resolving evidence arrives (`experimental/`).
- **Risk-Averse Interrupt Policy:** $\text{CVaR}_{0.25}$ gating to ensure speculative noise stays silent while critical anomalies surface.

## Current State & Gaps
- **Built (`experimental/`):** `memory_consolidation.hpp`, `epistemic_discovery.hpp`, `epistemic_tier2.hpp`, `cross_modal_primitives.hpp` verified across Batches 1–3, real field diaries (0 / 1,000 near-miss false wake-ups), and malformed-input fuzzing.
- **Pending:** Exposing $\mathcal{M}_{\text{incub}}$ buffer controls, state snapshots, and Cold Recall triggers through the frozen C-ABI (`episteme_c_api.h`) and MCP server.
