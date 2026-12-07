# Hi, I'm Harrison Martin.

**Biomedical Engineering & Data Science | Stony Brook University**

I'm an undergraduate researcher interested in applied machine learning, computer vision, and reliable data infrastructure. My work combines quantitative research with building end-to-end software and machine learning systems.

## Featured projects

### [Medical Device Telemetry Pipeline](https://github.com/Harrisaint/medical-device-telemetry)

Containerized streaming data pipeline featuring replay-safe ingestion, schema validation, quarantine handling, and transactional hourly analytics. Reconciled 40,000 synthetic events across four local benchmark trials with zero missing or unexpected event IDs and an average batch-completion throughput of approximately 444 events/s. Includes 53 automated test cases and [passing hosted CI](https://github.com/Harrisaint/medical-device-telemetry/actions/runs/47778257367).

*Python · Kafka · PostgreSQL · Airflow · Docker · Streamlit*

### [Cancer Histology Detection — improved source](https://github.com/Harrisaint/Cancer-Histology-Detection/tree/publication/portfolio-source)

End-to-end histopathology image classification using MobileNetV2, FastAPI, and React, with validated image inputs, explicit inference thresholds, SQLite telemetry, and 15 locally passing backend and frontend tests. Historical image-level validation reported AUC of 0.935 and malignant-class F1 of 0.91; patient-independent performance has not been established. The improved source is public but has not been redeployed.

*TensorFlow · FastAPI · React · Computer Vision*

### [Clinical Risk Data Pipeline](https://github.com/Harrisaint/Clinical_Risk_Data_Pipeline)

Cloud-based ETL pipeline for healthcare data processing, cleaning, storage, and analytics using AWS S3 and RDS PostgreSQL.

*Python · AWS · PostgreSQL · Power BI*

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
