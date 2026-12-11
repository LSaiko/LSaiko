# Hi, I'm LSaiko

I build medical-device AI/ML and the regulatory tooling around it: deep-learning models for clinical imaging, plus the FDA/ISO documentation, validation and QA automation that gets them through design controls.

Portfolio: https://lsaiko.github.io/

## Featured projects

**Imaging AI**
- [thoravis](https://github.com/LSaiko/thoravis) - multi-label chest X-ray classifier (ViT-B/16, CLAHE, Grad-CAM) on NIH ChestX-ray14.
- [Reti-ves-seg](https://github.com/LSaiko/Reti-ves-seg) - retinal vessel segmentation on DRIVE (CLAHE + Frangi U-Net, F1 0.833 inside FOV), served via FastAPI.
- [MicroCC](https://github.com/LSaiko/MicroCC) - YOLOv8 nucleus detection for counting cells in fluorescence microscopy.
- [P-XDD](https://github.com/LSaiko/P-XDD) - dental X-ray pathology detector. In progress: scaffold only, no trained weights yet.

**Regulatory tooling**
- [SaMD-Val-Kit](https://github.com/LSaiko/SaMD-Val-Kit) - generates SaMD validation packages (IQ/OQ/PQ, ISO 14971, IEC 62304, SBOM).
- [sop-review-tool](https://github.com/LSaiko/sop-review-tool) - AI-assisted preliminary 21 CFR 820 SOP gap analysis.
- [foremode](https://github.com/LSaiko/foremode) - AIAG-VDA 2019 pFMEA generator suite mapped to ISO 13485 / ISO 11607.

**Public health**
- [contagionwatcher](https://github.com/LSaiko/contagionwatcher) - U.S. disease surveillance dashboard on CDC NNDSS data. Work in progress; cloud hosting planned.

## Tech stack

Python, PyTorch, YOLOv8, U-Net / ViT / ResNet / EfficientNet, Grad-CAM, FastAPI, Gradio, openpyxl, GitHub Actions, Docker. Standards: 21 CFR 820, IEC 62304, ISO 14971, ISO 13485.

## Reach me

Open an issue or discussion on any repo above, or follow me here on GitHub.
