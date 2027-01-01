# AI Algorithm & Model Recommendation Report: Enterprise Customer Churn Prediction (Global Telecom)

> **Source problem statement**: `lab-ai-algorithm-selection/customer-churn-prediction/customer-churn-prediction.md`
> **Skill / reference**: `.agents/skills/ai-algorithm-selector/SKILL.md`, `.agents/skills/ai-algorithm-selector/references/algorithm-taxonomy-and-selection-matrix.md` (§1 Supervised Learning: *Large structured dataset*, *Imbalanced class distribution*; §6 latency and explainability spectra)

---

## 1. Executive Summary

A global telecom provider loses about 18% of its 18 million customers a year. Its retention teams work from manual SQL reports and rules such as "no login for 30 days". These flag customers too late and produce many false positives. The goal is a 90-day churn-risk score that the CRM shows in real time (<500 ms, up to 5,000 predictions/s). Every score must carry a per-customer explanation (SHAP) that customer success can act on. The business target is churn down from 18% to below 14%.

**Recommendation:** use **supervised binary classification with LightGBM (gradient-boosted decision trees)** on about 240 structured features from CRM, billing, usage, support, digital and marketing data. XGBoost is the alternative and a regularised Logistic Regression is the baseline. The matrix maps this scenario directly: a large tabular dataset (>1M rows), mixed types, about 8% missing values, 18% imbalance, a strict latency SLA and a TreeSHAP requirement all point to GBDT. Deep learning is not justified. The data is tabular, GPU capacity is limited, and the 5,000 predictions/s at <500 ms requirement is met comfortably by CPU-served trees. The recommended serving design is nightly batch scoring into Feast/Redis, with a KServe endpoint for the few customers not yet scored, plus TreeSHAP reason codes.

**Expected performance:** realistic ROC-AUC is **0.85–0.90**, with PR-AUC as the operating metric. The stated targets of Precision ≥85% *and* Recall ≥80% *and* AUC >0.90 are probably not achievable together at an 18% base rate. They should be renegotiated into a cost-based operating point (see §10 and §15). **Confidence: Medium-High** on the algorithm choice, **Medium** on hitting the stated metric targets.

---

## 2. Business Problem Analysis

* **Business Objective**: Identify customers likely to churn within 90 days so retention campaigns can intervene early. This reduces revenue loss, acquisition cost and NPS damage.
* **Current Process**: Manual SQL reports, business rules (no login for 30 days), complaints, call-centre escalations and contract-expiry alerts. These are reactive and lagging.
* **Pain Points**: Late detection, many false positives that waste offers, no hidden-pattern discovery, and no per-customer reason for the risk.
* **Expected Outcome**: Churn 18% → <14% (the text also says "at least 20% reduction", which is ≈14.4%, so the two figures are slightly inconsistent). Campaign conversion +25%, CAC −15%, CLV +10%, NPS up.
* **Success Criteria**:
  * *Business*: the KPIs above.
  * *Technical (stated)*: Precision ≥85%, Recall ≥80%, ROC-AUC ≥0.90, latency <500 ms, 99.95% availability, 5,000 predictions/s, weekly retraining, <3% degradation between cycles.
* **Stakeholders**: Customer Success, Marketing, Sales Managers, Support, Executives (primary). Data Science, BI, CRM platform, Mobile app (secondary).
* **Constraints**: GDPR, ISO 27001, SOC 2, RBAC, encryption, audit logging and PII masking. Explainability is mandatory. Limited GPU. Azure-only stack (AzureML, ADLS Gen2, Event Hubs, AKS + KServe, Feast, MLflow, Prometheus/Grafana, GitHub Actions). Annual AI budget is capped at USD 600K.

---

## 3. AI Suitability Assessment

* **Alternatives Considered**:
  | Alternative | Verdict |
  | :--- | :--- |
  | Business rules / SQL (current) | Already in place and failing. With 240 features and interaction effects, rules cannot separate signal from noise. Keep the strongest rules as features and as a baseline. |
  | BI dashboards | Useful for the executive KPI view but not predictive. |
  | Survival / hazard analysis (Cox, RSF) | Viable for "when" questions and a good later extension. It is not needed for a 90-day-window decision. |
  | RAG / GenAI | Not applicable to the core score. Call transcripts could be summarised or embedded later as an optional feature source. |
  | Optimisation (offer allocation) | Complementary. It applies *after* scoring, to choose who gets which offer under a budget (uplift modelling / bandits, see §14). |
