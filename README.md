# 📊 Datasets Used in DEQ-ZT (Dirichlet-Evidential Quantum-Resilient Zero Trust)

This repository contains the unified multi-cloud telemetry datasets used for the IEEE conference paper:

> **DEQ-ZT: Dirichlet-Evidential Quantum-Resilient Zero Trust Control Loop Framework for Multi-Cloud Environments**

The experimental evaluation integrates heterogeneous telemetry from:
1. CIC-IDS2017 (Network Intrusion Detection Dataset)
2. AWS CloudTrail Logs (Control-Plane Cloud Activity)
3. Synthetic Multi-Cloud Logs (Azure + GCP Audit Events)

All datasets are schema-normalized and harmonized into a unified Parquet-based feature space for evidential risk modeling, cross-cloud generalization, and Zero Trust policy enforcement experiments.

---

# 📁 Dataset Directory Structure
datasets/
├── cic_ids2017/
├── cloudtrail/
├── synth_multicloud/
└── output/



Each dataset plays a distinct role in modeling Zero Trust risk across multi-cloud infrastructures.

---

# 1️⃣ CIC-IDS2017 Standard Dataset (Network Threat Telemetry)

## 📂 Folder
`datasets/cic_ids2017/`

## Source (Canadian Institute for Cybersecurity UNB)
https://www.unb.ca/cic/datasets/ids-2017.html

## 🔍 Description
The CIC-IDS2017 dataset is a widely used benchmark intrusion detection dataset that contains realistic network traffic traces with labeled attack scenarios, including:

- Distributed Denial of Service (DDoS)
- Port Scanning
- Botnet Attacks
- Brute Force Attacks
- Web Attacks (SQL Injection, XSS)
- DoS Hulk / GoldenEye

## 🎯 Purpose in DEQ-ZT
This dataset provides **network-level telemetry** required for detecting:
- Session-level anomalies
- Lateral movement attempts
- Malicious traffic behavior

It enables the evidential ML model to learn packet flow patterns and infer risk from raw network events.

## 📈 Role in Pipeline
Network Flows → Feature Extraction → EDL Evidence → Dirichlet Belief → Risk Score


## 🧠 Research Justification
Represents:
> Network-layer behavioral evidence for Zero Trust policy enforcement and session containment decisions.

---

# 2️⃣ AWS CloudTrail Logs (Cloud Control-Plane Telemetry)

## 📂 Folder
`datasets/cloudtrail/`

## 🔍 Description
AWS CloudTrail logs record control-plane API activities within cloud environments such as:

- IAM role assumptions
- API invocations
- Resource provisioning events
- Privilege escalations
- Unauthorized access attempts
- Console login activities

These logs capture **identity-centric and policy-level behavior** rather than packet flows.

## ☁️ Source of AWS CloudTrail Logs

The AWS CloudTrail logs used in this project are derived from publicly available AWS audit log samples and cloud security telemetry datasets that emulate real-world control-plane activities in AWS environments.
https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-log-file-examples.html

These logs represent typical CloudTrail-recorded events such as:
- IAM role assumptions
- Console login attempts
- API invocations (CreateInstance, AttachPolicy, etc.)
- Privilege escalation actions
- Resource provisioning and deletion events

Since real enterprise CloudTrail logs are not publicly distributable due to security and privacy restrictions, curated and research-appropriate log samples were collected from:
- Official AWS CloudTrail documentation examples
- Public cloud security datasets and audit log collections
- Synthetic augmentation to simulate realistic multi-cloud enterprise scenarios

All logs were then schema-normalized and harmonized to match the unified multi-cloud telemetry format required for the DEQ-ZT evidential risk modeling pipeline.

## 🎯 Purpose in DEQ-ZT
Zero Trust decisions require contextual identity behavior monitoring. CloudTrail logs provide:
- Access patterns of users and services
- Misuse of privileges
- Suspicious administrative operations

This allows risk-adaptive access control (RAAC) to be applied in multi-cloud environments.

## 🧠 Research Justification
Represents:
> Control-plane identity telemetry for evaluating trustworthiness of users, workloads, and service accounts.

---

# 3️⃣ Synthetic Multi-Cloud Logs (Azure + GCP)

## 📂 Folder
`datasets/synth_multicloud/`

