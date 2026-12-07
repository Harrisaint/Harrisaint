# Hi, I'm Harrison Martin.

**Biomedical Engineering & Data Science | Stony Brook University**

I'm an undergraduate researcher interested in applied machine learning, computer vision, and reliable data infrastructure. My work combines quantitative research with building end-to-end software and machine learning systems.

## Featured projects

### [Cancer Histology Detection](https://github.com/Harrisaint/Cancer-Histology-Detection/tree/publication/portfolio-source)

End-to-end computer vision application using MobileNetV2, FastAPI, and React. Features validated image processing, explicit inference thresholds, statistical input-outlier detection, and SQLite inference monitoring. Verified with 15 passing backend and frontend tests.

Research-only. Historical image-level validation reported AUC of 0.935 and malignant-class F1 of 0.91; patient-independent performance is not established. These locally verified source changes have not been deployed to the existing live demo.

*TensorFlow · FastAPI · React · Computer Vision*

### [Medical Device Telemetry Pipeline](https://github.com/Harrisaint/medical-device-telemetry)

Containerized streaming pipeline for synthetic device telemetry, featuring replay-safe ingestion, schema validation, and transactional hourly analytics. Reconciled 40,000 events across four local benchmark trials at an average batch-completion throughput of approximately 444 events/s, with zero missing or unexpected event IDs. Includes 53 automated tests and [passing hosted CI](https://github.com/Harrisaint/medical-device-telemetry/actions/runs/47778257367).

The throughput measures finite batch completion, not steady-state capacity; the local single-broker setup provides no broker redundancy.

*Python · Kafka · PostgreSQL · Airflow · Docker · Streamlit*

### [Clinical Risk Data Pipeline](https://github.com/Harrisaint/Clinical_Risk_Data_Pipeline)

Batch ETL for vital-sign CSV data from AWS S3 to RDS PostgreSQL, with duplicate removal, median imputation, timestamp parsing, and configurable database loading.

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
