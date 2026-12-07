# Hi, I'm Harrison Martin.

**Biomedical Engineering & Data Science | Stony Brook University**

I'm an undergraduate researcher interested in applied machine learning, computer vision, and reliable data infrastructure. My work combines quantitative research with building end-to-end software and machine learning systems.

## Featured projects

### [Cancer Histology Detection](https://github.com/Harrisaint/Cancer-Histology-Detection/tree/publication/portfolio-source)

Computer vision application built with MobileNetV2, FastAPI, and React, with validated image inputs, explicit inference thresholds, statistical input-outlier warnings, and SQLite monitoring. Verified with 15 passing backend and frontend tests.

Research-only. The updated implementation was verified locally and is not yet deployed.

*TensorFlow · FastAPI · React · Computer Vision*

### [Medical Device Telemetry Pipeline](https://github.com/Harrisaint/medical-device-telemetry)

Containerized streaming pipeline for synthetic device telemetry, featuring replay-safe ingestion, schema validation, and transactional hourly analytics. Reconciled 40,000 events across four local benchmark trials at an average batch-completion throughput of approximately 444 events/s, with zero missing or unexpected event IDs. Includes 53 automated tests and [passing hosted CI](https://github.com/Harrisaint/medical-device-telemetry/actions/runs/47778257367).

The throughput measures finite batch completion, not steady-state capacity; the local single-broker setup provides no broker redundancy.

*Python · Kafka · PostgreSQL · Airflow · Docker · Streamlit*

## Research

**IMAGINE Lab — Imaging Informatics for Precision Medicine**

- Benchmarking computational pathology foundation models across different whole-slide imaging scanners.
- Investigating hardware-induced domain shift and model robustness.
- Developing GPU-optimized PyTorch pipelines for large histopathology datasets.

## Open-source contributions

**[Project MONAI — PR #8776](https://github.com/Project-MONAI/MONAI/pull/8776)** — Merged April 2026

Resolved a PyTorch 2.9+ compatibility issue in MONAI's medical imaging utilities involving non-tuple indexing in `compute_shape_offset`.

## Technical skills

| Area | Technologies |
| --- | --- |
| Programming | Python, SQL, Java, R |
| Machine learning | PyTorch, TensorFlow, MONAI, scikit-learn, OpenCV |
| Data engineering & deployment | Kafka, Airflow, PostgreSQL, Docker, FastAPI, AWS |
| Development & testing | Git, Pytest |

---

Stony Brook University · Expected graduation: May 2028
