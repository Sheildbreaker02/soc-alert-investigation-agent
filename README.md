# 🛡️ SOC Alert Investigation & Triage Agent

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)
![Focus](https://img.shields.io/badge/Domain-SOC%20%7C%20Detection%20Engineering-red)

An automated Python-based **Security Operations Center (SOC)** investigation agent that ingests multi-signal telemetry, correlates events across endpoints and identities, classifies **True Positives vs. False Positives**, and generates human-readable **Attack Timeline Reports**.

---

## ✨ Key Features

- **Multi-SIEM Telemetry Hub (`siem_connectors.py`):** Modular connectors designed for:
  - Microsoft Defender for Endpoint
  - Microsoft Sentinel
  - Splunk Enterprise
- **Automated Triage Engine (`alert_agent.py`):** Scores alerts using enrichment signals and supports **auto-resolution for high-confidence False Positives** (threshold: `confidence >= 85%`).
- **Attack Story Reconstruction (`soc_story_agent.py`):** Correlates fragmented alerts into a chronological incident timeline mapped to **MITRE ATT&CK** tactics.
- **Safe Mock Mode:** Includes sample JSON alerts so anyone can test the full pipeline locally without live SIEM credentials.

---

## 🏗️ Architecture Workflow

1. **Ingest:** Pull alert payload from Defender, Sentinel, Splunk, or local `samples/sample_alert.json`.
2. **Enrich & Correlate:** Gather related process, network, and authentication logs.
3. **Classify:** Evaluate risk indicators and compute a confidence score (`0–100`).
4. **Act & Report:**
   - `False Positive (confidence >= 85)`: Auto-resolve with documented rationale.
   - `True Positive / Suspicious`: Generate a structured incident timeline & recommended containment steps.

---

## 🚀 Quick Start (Windows / Linux)

### 1. Clone the repository
```bash
git clone [https://github.com/YOUR_USERNAME/soc-alert-investigation-agent.git](https://github.com/YOUR_USERNAME/soc-alert-investigation-agent.git)
cd soc-alert-investigation-agent