* **Why ML Is Recommended**: There is a large volume of labelled history (18M customers, 5 years), a clear binary target, and a measurable financial payoff for each correct early catch. Behavioural signals (usage decay, billing disputes, ticket patterns) interact non-linearly, which is where GBDTs clearly beat static rules.
* **Why ML Is NOT Recommended**: Not applicable. ML is justified. The one caveat is that a churn *score* does not by itself reduce churn; the intervention does. Success depends on campaign design and on measuring lift with holdout groups.

---

## 4. Problem Classification

* **ML Task Category**: Binary classification (churn within 90 days), with calibrated probabilities used as a risk score.
* **Data Modality**: Structured tabular data (about 900M monthly activity records aggregated into about 240 features per customer-snapshot). Call transcripts are unstructured but optional.
* **Learning Paradigm**: Supervised learning.
* **Execution Mode**: Hybrid. Daily batch scoring of all customers into the online store, plus a low-latency real-time API for CRM lookups and on-demand re-scoring.
* **Classification Reasoning**: Historical churn labels exist, the output is a yes/no probability with a fixed horizon, and the inputs are tabular. That makes this classical supervised tabular classification rather than a deep-learning, unsupervised or RL problem.

> **Label definition warning**: "Churned = terminated *or inactive >90 days*" makes the label partly a function of inactivity features. Build the training set as *features observed at snapshot date T → label over (T, T+90d]*, and exclude or lag any inactivity signals that overlap the label window. Otherwise the model leaks the target and the reported AUC will be inflated.

---

## 5. Data Assessment

### Data Type
* Structured tabular, plus aggregated time-series behaviour, with optional text (call transcripts).

### Data Quality
* **Dataset Size**: 18M customers, about 900M monthly activity records. Several hundred GB in the lake; this is well within Spark / AzureML capacity.
* **Features**: About 240 structured features (numeric, categorical and binary) across six domains. Expect several high-cardinality categoricals (device model, plan, region, complaint category).
* **Label Availability**: Fully labelled from history (5 years). Labels for the last 90 days are immature and must be excluded.
* **Missing Values**: Moderate (about 8%), mainly demographics. Missingness is often informative.
* **Class Imbalance**: Moderate, about 18% positive (≈4.5:1). This is mild enough that class weights are usually sufficient and SMOTE is not needed.
* **Outliers**: Billing amounts, roaming and data usage are heavy-tailed. Trees are robust to them, but linear and neural baselines need clipping or transforms.
* **Historical Depth**: 5 years. This covers several seasonal cycles, but also structural shifts in pricing, products and possibly COVID-era behaviour.
* **Overall Data Quality**: **Medium.** The volume is strong. Weak points are duplicate customer records (which must be resolved before the train/validation split, or the same customer appears in both), inconsistent addresses, seasonality and drift.

---

## 6. Recommended Learning Paradigm

* **Selected Paradigm**: Supervised learning (binary classification with gradient-boosted trees), plus post-hoc explainability (TreeSHAP) and probability calibration.
* **Justification**: Rich labelled history, tabular features, a strict latency SLA, a hard explainability requirement, limited GPU and a fixed budget. GBDTs give state-of-the-art accuracy on this data type at CPU cost, with exact, fast TreeSHAP.
* **Alternatives Considered**:
  * *Unsupervised segmentation*: useful for campaign personas, but it does not predict churn. It is usable as an extra feature.
  * *Deep learning (MLP, TabNet, FT-Transformer)*: no consistent gain over GBDT on tabular data, higher cost, and weaker explainability. Rejected.
  * *Sequence models (LSTM/Transformer on monthly activity)*: the GPU budget is limited and the incremental lift is usually small compared with well-built lag and trend features. Defer to a later phase.
  * *Survival analysis*: good complementary view for time-to-churn, but not needed for the core decision.
  * *Uplift / causal modelling*: the right *next* step to decide whom to treat. Out of scope for this first model because it needs randomised campaign data (see §14).

---

## 7. Top Three Algorithms

