# PreventaB — Research Methodology

**Author:** Bibash Shrestha  
**Programme:** BSc (Hons) Computing, Leeds Beckett University, delivered at The British College, Nepal  
**Supervisor:** Dr. Rohit Raj Pandey  
**Project:** Production Project (2026)  
**Status:** Undergraduate research; not peer-reviewed.

[Research summary (PDF)](PreventaB_Research_Summary.pdf) | [Research findings](Research_Findings.md) | [Project repository](../README.md)

## 1. Research problem and objectives

PreventaB investigates whether system resource telemetry and event-log severity information can support interpretable computer system failure-risk prediction. The project combines an experimental machine learning pipeline with a monitoring application that communicates risk estimates, explanations and feature-based preventive recommendations.

The objectives were to:

- Investigate existing AIOps, anomaly detection, failure prediction and explainable AI approaches.
- Prepare telemetry and event-log data for binary classification and compare multiple classifiers.
- Examine predictive performance under chronological evaluation and class imbalance.
- Apply SHAP and LIME to interpret model outputs at global and individual-prediction levels.
- Integrate model artefacts into a cross-platform monitoring prototype, with telemetry storage, dashboards, alerts and reports.

Source: original report, pp. 17–23.

## 2. Research and development design

The project used an iterative Agile software development lifecycle rather than a fixed waterfall process. Scrum-style two-week sprints, Kanban task tracking, JAD-style supervisor discussions and Rapid Application Development (RAD) supported experimental iteration and dashboard prototyping. MoSCoW prioritisation was used to organise functional requirements. These are project development practices, distinct from the statistical validation of the classifiers.

Source: pp. 28–30, 46–49.

## 3. Data acquisition and preparation

| Dataset | Role in the project |
| --- | --- |
| Cloud Anomaly Data (Kaggle) | Resource telemetry and anomaly labels |
| Windows Event Log (Kaggle) | Event-log severity information |

The report describes acquisition with KaggleHub and selection of relevant CSV files. Data preparation included timestamp adjustment, metric normalisation to 0–100, binary anomaly-label encoding, median imputation and winsorisation. Windows event-log severities were aggregated into hourly counts; cloud telemetry and log information were merged by hour and host, as described in the methodology.

The combined dataset contains **277,570 records**. The six runtime inputs are:

| Feature | Interpretation |
| --- | --- |
| CPU usage | Processor utilisation |
| RAM usage | Memory utilisation |
| Disk usage | Storage utilisation |
| Critical event count | Aggregated critical events |
| Error event count | Aggregated error events |
| Warning event count | Aggregated warning events |

The target is the binary anomaly/failure label used in the original experiments. The report does not establish that every positive label represents a verified future physical device failure. Dataset version identifiers, join validity and the precise forecast horizon should be confirmed against the notebook before independent replication.

Source: pp. 2, 17–18, 28–29, 31, 51–55.

## 4. Experimental protocol

| Partition | Records | Proportion |
| --- | ---: | ---: |
| Training | 222,056 | 80% |
| Test | 55,514 | 20% |
| Total | 277,570 | 100% |

The report describes a time-indexed chronological split intended to reduce temporal leakage, followed by baseline training and hyperparameter optimisation using `RandomizedSearchCV` with `TimeSeriesSplit`. The literature discussion also mentions `StratifiedKFold`; the implementation section identifies `TimeSeriesSplit` for tuning. This documentation follows the implementation description rather than assuming additional experiments were performed.

Three classifiers were evaluated:

| Classifier | Experimental role |
| --- | --- |
| Logistic Regression | Interpretable linear baseline |
| Random Forest | Non-linear tree ensemble |
| HistGradientBoosting | Histogram-based gradient boosting ensemble |

The report describes scikit-learn pipelines, scaling and class-balanced training settings. Exact per-model hyperparameters, random seeds, fitting order of preprocessing transformations and cross-validation fold boundaries should be verified from the training notebook rather than reconstructed from the prose.

Evaluation included ROC-AUC, average precision, accuracy, precision, recall, F1-score, ROC and precision–recall curves, confusion matrices and threshold analysis. Because failures are rare, accuracy alone was not treated as sufficient evidence of predictive usefulness.