## 🔍 Description
Since real enterprise multi-cloud logs are not publicly available, synthetic audit logs were generated to simulate activity across:
- Microsoft Azure Activity Logs
- Google Cloud Platform (GCP) Audit Logs

These logs emulate:
- Cross-cloud login attempts
- Resource provisioning operations
- IAM policy changes
- Cross-region access behavior
- Multi-cloud privilege escalations

## 🎯 Purpose in DEQ-ZT
The DEQ-ZT framework targets **heterogeneous multi-cloud Zero Trust orchestration**, requiring:
- Cross-cloud trust belief transfer
- Policy generalization across providers
- Distributed identity risk modeling

Synthetic logs allow controlled simulation of such complex environments.

## 🧠 Research Justification
Represents:
> Heterogeneous multi-cloud behavioral telemetry for evaluating cross-cloud Zero Trust generalization.

---

# 4️⃣ Unified Output Dataset (Normalized Training Data)

## 📂 Folder
`datasets/output/`

## 🔍 Description
This folder contains the final unified dataset produced after:
- Schema normalization
- Feature harmonization
- Label alignment
- Parquet conversion for efficient processing

The combined dataset integrates telemetry from all sources into a single evidential learning input format.

## 🧩 Integrated Sources
| Source Dataset | Security Perspective | Contribution |
|----------------|--------------------|--------------|
| CIC-IDS2017 | Network flow telemetry | Detect session-level threats |
| AWS CloudTrail | Cloud API control logs | Identity & policy risk signals |
| Azure Synthetic Logs | Enterprise cloud operations | Cross-cloud behavior modeling |
| GCP Synthetic Logs | Multi-region access telemetry | Distributed trust inference |

---

## ## ⚡ Why We Convert CSV Files to Parquet Format

The original datasets (CIC-IDS2017 and CloudTrail logs) are provided in CSV format.  
For efficient large-scale multi-cloud experimentation in the DEQ-ZT framework, all CSV files are converted to Apache Parquet format.

### Reasons for Using Parquet

1. **Faster I/O Performance**
   - Parquet is a columnar storage format optimized for analytical workloads.
   - It enables faster loading of specific feature columns required by the evidential ML pipeline.
   - This significantly reduces training and preprocessing time compared to row-based CSV files.

2. **Reduced Storage Footprint**
   - Parquet applies efficient compression and encoding.
   - This reduces disk usage, which is important for resource-constrained research environments and local experimentation.

3. **Memory-Efficient Processing**
   - Columnar storage allows selective column reads instead of loading the entire dataset.
   - This is crucial for handling large network and cloud telemetry logs on limited RAM systems.

4. **Optimized for Machine Learning Pipelines**
   - The DEQ-ZT framework performs schema normalization, feature harmonization, and evidential learning.
   - Parquet allows efficient batch loading during model training and evaluation.

5. **Scalable Multi-Cloud Data Integration**
   - Since the framework integrates CIC-IDS2017, AWS CloudTrail, and synthetic Azure/GCP logs, Parquet provides a unified and efficient format for cross-cloud telemetry fusion.

Converting CSV datasets to Parquet improves storage efficiency, loading speed, and memory utilization, enabling scalable evidential risk modeling and Zero Trust policy evaluation on heterogeneous multi-cloud telemetry data.

# 🔐 Importance for DEQ-ZT Framework

The unified dataset enables evaluation of the proposed architecture:
Telemetry → Feature Extraction → Evidential Deep Learning (EDL)
→ Dirichlet Belief + Uncertainty → Risk Score
→ Zero Trust Policy Decisions → PQC Session Rotation


Key capabilities supported:
- Continuous trust assessment
- Risk-adaptive access control
- Multi-cloud policy enforcement
- Cross-cloud generalization experiments
- Evidential uncertainty-aware decision making

---

# 📌 Summary

The DEQ-ZT experimental evaluation leverages a unified multi-cloud telemetry dataset constructed from:
- CIC-IDS2017 network intrusion traces
- AWS CloudTrail control-plane logs
- Synthetic Azure and GCP audit logs

These datasets collectively provide comprehensive visibility across network, identity, and multi-cloud operational layers, enabling robust evidential risk modeling and Zero Trust policy orchestration in distributed cloud environments.