### Rank 1 (Recommended): LightGBM
* **Model Category**: Gradient-boosted decision trees (histogram-based, leaf-wise growth).
* **Specific Implementation**: LightGBM 4.x (`LGBMClassifier`), exported to ONNX or served through the KServe MLServer / FastAPI runtime, with `shap.TreeExplainer` for reason codes.
* **Why Recommended**:
  * *Business fit and data suitability*: it handles 18M rows × 240 mixed features, native NaN handling (8% missing) and native categorical splits. It is fast enough to retrain weekly in AzureML on CPU clusters.
  * *Performance vs latency*: single-row inference is typically ~1–5 ms, so the 500 ms and 5,000 predictions/s targets are met with a small, horizontally scaled CPU deployment.
  * *Explainability and readiness*: TreeSHAP gives exact, fast, additive per-customer attributions (primary churn drivers) and global importance. Tooling is mature (MLflow flavour, Feast, Evidently, ONNX).
  * Imbalance is handled with `scale_pos_weight` or class weights, which suits the matrix's guidance for imbalanced classes.

### Rank 2 (Alternative): XGBoost (or CatBoost)
* **Model Category**: Gradient-boosted decision trees.
* **Why Alternative**:
  * Switch to **XGBoost** if GPU-accelerated training (`gpu_hist`) becomes available, or if the team needs its more conservative regularisation or its ONNX/Treelite deployment path. Expect near-identical accuracy.
  * Switch to **CatBoost** if high-cardinality categoricals (device model, tariff, region) dominate signal and target-leakage safety matters. It is slower to train on 18M rows.
  * Trade-off vs Rank 1: slightly slower CPU training at this scale and somewhat more tuning effort, for marginal robustness gains. Use it in a **blended ensemble** only if the lift exceeds about 0.5 pt AUC, since an ensemble complicates SHAP.

### Rank 3 (Baseline): Regularised Logistic Regression
* **Model Category**: Generalised linear model (L1/L2 or elastic net) with WoE or target encoding, and a rules-based heuristic as a second floor.
* **Purpose**:
  * Performance floor (the current rule system is the business baseline to beat).
  * Fully transparent model for the governance and compliance conversation.
  * Fast pipeline validation and a leakage sanity check. If a GBDT beats the baseline by an implausibly large margin, investigate leakage.

---

## 8. Algorithm Comparison Table

| Evaluation Dimension | Rank 3 Baseline (Logistic Regression) | Rank 1 Recommended (LightGBM) | Rank 2 Alternative (XGBoost / CatBoost) |
| :--- | :--- | :--- | :--- |
| **Business Fit** | Medium | High | High |
| **Data Suitability** | Medium (needs imputation, scaling, encoding, manual interactions) | High (native NaN, categoricals, non-linear interactions) | High |
| **Expected Accuracy** | ROC-AUC ≈ 0.78–0.82 | ROC-AUC ≈ 0.86–0.90 (PR-AUC ≈ 0.60–0.70 at 18% base rate, *estimate*) | ROC-AUC ≈ 0.86–0.90 (within ±0.5 pt of LightGBM) |
| **Interpretability** | Native (coefficients) | High (TreeSHAP, exact and additive) | High (TreeSHAP) |
| **Scalability** | High | High (distributed / multi-threaded, histogram-based) | High (XGBoost); Medium (CatBoost at 18M rows) |
| **Training Time** | Fast (minutes) | Fast–Moderate (roughly 10–40 min on a multi-core CPU cluster for the full set) | Moderate (XGBoost); Moderate–Slow (CatBoost) |
| **Inference Latency** | < 1 ms | ~1–5 ms per row | ~2–10 ms per row |
| **Computational Cost** | $ | $–$$ (CPU only) | $$ (CPU, optional GPU) |
| **Hyperparameter Complexity** | Low | Medium | Medium (XGBoost); Low–Medium (CatBoost defaults are strong) |
| **Production Readiness** | High | High | High |

*Accuracy figures are planning estimates from typical telecom-churn benchmarks, not measured results. They must be confirmed in Phase 5–8.*

---

## 9. Feature Engineering Recommendations

