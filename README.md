# Analytics Report & Insights Documentation (Task 5)

**Author:** Tejbir Singh  
**Program:** Data Analyst Internship (Hyderabad) — Task 5  
**Case Study:** CloudPulse Analytics — FY 2026 B2B SaaS Revenue, Retention & Marketing ROI Audit (`n = 1,200` accounts)

## Executive Overview
This repository delivers an end-to-end executive analytics report and reproducible Python pipeline diagnosing customer churn drivers, subscription unit economics, and marketing acquisition efficiency. Analytical outputs are translated into four prioritized, ROI-quantified business recommendations for C-suite stakeholders.

## Key Quantitative Findings
* **Portfolio Health:** `$3,176,484` Active ARR (`753` accounts) vs. `$1,005,276` Churned ARR (`447` accounts, `37.25%` churn rate).
* **Unit Economics Divergence (78% Gross Margin):**
  * **Channels:** Partner Referral achieves **9.91x LTV:CAC** (`2.62-mo` payback) vs. Paid Search at **2.00x LTV:CAC** (`7.70-mo` payback, consuming `45.6%` of spend).
  * **Tiers:** Enterprise delivers **23.86x LTV:CAC** (`11.9%` churn) vs. Starter at **1.30x LTV:CAC** (`51.1%` churn, `9.56-mo` payback).
* **Worked Statistical Proofs:**
  * **Onboarding Gap (Two-Proportion Z-Test):** `70.47%` churn (incomplete) vs. `17.53%` (completed) — **Z = 18.34**, **p = 4.05e-75**.
  * **Support Friction (Welch's t-Test):** `4.69` avg tickets (churned) vs. `2.64` (retained) — **t = 15.17**, **p = 1.76e-45**; churn surges from `14.1%` (0–1 tickets) to `47.1%` (4–5) and `72.7%` (6+).
* **Prioritized Action Plan:** Four concrete initiatives (budget reallocation, guided onboarding, 4-ticket CSM escalation, Retail SLA playbook) projected to unlock **+$1,025,205 ARR**.

## Executive Dashboards

### 1. Executive KPIs & Unit Economics
![Executive KPIs and Unit Economics Dashboard](task5_executive_kpi_dashboard.png)

### 2. Churn Root-Cause Drivers & ROI Action Plan
![Churn Drivers and Action Plan ROI Dashboard](task5_churn_drivers_roi_dashboard.png)

## Repository Structure

```text
├── task5_analytics_insights_report.py    # Modular Python analytics & ROI modeling script
├── task5_analytics_insights_report.ipynb # Interactive Jupyter Notebook
├── saas_subscription_analytics.csv       # B2B SaaS operational dataset (n = 1,200)
├── task5_requirements.txt                # Python package dependencies (rename to requirements.txt if preferred)
├── task5_executive_kpi_dashboard.png     # 4-panel executive KPI & unit economics dashboard
├── task5_churn_drivers_roi_dashboard.png # 4-panel churn root-cause & ROI dashboard
└── README.md                             # Project documentation

