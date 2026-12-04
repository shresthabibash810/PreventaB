# PreventaB — Research Findings

**Author:** Bibash Shrestha  
**Project:** Undergraduate Production Project, BSc (Hons) Computing, Leeds Beckett University / The British College, 2026  
**Status:** Undergraduate research; not peer-reviewed.

[Research summary (PDF)](PreventaB_Research_Summary.pdf) | [Research methodology](Research_Methodology.md) | [Project repository](../README.md)

## 1. Executive findings

PreventaB demonstrates the integration of a machine learning experiment, explainability methods and a working system-monitoring application. The experimental results also show that reliable failure prediction remains unresolved with the selected public datasets and six runtime features. The principal achievement is an end-to-end explainable monitoring prototype, not a production-ready failure predictor.

## 2. Experimental results

The original report used 277,570 merged records, with 222,056 training records and 55,514 test records. The tables below reproduce the reported results at their original four-decimal precision (Chapter 8, Tables 5 and 6, p. 79).

### Before hyperparameter tuning

| Model | Accuracy | ROC-AUC | Avg. precision | F1 | Precision | Recall |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Logistic Regression | 0.4990 | 0.5026 | 0.0648 | 0.1061 | 0.0594 | 0.4971 |
| Random Forest | 0.8485 | 0.5404 | 0.0788 | 0.1263 | 0.0964 | 0.1832 |
| HistGradientBoosting | 0.9402 | 0.5419 | 0.0800 | 0.0000 | 0.0000 | 0.0000 |

### After hyperparameter tuning

| Model | Accuracy | ROC-AUC | Avg. precision | F1 | Precision | Recall |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Logistic Regression | 0.4989 | 0.5026 | 0.0648 | 0.1061 | 0.0594 | 0.4971 |
| Random Forest | 0.8206 | 0.5454 | **0.0823** | **0.1309** | **0.0921** | 0.2260 |
| HistGradientBoosting | **0.9402** | **0.5464** | 0.0802 | 0.0000 | 0.0000 | 0.0000 |

Highest tuned recall: Logistic Regression (0.4971). Bold values identify the highest tuned value in the other metric columns, not statistically significant differences.

### Interpretation of the results

- **HistGradientBoosting:** Highest tuned ROC-AUC (0.5464), only 0.0464 above the random-ranking reference of 0.5. Tuning increased ROC-AUC by 0.0045. Its accuracy of 94.02% is misleading in isolation: precision, recall and F1 are zero at the reported operating point.
- **Random Forest:** Highest tuned average precision (0.0823) and F1 (0.1309); tuning increased ROC-AUC by 0.0050 and recall from 0.1832 to 0.2260, at the cost of accuracy and precision.
- **Logistic Regression:** Highest reported recall (0.4971) but low precision (0.0594), illustrating the false-alert burden associated with catching more positives.

The above numerical differences are calculated from the published-in-report tables, not from new experiments. None of these models demonstrates strong discrimination. Confidence intervals and significance tests are not reported in the evaluation tables, so small differences should not be overinterpreted.

## 3. Threshold and explainability findings

Figure 71 (p. 80) compares tuned ROC and precision–recall curves; Figure 72 shows confusion matrices and Figure 73 explores HistGradientBoosting thresholds. These analyses reveal the trade-off between recall and false positives in rare-event classification. The original results should not be confused with performance at an alternative threshold. A verified final operating threshold and corresponding independent test performance would be needed before deployment as a reliable predictor.

Figures 34–37 (pp. 56–59) show SHAP feature importance, local SHAP explanations, LIME explanations and mean SHAP risk-contribution rankings. The displayed global SHAP ranking highlights CPU, RAM and disk metrics more strongly than log-severity counts for the fitted model. This describes model attribution, not a causal relationship or proof that the event-log data are universally uninformative.

The prevention layer uses feature-to-action mappings to turn predictions into advisory recommendations. Its practical usefulness and explanation reliability have not been established through a controlled user study in the reported results.

## 4. Engineering outcomes

The original report evaluates nine major features as successful in its product requirements table (p. 78):

| Feature | Reported outcome |
| --- | --- |
| Metric capture | CPU, RAM and disk monitoring at 30-second intervals |
| Log capture | Severity bucketing, storage and deduplication |
| Risk display | Low, medium and high risk labels and scores |
| Explainability | SHAP/LIME-based explanations |
| Visualisation | Telemetry and risk charts |
| Alerts | Email notification workflows |
| Dark mode | Supported in the interface |
| Reporting | PDF export |
| Recommendations | Feature-based preventive advice |

The implementation and testing chapter also documents role-based administrator and user access, PostgreSQL-backed telemetry, and local/remote agent demonstrations on Windows, macOS and Ubuntu LTS, with mobile browser access. These are functional outcomes reported by the project, not a formal security certification, scalability benchmark or prospective field validation.

## 5. Limitations and threats to validity

**Limitations acknowledged in the original report (pp. 81, 96–98):**

- Rare failures and highly imbalanced public datasets constrain predictive performance.
- The model is not production-ready; richer real-world failure data and improved threshold settings are needed.
- Broader user testing with IT administrators is needed to assess the value of the explanations and recommendations.
- Additional temporal features and more capable log modelling may improve the pipeline.

**Additional questions for future replication (interpretation, not completed research):**

- Are the anomaly labels reliable proxies for actual failures, and what is the prediction lead time?
- Does the cross-source merge preserve meaningful temporal and device relationships?
- Were imputation, scaling, outlier handling and threshold selection restricted to appropriate training/validation partitions?
- Are scores calibrated, and do explanations remain stable across devices, time periods and models?
- How does the model perform on an independent dataset or prospective live failure events?

## 6. Future research directions

The original conclusion proposes real-world data collection and retraining with confirmed failures, additional temporal features (rolling averages, rates of change and time-of-day encoding), LSTM/Transformer log modelling, distributed monitoring, Docker-based reproducibility, Prometheus integration, WebSocket dashboard updates and IT administrator user testing.

A suggested next experiment is to establish a clearly defined prediction horizon and leakage-safe validation protocol, compare against simple baselines, report precision–recall and calibrated risk measures, and assess explanation stability. These are proposed extensions, not results of PreventaB's 2026 evaluation.

## 7. Conclusion

PreventaB demonstrates how an explainable AI monitoring workflow can connect data preparation, model training, feature attribution, application deployment and actionable user-facing information. The results are scientifically useful because they expose the limitations of rare-event prediction rather than concealing them behind high accuracy. Future work should focus on improving predictive validity and measuring the usefulness of the explanations before making production-readiness claims.

**Primary source:** Shrestha, B. (2026). *PreventaB: Explainable AI for Computer System Failures Prediction and Prevention*. Undergraduate Production Project report, Leeds Beckett University / The British College, submitted 11 May 2026. See pp. 2, 51–59, 68–81 and 96–98, especially Tables 4–6 and Figures 34–37, 70–73. All original numerical results above are reproduced from p. 79; no new training or evaluation was performed for this document.