1. **Missing Value Handling**: Use LightGBM's native NaN handling. Add `is_missing` flags for demographic fields (missingness is informative). Use median imputation only in the logistic-regression baseline.
2. **Encoding**: Use native categorical handling in LightGBM for low and medium cardinality. Use out-of-fold target or frequency encoding for high-cardinality fields (device model, region). WoE encoding for the baseline.
3. **Scaling & Normalisation**: Not required for trees. For the baseline use RobustScaler with log1p on skewed billing and usage features.
4. **Feature Selection**: Remove near-constant and highly collinear features, then prune with SHAP importance plus permutation importance on a *temporal* validation set. Target about 120–180 features in production. Remove sensitive or proxy attributes unless the fairness review approves them.
5. **Feature Creation** (the largest expected gain):
   * *Trend/decay*: 1/3/6/12-month usage, spend and login deltas and ratios (e.g. data usage last 30 days vs trailing 6-month average).
   * *Billing stress*: late-payment count, outstanding-balance ratio, bill-shock (change vs median), discount expiry date.
   * *Lifecycle*: months to contract end, tenure buckets, recent plan or device change, days since last upgrade.
   * *Service experience*: tickets in the last 30/90 days, unresolved tickets, repeat contacts, CSAT trend, network-quality complaints.
   * *Engagement*: app and web session trend, feature adoption, days since last login, campaign response and offer-acceptance history.
   * *Optional text*: sentiment or topic embeddings from call transcripts (Phase 2 only, after PII masking).
6. **Outlier Handling**: Winsorise (1st/99th percentile) billing and usage features for the baseline. Trees are unaffected. Keep extreme values as an explicit flag.
7. **Class Balancing**: `scale_pos_weight` ≈ 4.5 or equivalent class weights, then **probability calibration** (isotonic or Platt on a held-out temporal slice). Avoid SMOTE-NC at this scale because it distorts probabilities and adds cost. Choose the threshold from the cost curve rather than defaulting to 0.5.
8. **Data Augmentation**: Not applicable.
9. **Domain-Specific Processing**:
   * Build snapshot-based training rows (customer × month-end) with a strict point-in-time join via Feast's offline store, so no future information enters the features.
   * Resolve duplicate customer IDs *before* splitting. Split by customer, not by row.
   * Add seasonality features (month, holiday, billing-cycle day) and review stability across regions and products.

---

## 10. Evaluation Metrics

* **Primary Optimisation Metric**: **PR-AUC** (average precision) for model selection, since it is more informative than ROC-AUC at an 18% base rate. Track **ROC-AUC** for the stated KPI.
* **Secondary Metrics**:
  * Precision, Recall and F1/F2 at the chosen threshold.
  * **Lift and capture rate in the top decile(s)**. This is the business-relevant number, because retention budget limits the contact list.
  * Log-loss and Brier score plus a calibration curve (scores are shown to users as probabilities).
  * Expected net retention value at threshold: `TP × (saved CLV × acceptance rate) − (TP+FP) × offer cost`.
  * Fairness across country, age band and product (subject to legal review), and SHAP stability.
  * Serving p95/p99 latency, throughput and availability.
* **Cross-Validation Strategy**: **Temporal (out-of-time) split** with rolling-origin validation, e.g. train on months 1–48, validate on 49–54, and hold out the final 6 months. Group by customer ID so the same customer never appears on both sides. Do not use plain random K-fold, which leaks future behaviour.
* **Hyperparameter Tuning Framework**: Optuna (TPE with pruning) on AzureML sweep jobs, logged to MLflow.

> **Target-realism note**: At an 18% base rate, *Precision ≥85% and Recall ≥80% simultaneously* requires a near-separable problem (ROC-AUC well above 0.95). Published telecom churn models typically land around 0.80–0.90 AUC, partly because churn has non-behavioural causes such as a competitor's offer or relocation. "Accuracy ≥85%" is also weak, since predicting "no churn" for everyone already gives 82%. Recommend agreeing with the business on a **decision-cost operating point** (e.g. recall ≥70% at precision ≥50%, or top-decile lift ≥3×) and tracking the stated targets as stretch goals.

---

## 11. Production Architecture & MLOps

