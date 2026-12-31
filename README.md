# Honeypot-Threat-Intelligence
Honeypot log analysis, multi-label attack profiling, behavioural clustering and IP-based threat intelligence using Python and machine learning.

# Honeypot-Based Cyber Threat Intelligence & Attack Behaviour Analysis

## Overview

A cybersecurity research and analysis project developed during an internship at IIT Kanpur, focused on extracting actionable threat intelligence from honeypot-generated attack logs.

The project investigates malicious web activity through security-aware feature engineering, multi-label attack behaviour identification, behavioural clustering and IP-level threat profiling.

The objective is to transform raw honeypot logs into structured security insights that help analyse attacker behaviour, identify recurring attack patterns and profile potentially malicious sources.

## Key Features

### 1. Honeypot Log Preprocessing
- Data cleaning and duplicate removal.
- Timestamp conversion and IP address validation.
- HTTP request parsing and resource extraction.
- Handling missing and inconsistent log entries.

### 2. Security-Aware Feature Engineering

Developed behavioural indicators to identify different categories of suspicious activity, including:

- Sensitive file exposure
- Reconnaissance and administrative discovery
- Credential probing
- Directory traversal and local file inclusion
- Command execution attempts
- SQL injection and XSS patterns
- Server-side template injection
- IoT, cloud metadata and Docker exposure
- Framework-specific vulnerability probing

### 3. Multi-Label Attack Behaviour Identification

Designed rule-based attack signatures to identify multiple suspicious behaviours within individual honeypot logs.

Attack categories include:
- Reconnaissance
- Sensitive File Exposure
- Credential Probing
- Injection Attacks
- Command Execution
- Vulnerability Scanning
- IoT Attack Attempts
- Cloud Metadata Attacks

### 4. Behavioural Clustering

Explored unsupervised machine learning approaches to group similar attack behaviours.

**Algorithms:**
- MiniBatch K-Means for coarse-grained clustering.
- HDBSCAN for density-based behavioural grouping.
- Cosine Similarity for comparing cluster representations.

### 5. Threat Intelligence and IOC Analysis

Performed IP-level aggregation to investigate:

- Total requests per source IP.
- First and last observed activity.
- Attack categories associated with each IP.
- Behavioural cluster membership.
- Request frequency and activity duration.
- Potentially malicious public IP sources.

### 6. Model Evaluation

Explored clustering evaluation metrics:

- Silhouette Score
- Davies-Bouldin Index
- Calinski-Harabasz Index
- Adjusted Mutual Information

## Technology Stack

- Python
- Pandas and NumPy
- Scikit-learn
- MiniBatch K-Means
- HDBSCAN
- Matplotlib and Seaborn
- Joblib
- IP Address Analysis

## Project Workflow

1. Import and inspect honeypot attack logs.
2. Clean and preprocess raw event data.
3. Extract HTTP methods, URLs and status codes.
4. Engineer security-related behavioural features.
5. Generate multi-label attack signatures.
6. Analyse attack combinations and recurring patterns.
7. Perform behavioural clustering.
8. Aggregate attack activity at the IP level.
9. Generate threat intelligence summaries.
10. Evaluate clustering quality.

## Repository Structure

- `honeypot_threat_intelligence_analysis.ipynb` – Main analysis and implementation notebook.
- `README.md` – Project documentation.
- `requirements.txt` – Python dependencies.

## Research Focus

Honeypot Analytics | Cyber Threat Intelligence | Attack Behaviour Profiling | Network Security | Unsupervised Machine Learning

## Project Context

Developed as part of an internship at IIT Kanpur.

