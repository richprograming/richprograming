# Richard Moura

**Computational Medicine, Biomedical ML & Open Geospatial AI**  
Portfolio & interactive dossiers: **[richprograming.github.io](https://richprograming.github.io)**

Building reproducible machine-learning systems on open scientific datasets—with strict focus on leakage-aware evaluation, probability calibration under domain shift, and honest reporting of failure modes.

---

### Selected Work

| Project | Domain | Summary & Verified Results | Stack |
| :--- | :--- | :--- | :--- |
| **[NEPHROGEN](https://github.com/richprograming/nephrogen)** | Computational Medicine | Retrospective kidney allograft immunobiology workbench across 5 audited NCBI GEO cohorts (`1,420` bulk transcriptomes, `55,267` single cells, `17,115` HGNC genes). Exposes cross-platform linear calibration collapse (`GPL15207 → GPL570`), resolves histology–molecular discordance (`r = +0.859 / −0.780`, `q < 1e-4`), and maps tissue-vs-blood boundaries (`383` genes ≥ `0.80` AUROC in biopsy vs `0` in blood). | Python, FastAPI, Next.js 15, TypeScript, Plotly WebGL |
| **[SARamba](https://github.com/richprograming/saramba)** · [Live](https://richprograming.github.io/saramba/) | Remote Sensing / SAR | NASA Space Apps Challenge 2026 (São Paulo — *Dancing with the SARs*). Uses NASA-ISRO NISAR L-band double-bounce radar to map seasonal *igapó* flooding beneath dense Amazon canopy and 53% Sentinel-2 cloud cover across the Anavilhanas archipelago (11-date timeline & optical×radar slider). | Python, NISAR L-band SAR, Sentinel-2, Web |
| **[cellvs](https://github.com/richprograming/cellvs)** | Biomedical Vision | Frozen pretrained embeddings (`DINOv2`) for microscopy under strict donor-, author-, and compound-disjoint splits: `83/101` (`82%` vs `6%` chance) mechanism-of-action on BBBC021, `57%` top-1 / `83%` top-3 across 29 Wikimedia tissues, `58%` top-1 / `78%` top-3 across 22 GTEx donor-heldout tissues, and `5/8` top-1 on smartphone ocular photos. | Python 3.11, PyTorch, DINOv2, Gradio |
| **[dr-screening](https://github.com/richprograming/dr-screening)** | Medical Imaging | 5-grade diabetic retinopathy classification on APTOS 2019 (`n = 733` validation) using EfficientNet-B0 + Ben Graham preprocessing: **QWK `0.898`**, **Referral AUC `0.986`**, scratch-implemented Grad-CAM verified against manual gradients, ONNX export, FastAPI & Gradio demo. *(Educational; not a medical device.)* | Python, PyTorch, FastAPI, Gradio, ONNX, Docker |
| **[AISeeYou](https://github.com/richprograming/AISeeYou)** | Geospatial AI | Cross-view geolocalization matching street-level Mapillary photos (`CC BY-SA 4.0`) against 100 m OpenStreetMap raster tiles (`25 m` stride, `50 m` retrieval radius, chance-level baseline reported). Open data only. | Python, Computer Vision, OpenStreetMap, Mapillary |
| **[farol](https://github.com/richprograming/farol)** | Legal / FinTech Systems | Hack Brasil 2026. Brazilian tax reform impact radar for accounting firms: ingests client invoices, tracks normative updates, estimates per-client financial impact, and prepares accountant-approved notifications. | TypeScript, Next.js, Convex, WorkOS |

---

### Engineering & Scientific Standards

- **Leakage-Aware Splits:** Donor-disjoint, compound-disjoint, cartridge-aware, and fold-safe preprocessing across every benchmark—never reporting inflated random-split numbers.
- **Beyond AUROC:** Auditing Brier score, Expected Calibration Error (ECE), conformal prediction coverage, and biological confounders (e.g., BKV nephropathy mimicry, glucocorticoid response).
- **Explicit Scope Boundaries:** All biomedical repositories are strictly retrospective or educational research instruments—never clinical diagnostic devices.
- **Reproducible Software:** Typed Python (`mypy --strict`, `ruff`, `pytest`), deterministic configs, provenance manifests, and clean interactive web workbenches.

---

### Core Stack

- **Scientific ML & Data:** Python 3.11, PyTorch, scikit-learn, SciPy, NumPy, pandas, ONNX, Grad-CAM, sparse scRNA-seq matrices, SAR / geospatial pipelines
- **Full-Stack & Visualization:** TypeScript, Next.js, React, FastAPI, Plotly / WebGL, Convex, Docker, GitHub Actions

---

<sub>[richprograming.github.io](https://richprograming.github.io) · [github.com/richprograming](https://github.com/richprograming)</sub>