* **Inference Mode**: **Hybrid.**
  * Daily batch scoring of all 18M customers in AzureML / Spark, written to the Feast online store and the CRM. This is the primary path.
  * A KServe real-time endpoint for on-demand re-scoring and fresh-event cases (e.g. after a ticket or plan change), plus TreeSHAP reason codes returned with each score.
  * The CRM reads pre-computed scores and reasons through a cached API. This makes the 500 ms SLA easy to meet and keeps 5,000 predictions/s cheap.
* **Training Mode**: Offline, weekly scheduled retraining on a sliding or expanding window, with a champion/challenger gate. The "daily model refresh" in the statement is read as *daily re-scoring with fresh features*, not daily retraining. This should be confirmed with the business.
* **Feature Store**: Feast (offline store on ADLS Gen2, online store on Azure Cache for Redis). Use point-in-time-correct joins. Event Hubs feeds streaming features such as recent tickets and logins.
* **Model Registry**: MLflow registry (stages: Staging → Production) with model cards and data lineage.
* **Experiment Tracking**: MLflow on AzureML.
* **Model Serving**: KServe on AKS (LightGBM or ONNX runtime). It runs on CPU with HPA autoscaling, a minimum of 3 replicas across availability zones (99.95% target), and a separate explainer step.
* **CI/CD Pipeline**: GitHub Actions for tests, data-contract checks, training pipeline triggers, model validation gates and GitOps deployment to AKS.
* **Monitoring & Drift Detection**: Prometheus + Grafana for latency, error rate and throughput. Azure Monitor for infrastructure. Evidently (or an equivalent job) for PSI / KS feature drift, score drift, calibration and prediction-vs-outcome performance. Outcomes arrive with a 90-day delay, so monitor leading indicators (score distribution, drift) and backfill true performance as labels mature.
* **Deployment Strategy**: Shadow → canary (5–10% of traffic) → full rollout, with automatic rollback. Retention campaigns run with a **randomised control group** so model value and uplift are measurable.
* **Retraining Strategy**: Weekly scheduled, plus drift-triggered retraining (PSI > 0.2 on key features, or a calibration breach). Promotion requires the new model to be no worse than −3% against the champion on the temporal holdout.
* **Security/Compliance**: Private endpoints and VNet isolation, Key Vault, RBAC, encryption at rest and in transit, audit logs, PII masking before feature creation, data minimisation and retention limits, a GDPR lawful-basis and DPIA review, and a documented process for explaining automated decisions. Reason codes should use business-readable labels rather than raw feature names.

---

## 12. Risks and Mitigation

| Risk | Likelihood | Impact | Mitigation Strategy |
| :--- | :--- | :--- | :--- |
| **Target leakage / label overlap** (inactivity-based churn definition, post-churn signals, duplicates across splits) | High | High | Point-in-time feature joins, a strict 90-day label window with feature lags, customer-grouped temporal splits, a leakage review and a baseline sanity check. |
| **Unrealistic metric targets** (P ≥85% and R ≥80% and AUC ≥0.90) | High | Medium | Agree a cost-based operating point and decile-lift targets early. Report both stated and realistic targets. |
| **Data drift** (pricing changes, new products, new countries) | High | Medium | PSI/KS monitoring, weekly retraining, per-country and per-product performance slices. |
| **Concept drift and seasonality** | Medium | High | Rolling temporal validation, seasonal features, drift-triggered retraining, champion/challenger. |
| **Score is not action** (model predicts churn but offers fail, or target customers are unpersuadable) | Medium | High | Randomised holdout, uplift modelling in the next phase, and offer-cost-aware thresholds. |
| **False positives wasting offers / false negatives losing customers** | Medium | High | Cost-sensitive threshold, calibrated probabilities, tiered actions by risk and CLV. |
| **Explainability gap** (SHAP attributions are not causal) | Medium | Medium | Describe SHAP outputs as "associated drivers", map features to business reason codes, and validate with customer-success users. |
| **GDPR / privacy (profiling, automated decisions)** | Medium | High | DPIA, data minimisation, PII masking, human-in-the-loop for actions, audit logs, and exclusion of special-category data. |
| **Bias / fairness** (age, region, proxies) | Medium | Medium | Fairness audit across segments, remove or justify proxy features, and keep model cards. |
| **Delayed or incomplete data pipelines / stale features** | Medium | Medium | Data contracts, freshness SLAs, fallback to last-known score and flagged staleness. |
| **Latency spikes / availability** | Low | Medium | Pre-computed scores plus cache, HPA, multi-zone replicas, ONNX runtime, load tests at 2× peak. |
| **Overfitting** | Medium | Medium | Early stopping, regularisation, temporal holdout, and feature pruning. |
| **Budget overrun** (USD 600K/yr) | Low | Medium | CPU-first design, spot or low-priority AzureML clusters, and right-sized AKS. |