Source: pp. 23, 26, 29, 55, 79–81.

## 5. Explainability and preventive recommendations

SHAP was used to examine global feature importance and local prediction contributions. LIME provided local surrogate explanations for selected individual predictions. The report presents high- and low-risk examples and mean SHAP-based feature risk rankings (Figures 34–37).

A feature-to-action mapping translated important inputs into practical recommendations, such as reviewing memory-intensive applications, freeing disk space or investigating repeated error logs. These are advisory mappings, not experimentally validated causal interventions. SHAP and LIME explain model behaviour; they do not establish the true cause of a failure.

Source: pp. 17–18, 22, 26, 55–59.

## 6. System implementation and validation

```mermaid
flowchart TD
    A[Public telemetry and event-log datasets] --> B[Data cleaning and feature engineering]
    B --> C[Chronological split and model training]
    C --> D[Evaluation and threshold analysis]
    D --> E[Model artefacts and explanation outputs]
    F[Cross-platform telemetry agents] --> G[Django ingestion and PostgreSQL]
    E --> H[Risk inference and recommendations]
    G --> H
    H --> I[Role-based dashboards, alerts and PDF reports]
```

The Jupyter notebook (`PreventaB_ML_Training.ipynb`) produced model artefacts and JSON metadata, feature ordering and recommendation mappings. The Django 5 application used PostgreSQL 17 for data storage, Chart.js for visualisation, psutil for telemetry collection and ReportLab for PDF generation. The report describes authenticated remote ingestion and SMTP email workflows. It also mentions a heuristic fallback when model artefacts are unavailable; a demonstration using fallback scores should not be treated as evidence of ML performance.

Functional and integration testing covered authentication, role-based access, device monitoring, telemetry ingestion, alerts, reporting and mobile access. The report documents Windows 11 local testing, macOS over a local network, and Ubuntu LTS via a tunnel. These demonstrations establish prototype functionality, not independently measured production reliability or cross-platform predictive accuracy.

Source: pp. 24–27, 31, 50–77, 78–79.

## 7. Reproduction and research integrity

To review or reproduce the experiments, inspect the repository's `notebooks/`, `ml_artifacts/`, `agent/` and `requirements.txt` alongside the original report. The following are recommended verification steps, not claims of additional completed work:

1. Record dataset versions, licences, label definitions and the exact join procedure.
2. Verify that preprocessing is fitted only on training data and that all validation splits preserve the appropriate time order.
3. Re-run baseline and tuned models with documented seeds, dependencies and evaluation settings.
4. Select operating thresholds using validation data only, then evaluate on an untouched test set.
5. Preserve the original reported results and label any new experiments separately.

This public-facing methodology excludes participant details, private screenshots, signed forms and credentials. Data redistribution and release of the original academic report require appropriate permissions and confidentiality checks.

## 8. Selected research foundations

The following references are included in the original report's bibliography (pp. 99–102):

- Notaro, P., Cardoso, J. and Gerndt, M. (2021). *A survey of AIOps methods for failure management*. https://doi.org/10.1145/3483424
- Lundberg, S. M. and Lee, S.-I. (2017). *A Unified Approach to Interpreting Model Predictions*. https://arxiv.org/abs/1705.07874
- Ribeiro, M. T., Singh, S. and Guestrin, C. (2016). *“Why Should I Trust You?”: Explaining the Predictions of Any Classifier*. https://doi.org/10.1145/2939672.2939778
- Saito, T. and Rehmsmeier, M. (2015). *The Precision-Recall Plot Is More Informative than the ROC Plot When Evaluating Binary Classifiers on Imbalanced Datasets*. https://doi.org/10.1371/journal.pone.0118432
- Pedregosa, F. et al. (2011). *Scikit-learn: Machine Learning in Python*. Journal of Machine Learning Research, 12, 2825–2830.

**Primary source:** Shrestha, B. (2026). *PreventaB: Explainable AI for Computer System Failures Prediction and Prevention*. Undergraduate Production Project report, Leeds Beckett University / The British College, 257 pages, submitted 11 May 2026. This document is a retrospective summary of the reported work; no new experiments were run for its preparation.
