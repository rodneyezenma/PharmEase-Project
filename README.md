# **Clinical Trial Site and Subject Performance Analysis**

## **Project Overview**

This project analyzes operational performance and data quality across clinical trial sites using a simulated multi-country dataset for a hypothetical CRO, "PharmEase."

As a Clinical Data Analyst, I developed an analytics workflow to track key metrics such as screening numbers, enrollment rates, randomization progress, and data query rates. The goal was to provide study teams with real-time insights to identify risks early, improve site efficiency, and ensure high-quality clinical data.

## **Data Disclaimer**

**Simulated Data:** All datasets used in this project are fully simulated and do not contain any real patient, site, or sponsor information. The dataset was intentionally designed to mimic real-world clinical trial operations, compliance with GCP, HIPAA, and GDPR standards, and performance trends for demonstration purposes only.

## **Problem Statement**

Clinical trials rely heavily on timely enrollment, protocol adherence, and clean data. Study teams often struggle with:

* **Operational Inefficiency:** Slow or inconsistent enrollment across global sites.  
* **High Attrition:** High screen failure rates wasting resources.  
* **Data Lag:** Poor data entry timeliness affecting interim analysis.  
* **Visibility:** Difficulty identifying high-risk regions or non-performing sites.

**The Solution:** A centralized Dashboard and Performance Report that gives stakeholders instant visibility into operational health and data quality.

## **Tools & Methodology**

### **Tech Stack**

* **Microsoft Excel:** Power Query (ETL), Data Modeling, Pivot Tables, Interactive Slicers.

### **Workflow**

1. **Data Cleaning:** Removed duplicates, standardized date formats, and validated numeric fields across raw CSV extracts.  
2. **Transformation (Power Query):** Merged subject-level and site-level tables, created custom columns (e.g., `enrollment_flag`), and established relationships.  
3. **KPI Calculation:** Engineered metrics for Screen Failure Rate, Enrollment Rate, Query Resolution Rate, and Data Entry Lag.  
4. **Visualization:** Developed an interactive dashboard with conditional formatting for risk flags (e.g., Lag \> 5 days).

## **Key Insights & Dashboard**

### **1\. Global Performance**

The trial screened **1,461 subjects** across 5 countries, achieving a **72% enrollment rate**. However, the global **Query Resolution Rate (69%)** is below the optimal threshold, indicating a backlog in data cleaning.

### **2\. Country-Level Analysis**

* **Australia (Efficiency Leader):** Highest enrollment rate (**76.6%**) and low data entry lag (\~3.7 days).  
* **USA (Volume vs. Speed):** Contributes the most subjects (269) but is a significant operational bottleneck with an average **Data Entry Lag of 5.7 days** (Global avg is \~3.8).  
* **Germany (Quality Leader):** Highest Source Data Verification (SDV) completion (**93.8%**), indicating strong monitoring compliance.

### **3\. Site Watch List**

The analysis identified specific sites requiring immediate intervention due to critical delays:

* **USS01 (USA):** 13.9 days data entry lag.  
* **USS04 (USA):** 9.6 days data entry lag.

## 

## 

## 

## **Business Impact**

This analysis empowers stakeholders to take specific actions:

| Stakeholder | Actionable Insight |
| :---- | :---- |
| **Clinical Operations** | Targeted intervention for US sites (USS01/04) to address staffing or training issues causing delays. |
| **Data Management** | Prioritize query resolution strategies in France (lowest resolution rate) to prepare for database lock. |
| **Sponsors** | Leverage recruitment strategies from Australian sites to boost underperforming regions. |

## **Contact**

**Name:** Rodney Ezenma

**Role:** Clinical Data Analyst

**Portfolio:** rodneyezenm.com

**LinkedIn:** rodney-ezenma