---

## 13. Implementation Roadmap

| Phase | Activities | Duration |
| :--- | :--- | :--- |
| **1. Business Understanding** | Confirm label and horizon, reconcile KPIs (18%→14% vs −20%), agree the operating-point and cost model, define "daily refresh" vs weekly retrain, and agree the holdout campaign design. | 2 weeks |
| **2. Data Collection** | Ingest CRM, billing, usage, support, digital and marketing data into ADLS Gen2. Set data contracts and Event Hubs streams. | 3 weeks |
| **3. Data Preparation** | Deduplicate customer records, standardise addresses, run quality checks, and build the snapshot/label tables (excluding immature labels). | 3 weeks |
| **4. Feature Engineering** | Build the trend, lifecycle, billing and service features. Register them in Feast with point-in-time joins and run the privacy/PII review. | 4 weeks |
| **5. Model Selection** | Business-rule and Logistic Regression baselines, plus LightGBM, XGBoost and CatBoost bake-off on the temporal split. | 2 weeks |
| **6. Training** | Full-data training on AzureML, class weighting, calibration and leakage checks. | 2 weeks |
| **7. Hyperparameter Tuning** | Optuna sweeps, feature pruning and threshold optimisation on the cost curve. | 2 weeks |
| **8. Evaluation** | Out-of-time test, lift analysis, calibration, SHAP validation with users, fairness and GDPR review. | 2 weeks |
| **9. Deployment** | KServe on AKS, batch scoring pipeline, CRM API integration, CI/CD, shadow and canary rollout, and load testing (5,000 predictions/s). | 4 weeks |
| **10. Monitoring** | Drift and performance dashboards, alerting, explainability and executive KPI dashboards. | 2 weeks |
| **11. Continuous Improvement** | Weekly retraining automation, A/B and holdout measurement, uplift modelling, survival models, transcript features and multi-country rollout. | Ongoing |

Indicative total to production: about **24–26 weeks**, with some phases overlapping.

---

## 14. Final Recommendation

Adopt **LightGBM as the production churn model**, with XGBoost or CatBoost as challengers and calibrated Logistic Regression plus the current rules as baselines. Train it on point-in-time-correct Feast features using temporal, customer-grouped validation. Serve it as daily batch scores with a KServe real-time path on AKS, including TreeSHAP reason codes for the CRM. Renegotiate the headline precision/recall targets into a cost-based operating point. Measure impact with randomised holdouts, and plan **uplift modelling** as the next step so retention spend goes to customers who can be persuaded. Together these should be able to deliver the business goal of churn below 14%. The whole design stays CPU-based and well within the USD 600K budget.

---

## 15. Confidence Level

* **Confidence**: **Medium-High** for the algorithm and architecture choice. **Medium** for meeting the stated metric targets.
* **Reasoning**: The problem is a textbook fit for GBDT on tabular data. It is a mature approach with a large labelled dataset, a clear tooling match (Feast, MLflow, KServe, SHAP) and a comfortable latency margin. Confidence in the metrics is lower because the combined P≥85% / R≥80% / AUC≥0.90 targets look ambitious for churn, and the label definition carries leakage risk that only data work can rule out.
* **Key Assumptions**:
  * The 18% is an *annual* churn rate, and the 90-day prediction window has a lower base rate per snapshot. This affects precision at any threshold and must be verified.
  * "Daily model refresh" means daily feature refresh and re-scoring, with weekly retraining.
  * Duplicate customer records can be resolved reliably, and a customer-level ID is available across all systems.
  * Point-in-time feature history is reconstructable for the full 5 years. Where it is not, the training window shrinks.
  * Call transcripts are excluded from v1. GPU use is limited to optional training acceleration.
  * Legal confirms that churn profiling is permitted under GDPR with the stated safeguards, and a retention-campaign holdout group is approved.
