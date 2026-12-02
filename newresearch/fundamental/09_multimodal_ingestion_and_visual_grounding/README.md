# 09 — Multimodal Ingestion and Visual Grounding *(Includes OCR)*

Extracting data from scanned monographs, archaeological plates, section drawings, and artifact photography with pixel-level traceability.

## Scope & Responsibilities
- **OCR Sub-Layer:** Dual-pass OCR routing (Tesseract 5.4 + Windows OCR) for degraded 300–600 DPI scanned reports and letterpress plates (`desktop/HANDOFF.md`).
- **Visual Grounding (`CRMdig: D29`):** Storing pixel bounding-box crops (`optical_crop_path`) alongside extracted claims so researchers can verify numeric anomalies directly against the original scanned plate.
- **Artifact Visual Embeddings (`research/12`):** Background segmentation, frozen DINOv2 / SigLIP embeddings on local CPU (ONNX), HDBSCAN density clustering, and human-in-the-loop active learning for typology triage and out-of-distribution anomaly detection.

## Current State & Gaps
- **Built (`desktop/`):** `dual_engine_ensemble.hpp`, `ocr_benchmark_50/` evaluation suite, and lazy `optical_crop_path` plate verification in the Contradiction UI.
- **Designed (`research/12`):** Full specification for the Visual Sorting & Typology Studio.
- **Pending:** Implementing the C++/ONNX visual typology embedding pipeline (`research/12`) and wiring `D29` raster crops into the `experimental/` C++20 spine.
