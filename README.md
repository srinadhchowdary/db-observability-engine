# DB Observability Engine

A systematic database performance observability and Root Cause Analysis (RCA) framework designed to detect, classify, diagnose, and pinpoint performance issues in relational databases, with an initial focus on Oracle.

## 🚀 Project Intent

The DB Observability Engine moves beyond traditional reactive debugging. It implements a structured, drill-down analysis model to identify not just *that* a problem exists, but *why* it happens and *which exact SQL or resource is responsible*.

---

## 🔍 The 4-Level Drill-Down Model

The framework follows a systematic approach to performance troubleshooting:

| Level | Layer | Description |
| :--- | :--- | :--- |
| **Level 1** | **System Health** | **Detection Layer**: Detect anomalies using OS and high-level DB metrics (CPU, Memory, IOPS). |
| **Level 2** | **DB Load Breakdown** | **Classification Layer**: Identify where DB time is being spent via wait class analysis (AAS breakdown). |
| **Level 3** | **Diagnosis Layer** | **Category Layer**: Determine the root cause category (I/O, CPU, Concurrency, Cluster/Network). |
| **Level 4** | **SQL/Object Level** | **Root Cause**: Pinpoint the exact SQL statements or database objects causing the issue. |

---

## 🏗 Architecture Overview

The system is designed as a modular, extensible observability pipeline:

1.  **Data Collection Layer**: Pluggable collectors for OS (CPU, memory, disk) and Database (AWR/ASH, v$ views, SQL stats) metrics.
2.  **Data Ingestion & Storage**: Time-series telemetry data is stored in **InfluxDB**.
3.  **Visualization Layer**: **Grafana** dashboards provide visual insights into all four levels of analysis.
4.  **Processing & Analysis Engine**: Implements the L1 → L4 logic, computing structured signals and baselines.
5.  **Rule Engine**: An extensible engine that encodes heuristics for automated diagnosis.
6.  **Drill-Down Pipeline**: Orchestrates the flow and time-correlation across all layers.
7.  **Output / Insights Layer**: Generates RCA summaries and actionable recommendations.

---

## 📂 Project Structure

```text
├── analyzers/          # L1-L4 Analysis logic
│   ├── level1/         # System Health Detection
│   ├── level2/         # Load Breakdown & Classification
│   ├── level3/         # Diagnostic Categorization
│   └── level4/         # SQL & Object RCA
├── collectors/         # Metrics collection (OS & DB)
├── processors/         # Signal processing & aggregation
├── rules/              # Heuristic-based diagnosis rules
├── pipelines/          # Analysis workflow orchestration
├── models/             # Data structures and domain models
├── services/           # Core background services
├── api/                # Insights & recommendations delivery
├── configs/            # System & collector configuration
├── utils/              # Shared utilities
└── docker-compose.yml  # Infrastructure setup (InfluxDB, Grafana)
```

---

## 🛠 Tech Stack

*   **Logic**: Python
*   **Storage**: InfluxDB (Time-series)
*   **Visualization**: Grafana
*   **Deployment**: Docker & Docker Compose

---

## ✨ Key Design Principles

*   **Drill-down observability**: No flat monitoring; structured paths to root causes.
*   **Separation of Concerns**: Decoupled collection, processing, and analysis layers.
*   **Extensibility**: Easily add new collectors, rules, or database engines.
*   **Time-Correlation**: Correlated analysis across OS and DB layers for accurate RCA.

---

## 🔮 Future Vision

*   **ML-based** anomaly detection and predictive RCA.
*   Support for multiple RDBMS engines (PostgreSQL, MySQL, SQL Server).
*   **Automated Remediation**: Suggestions and scripts for issue resolution.
