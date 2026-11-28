# Richard Moura

Machine learning for medicine, microscopy, satellite radar, and open geospatial data.  
Portfolio: **[richprograming.github.io](https://richprograming.github.io)**

---

### Projects

| Project | Area | Summary & Results | Stack |
| :--- | :--- | :--- | :--- |
| **[NEPHROGEN](https://github.com/richprograming/nephrogen)** | Computational Medicine | Kidney transplant transcriptomics workbench over 5 public NCBI GEO cohorts (`1,420` bulk biopsies/blood, `55,267` single cells, `17,115` HGNC genes). Measures cross-platform linear calibration collapse (`GPL15207 → GPL570`), resolves histology/molecular discordance (`r = +0.859 / -0.780`, `q < 1e-4`), and compares tissue vs. blood (`383` genes ≥ `0.80` AUROC in biopsy vs. `0` in blood). | Python, FastAPI, Next.js 15, TypeScript, Plotly WebGL |
| **[SARamba](https://github.com/richprograming/saramba)** · [Live](https://richprograming.github.io/saramba/) | Satellite Radar (SAR) | Built for NASA Space Apps Challenge 2026 (São Paulo, *Dancing with the SARs*). Uses NASA-ISRO NISAR L-band radar to show seasonal *igapó* flooding under Amazon forest canopy and 53% Sentinel-2 cloud cover in Anavilhanas, with an optical/radar slider and an 11-date timeline. | Python, NISAR L-band SAR, Sentinel-2, Web |
| **[cellvs](https://github.com/richprograming/cellvs)** | Microscopy / Vision | Pretrained `DINOv2` embeddings tested on unseen compounds, authors, and donors: `83/101` (`82%` vs. `6%` chance) drug mechanism of action on BBBC021, `57%` top-1 / `83%` top-3 across 29 Wikimedia tissues, `58%` top-1 / `78%` top-3 across 22 GTEx tissues, and `5/8` top-1 on smartphone photos through a microscope eyepiece. | Python 3.11, PyTorch, DINOv2, Gradio |
| **[dr-screening](https://github.com/richprograming/dr-screening)** | Medical Imaging | 5-grade diabetic retinopathy classification on APTOS 2019 (`n = 733` validation) using EfficientNet-B0 and Ben Graham preprocessing: **QWK `0.898`**, **Referral AUC `0.986`**, Grad-CAM written from scratch and checked against manual gradients, ONNX export, FastAPI, and Gradio demo. *(Educational project, not a medical device.)* | Python, PyTorch, FastAPI, Gradio, ONNX, Docker |
| **[AISeeYou](https://github.com/richprograming/AISeeYou)** | Geospatial Vision | Cross-view geolocalization matching street-level Mapillary photos (`CC BY-SA 4.0`) against 100 m OpenStreetMap tiles (`25 m` stride, `50 m` match radius, chance level reported). Open data only. | Python, Computer Vision, OpenStreetMap, Mapillary |
| **[farol](https://github.com/richprograming/farol)** | FinTech / Web | Built at Hack Brasil 2026. Reads client invoices for Brazilian accounting firms, tracks tax reform rule changes, estimates impact per client in BRL, and drafts alerts for accountant approval. | TypeScript, Next.js, Convex, WorkOS |

---

### How I evaluate models

- **Splits without leakage:** Grouped by donor, author, compound, or cartridge so validation numbers reflect unseen cases rather than sibling images.
- **Calibration and confounders:** Checking Brier score, ECE, conformal coverage, and biological confounders (such as BKV nephropathy and steroid response) alongside AUROC.
- **Clear boundaries:** Biomedical projects include Model Cards and failure-mode notes and are strictly for research or education, never clinical use.
- **Reproducible code:** Typed Python (`mypy --strict`, `ruff`, `pytest`), ONNX exports, Dockerfiles, and CI workflows.

---

### Stack

- **ML & Data:** Python 3.11, PyTorch, scikit-learn, SciPy, NumPy, pandas, ONNX, Grad-CAM, sparse scRNA-seq, SAR / geospatial pipelines
- **Web & Tooling:** TypeScript, Next.js, React, FastAPI, Plotly / WebGL, Convex, Docker, GitHub Actions

---

<sub>[richprograming.github.io](https://richprograming.github.io) · [github.com/richprograming](https://github.com/richprograming)</sub>
