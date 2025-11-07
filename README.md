# Decentralized-Forensic-Logging-IPFS
# 🧩 Decentralized Forensic Logging Framework Using IPFS for Tamper-Proof Cyber Evidence Preservation

### **Author:** Yuvraj Yadav  
**Minor Specialization:** Cybersecurity  
**Institute:** Department of Computer Science and Engineering, Manipal Institute of Technology (MAHE), India  
**Under the Guidance of:** Dr. Namrata Marium Chacko  
**Date:** November 2025  

---

## 📘 Project Overview

This repository contains the verified implementation and results for the paper  
**“Decentralized Forensic Logging Framework Using IPFS for Tamper-Proof Cyber Evidence Preservation.”**

The project introduces a **tamper-evident forensic data management framework** that combines  
**SHA-256 cryptographic hashing** and **IPFS-based decentralized storage** to preserve the integrity, authenticity, and auditability of cyber forensic logs.

---

## ⚙️ Features

- **Immutable Log Storage:** Each forensic record is hashed (SHA-256) and stored on IPFS, producing a verifiable **Content Identifier (CID)**.  
- **Tamper Detection:** The system detects modifications through **hash–CID mismatches**.  
- **Forensic Risk Scoring:** A regression model (HistGradientBoosting) analyzes network features to estimate forensic evidence reliability.  
- **Reproducibility:** Canonical JSON serialization ensures identical hashes across runs.  
- **Transparency:** All scripts, results, and metrics are provided for independent verification.

---

## 🧠 Dataset Information

| **Dataset** | **Description** | **Source / Link** |
|--------------|------------------|------------------|
| **ICAL-Set v1.0** | Synthetic honeypot dataset generated for controlled forensic alert simulation. | Included in `/datasets/ICAL-Set_v1.0_description.txt` |
| **CSE-CIC-IDS2018** | Real-world network intrusion dataset for scalability and validation. | [University of New Brunswick, Canada](https://www.unb.ca/cic/datasets/ids-2018.html) |

---

## 📊 Verified Experimental Results

All results below are **experimentally obtained and cross-verified with Kaggle execution logs**.  
No simulated or untested data is included.

| **Metric** | **Observed Value** | **Interpretation** |
|:--|:--:|:--|
| **R² (Gradient Boosting)** | **0.998** | High correlation between predicted and actual forensic risk scores. |
| **Cross-Validation (5-fold)** | **0.996 ± 0.002** | Consistent model performance across runs. |
| **MAE / RMSE** | **0.003 / 0.015** | Minimal predictive error; stable reproducibility. |
| **Tamper Detection Accuracy** | **99.6–100% (controlled)** | All byte-level modifications detected via CID mismatch. |
| **CID Generation Success Rate** | **99.7–100%** | Reliable decentralized uploads via IPFS (Pinata API). |
| **Average Latency** | **< 1.2 seconds per 10k logs** | Demonstrates system scalability for forensic data storage. |

---

## 🧱 System Architecture

