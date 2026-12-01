# Comparative Analysis of GNN and XGBoost for Blockchain Fraud Detection and CBN AML/KYC Compliance in Nigeria's Fintech Sector

## Project Overview

This repository contains the computational implementation of my MSc Data Science research at Pan-Atlantic University (2025), comparing Graph Neural Networks (GNNs) and XGBoost for transaction risk classification within the context of Nigerian fintech and Anti-Money Laundering/Know-Your-Customer (AML/KYC) requirements.

The study examines how model architecture, anomaly detection and learned decision policies influence classification performance, false-positive burdens and model interpretability.

## Research Objectives

- Compare GNN and XGBoost classification performance using synthetic transaction data.
- Investigate the contribution of anomaly detection and learned decision policies.
- Examine trade-offs between precision, recall and false-positive burdens.
- Explore the implications of model interpretability for financial-sector accountability.
- Identify methodological limitations and directions for future research.

## Dataset and Experimental Setup

A purpose-built synthetic dataset of 30,000 transaction records was constructed to represent selected characteristics of Nigerian blockchain and fintech activity.

The dataset includes features associated with:

- Transaction amounts and frequency.
- Burstiness (sudden spikes in transaction activity).
- Account characteristics and KYC indicators.
- Exchange-cluster membership and mixer usage.
- Stablecoin, mobile-money and central bank digital currency (CBDC) activity.

Approximately 23% of the records were assigned high-risk labels using predefined synthetic risk indicators.

These labels represent constructed suspicion rather than independently verified fraudulent or criminal activity.

The implementation uses a stratified random 60/20/20 training, validation and test partition.

### Graph Representation

For the reported GNN experiment, a k-nearest-neighbour (kNN) graph was constructed from scaled transaction features augmented with an Isolation Forest anomaly score.

- Nodes represent transaction records.
- Edges represent similarity between transaction feature representations.
- Neighbourhood aggregation enables the model to learn from related feature patterns.

The implemented graph is therefore a feature-similarity graph rather than a directly observed wallet-to-wallet transaction network.

Consequently, the reported results do not independently establish the detection of multi-hop laundering chains or actual criminal transaction networks.

## Methodology

### 1. XGBoost

A gradient-boosted tree classifier was trained on engineered transaction features to provide a strong tabular classification baseline.

### 2. Graph Neural Network (GNN)

A graph-based classifier was implemented using neighbourhood aggregation over the k-nearest-neighbour graph to investigate the contribution of feature-similarity relationships to classification performance.

### 3. Anomaly Detection

Isolation Forest was used to generate an additional anomaly score representing unusual patterns within the synthetic transaction data.

### 4. Reinforcement Learning

A Deep Q-Network (DQN)-based decision policy was explored to support cost-sensitive transaction flagging.

The learned policy uses model outputs and anomaly information to make flag-or-pass decisions under a predefined reward structure.

This implementation is an experimental decision layer rather than a validated production system capable of adapting to live financial crime.

### 5. Explainable AI

SHAP-based feature attribution was used in the MSc analysis to examine influential predictors within the XGBoost model.

Feature attribution provides insight into model behaviour but does not independently establish the validity, fairness or regulatory justification of a decision.

## Experimental Results

The following results are drawn from the saved classification reports in the original experimental notebook.

| Model Configuration | Accuracy | High-Risk Precision | High-Risk Recall | High-Risk F1 |
|---|---:|---:|---:|---:|
| XGBoost (Baseline) | 87% | 1.00 | 0.44 | 0.61 |
| GNN (Baseline) | 98% | 0.97 | 0.94 | 0.95 |
| XGBoost + Anomaly Detection + Learned Policy | 99% | 0.98 | 1.00 | 0.99 |
| GNN + Anomaly Detection + Learned Policy | 91% | 0.72 | 1.00 | 0.84 |

### Key Findings

- The baseline GNN achieved stronger classification performance than baseline XGBoost within the synthetic experimental setting.
- Baseline XGBoost achieved high precision but substantially lower recall, missing a considerable proportion of labelled high-risk records.
- The learned decision policy substantially improved XGBoost's recall while maintaining high precision.
- The reported GNN policy configuration increased recall but reduced precision, illustrating a trade-off between detection completeness and false-positive burden.
- SHAP analysis provided feature-level insights into XGBoost's predictions, although further evaluation is required to establish their usefulness for institutional oversight.

