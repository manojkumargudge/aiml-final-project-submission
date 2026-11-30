

# AIML Final Project Submission

## Overview

This repository contains both allotted AI/ML engineering projects, including complete tracked source code, machine learning pipelines, architecture documentation, automated tests, deployment configurations, experimental results and demonstration screenshots.

## Project Index

| Project | Description | Documentation |
|---|---|---|
| AIML-01 | Real-Time Financial Fraud Detection Platform | [Project README](AIML-01/README.md) |
| AIML-02 | AI-Assisted Medical Imaging and Diagnosis System | [Project README](AIML-02/README.md) |

---

## AIML-01 — Real-Time Financial Fraud Detection Platform

An end-to-end machine learning platform for real-time financial transaction scoring, fraud detection, analyst review and model monitoring.

### Technology Stack

Python · XGBoost · FastAPI · Apache Kafka · Feast · Redis · PostgreSQL · MLflow · Evidently · Streamlit · Docker · Kubernetes

### System Architecture

Transaction Producer → Apache Kafka → Scoring Consumers → Feast/Redis → XGBoost → PostgreSQL → Streamlit Dashboard

The system also incorporates drift monitoring, model training and model registry workflows.

[Detailed Architecture Diagram](AIML-01/docs/architecture.md)

### Key Features

- Real-time transaction scoring and fraud detection
- Point-in-time feature engineering and leakage prevention
- Fraud alerts and analyst review dashboard
- Model explainability using feature contributions
- Graph neural network experiments for fraud ring exploration
- Model drift detection and retraining workflows
- Kafka retry and dead-letter queue mechanisms
- Automated testing and security scanning
- Docker Compose and Kubernetes configurations

### Performance and Evaluation

| Metric | Documented Result |
|---|---|
| Dataset | IEEE-CIS Fraud Detection |
| Validation PR-AUC | 0.2992 |
| Random baseline PR-AUC | 0.0344 |
| Kafka throughput | 46.83 events/sec |
| Median scoring latency at 5 events/sec | 41 ms |
| Local unit tests passed | 726 |
| Integration tests passed | 44 |

These results correspond to the specific experiments and revisions documented in the original project README. They are not newly measured benchmarks of this combined repository.

The exploratory GNN experiments did not demonstrate improvement over the served XGBoost model under strict temporal evaluation.

### Application Screenshots

**Fraud Detection Dashboard**

![Fraud Detection Dashboard](AIML-01/docs/screenshots/01-overview.png)

**Fraud Alert Queue**

![Fraud Alert Queue](AIML-01/docs/screenshots/02-alert-queue.png)

### Documentation and Deliverables

- [Complete README and installation instructions](AIML-01/README.md)
- [System architecture](AIML-01/docs/architecture.md)
- [API documentation](AIML-01/docs/api.md)
- [Experimental results](AIML-01/docs/results.md)
- [Source code](AIML-01/src)
- [Automated tests](AIML-01/tests)
- [Application screenshots](AIML-01/docs/screenshots)
- [Original GitHub repository](https://github.com/manojkumargudge/real-time-fraud-detection-platform)

---

## AIML-02 — AI-Assisted Medical Imaging and Diagnosis System

An educational medical imaging application supporting chest X-ray classification, CT spleen segmentation, explainable AI and medical image review.

### Technology Stack

Python · PyTorch · MONAI · DenseNet121 · 3D U-Net · Grad-CAM · Orthanc DICOM · FastAPI · PostgreSQL · React · TypeScript · DVC · Docker

### System Architecture

DICOM Studies → Orthanc DICOM Server → Inference Worker → Classification and Segmentation Models → Results Storage → FastAPI → React Imaging Viewer

[Detailed Architecture Diagram](AIML-02/docs/architecture.md)

### Key Features

- Multi-label chest X-ray classification using DenseNet121
- Three-dimensional CT spleen segmentation using 3D U-Net
- Grad-CAM visual explanations
- DICOM image processing and inference
- Patient-level dataset separation
- Interactive React medical imaging viewer
- Image review workflows and audit logging
- Reproducible data versioning using DVC
- Containerized application services
- Automated testing and API documentation

### Datasets

| Dataset | Purpose |
|---|---|
| NIH ChestX-ray14 | Chest X-ray classification |
| Medical Segmentation Decathlon Task09 Spleen | CT spleen segmentation |

### Model Evaluation

- [Classification performance and evaluation](AIML-02/docs/results_v2.md)
- [Segmentation performance and evaluation](AIML-02/docs/results_seg.md)
- [Model limitations](AIML-02/docs/limitations.md)

### Application Screenshots

**Medical Imaging Worklist**

![Medical Imaging Worklist](AIML-02/docs/screenshots/demo_worklist.png)

**Grad-CAM Explanation**

![Grad-CAM Explanation](AIML-02/docs/screenshots/demo_dx_116_cardiomegaly_overlay.png)

**CT Segmentation**

![CT Segmentation](AIML-02/docs/screenshots/demo_ct_spleen_14_slice34_mask.png)

### Documentation and Deliverables

- [Complete README and installation instructions](AIML-02/README.md)
- [System architecture](AIML-02/docs/architecture.md)
- [API documentation](AIML-02/docs/api.md)
- [Requirement verification and evidence](AIML-02/docs/brief-evidence.md)
- [Source code](AIML-02/src)
- [React frontend](AIML-02/frontend)
- [Training notebooks](AIML-02/notebooks)
- [Automated tests](AIML-02/tests)
- [Application screenshots](AIML-02/docs/screenshots)
- [Trained model checkpoints](https://github.com/manojkumargudge/medical-imaging-ai/releases/tag/v1.0-models)
- [Original GitHub repository](https://github.com/manojkumargudge/medical-imaging-ai)

---

## Installation and Execution

Clone this repository using:

`git clone https://github.com/manojkumargudge/aiml-final-project-submission.git`

Navigate to the repository:

`cd aiml-final-project-submission`

### AIML-01

Navigate to the fraud detection project:

`cd AIML-01`

Follow the [AIML-01 setup guide](AIML-01/README.md) for dependency installation, dataset preparation, model training, environment configuration, Docker Compose and testing.

### AIML-02

From the submission repository root, navigate to:

`cd AIML-02`

Follow the [AIML-02 setup guide](AIML-02/README.md) for dependency installation, model checkpoint downloads, dataset preparation, environment configuration and Docker Compose.

Both projects are independently executable.

Large datasets and externally hosted model artifacts are not duplicated in this repository. The individual project documentation provides instructions for obtaining them.

## Testing and Reproducibility

Both projects include automated tests, dependency specifications, configuration files and documented experimental evidence.

Original GitHub Actions workflows are preserved within the respective project folders. Historical CI results are available in the original repositories. Nested workflows do not automatically execute in this combined repository.

## Deployment Status

Both projects support documented local demonstrations using Docker Compose. AIML-01 also includes Kubernetes deployment configurations.

Public production deployment is not claimed. Additional production qualification work remains in the original repositories.

## Submission Provenance

Both stable main branches were imported using Git subtree without squashing their commit histories.

| Project | Imported Commit SHA |
|---|---|
| AIML-01 | 6f1a39f018e4c8f5bb11f9c4b051ba73d6467094 |
| AIML-02 | ee7e4d4b003d19ff67b8738ef2fe36dda4439327 |

The original repositories remain independently maintained.

## Disclaimer

The medical imaging project is intended for educational and research demonstration only. It is not intended for clinical use.

## Author

**Manojkumar Gudge**

GitHub: https://github.com/manojkumargudge