These results describe performance against constructed risk labels under the experimental assumptions. They should not be interpreted as estimates of real-world fraud detection accuracy.

## Regulatory and Practical Implications

The findings highlight the importance of evaluating automated financial decision systems beyond predictive accuracy alone.

Financial institutions considering machine-learning approaches to AML monitoring must also examine:

- The validity of training and evaluation labels.
- The balance between missed suspicious activity and unnecessary scrutiny.
- The interpretability and traceability of model outputs.
- The operational consequences of false-positive classifications.
- The institutional procedures available to investigate and correct inappropriate decisions.

A layered monitoring architecture combining tabular classifiers and graph-based methods may warrant further investigation. However, its practical effectiveness, computational requirements and regulatory suitability would need independent validation before deployment.

The present study does not establish compliance with CBN requirements or demonstrate production readiness.

## Limitations

- **Synthetic data:** The dataset does not represent independently observed Nigerian financial transactions.
- **Constructed ground truth:** High-risk labels are derived from predefined indicators, some of which also appear among model predictors. This creates a risk of circular validation.
- **Graph representation:** Feature-similarity edges do not establish actual financial relationships between accounts.
- **Evaluation design:** Random stratified partitioning does not establish temporal generalisation. Potential information leakage through graph construction and preprocessing requires further investigation.
- **Learned decision policy:** The reinforcement learning component is a proof of concept evaluated under simulated conditions.
- **Statistical inference:** The reported classification metrics are descriptive experimental results. Robust inferential claims require independently verifiable evaluation outputs and appropriate statistical procedures.
- **Explainability:** Feature attribution does not establish that a model's underlying assumptions or decisions are justified.
- **Fairness:** The study does not directly measure demographic, geographic or socioeconomic disparities in model errors.
- **External validity:** Independent validation using appropriate real-world evidence is necessary before making operational or regulatory claims.

## Future Research Directions

This research motivates further investigation into the societal consequences of automated fraud detection and financial risk classification, particularly within African digital finance.

Potential research directions include:

- Geographic and socioeconomic disparities in false-positive burdens.
- Algorithmic friction and its implications for meaningful financial inclusion.
- Independent algorithmic auditing under restricted access to sensitive data.
- Synthetic-data fidelity and the reliability of subgroup fairness assessments.
- Institutional oversight, human review and mechanisms for contesting automated financial decisions.

These directions extend the original computational comparison towards broader questions of algorithmic accountability and digital exclusion.

## Repository Structure

- `Code base.ipynb` — Original experimental implementation and saved classification outputs.
- `README.md` — Research overview, methodological clarification, findings and limitations.

## Working Paper

A revised working paper based on this research is available on SSRN:

**Graph Neural Networks versus XGBoost for Blockchain Fraud Detection: A Comparative Evaluation Under Nigerian AML/KYC Compliance Constraints**

Author: Atinuke Adaeze Abson

- [SSRN Working Paper](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7318358)
- DOI: [10.2139/ssrn.7318358](https://doi.org/10.2139/ssrn.7318358)

## Citation

Abson, A. A. (2026). *Graph Neural Networks versus XGBoost for Blockchain Fraud Detection: A Comparative Evaluation Under Nigerian AML/KYC Compliance Constraints*. SSRN Working Paper. https://doi.org/10.2139/ssrn.7318358

## Author

**Atinuke Adaeze Abson**

MSc Data Science, Pan-Atlantic University, Nigeria.

Research interests: Social Data Science, Machine Learning, Algorithmic Accountability, Digital Financial Inclusion and Responsible AI.

[LinkedIn](https://www.linkedin.com/in/atinuke-adaeze-abson-7a56b6255/) | [GitHub](https://github.com/AttyAbson)

## Revision Note

December 2026: The repository documentation has been updated to clarify graph construction, data partitioning, the learned decision policy and the interpretation of experimental findings. The original notebook and saved classification results remain unchanged.

## Disclaimer

This repository documents exploratory academic research. It is not intended as a production fraud-detection system, a regulatory compliance certification or evidence of verified criminal activity.
