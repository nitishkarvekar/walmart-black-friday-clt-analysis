# Walmart Black Friday Customer Purchase Analysis

## Project Overview
This project presents an Exploratory Data Analysis (EDA) and statistical inference study of customer purchase behavior during Walmart's Black Friday sales event. Using a dataset of **550,068 transactions** across **5,891 unique customers** and **3,631 products**, the analysis investigates how customer demographics—specifically **Gender**, **Marital Status**, and **Age**—influence spending patterns, applying the **Central Limit Theorem (CLT)** and **Bootstrapping** to estimate population means and build confidence intervals.

---

## Business Problem & Objectives
Management wants to understand customer purchase behavior (specifically purchase amount) against customer demographics to guide targeted marketing campaigns, inventory allocation, and promotional strategies:
1. **Gender Analysis:** Do female customers spend more per transaction than male customers?
2. **Marital Status Analysis:** Is there a statistically significant difference in spending between married and unmarried customers?
3. **Age & Life-Stage Analysis:** How does average purchase value vary across age groups and life stages?
4. **Statistical Inference:** How do confidence intervals behave across varying confidence levels ($90\%$, $95\%$, $99\%$) and sample sizes ($n = 300, 3,000, 30,000$)?

---

## Dataset Summary
* **Total Records:** 550,068 transactions
* **Features:** 10 columns (`User_ID`, `Product_ID`, `Gender`, `Age`, `Occupation`, `City_Category`, `Stay_In_Current_City_Years`, `Marital_Status`, `Product_Category`, `Purchase`)
* **Data Integrity:** 0 missing values and 0 duplicate records
* **Key Distributions:**
  * **Gender:** $75.31\%$ Male vs. $24.69\%$ Female
  * **Age:** $39.92\%$ in the `26–35` age bracket
  * **Marital Status:** $59.03\%$ Unmarried vs. $40.97\%$ Married
  * **City Category:** $42.03\%$ in City B, $31.12\%$ in City C, $26.85\%$ in City A
  * **Product Categories:** Categories `5`, `1`, and `8` account for $73.67\%$ of all transactions

---

## Key Findings & Statistical Insights

### 1. Purchase Distribution & Outliers
* **Mean Purchase:** $\$9,263.97$ | **Median Purchase:** $\$8,047.00$ (Skewness: $0.600$)
* Only $0.49\%$ ($2,677$ records) exceed the upper IQR threshold of $\$21,400.50$. Capping outliers changes the overall mean by just $0.1\%$, confirming that high-value purchases represent legitimate bulk or big-ticket orders rather than data errors.

### 2. Gender vs. Purchase Amount
* **Male Mean:** $\$9,437.53$ | **Female Mean:** $\$8,734.57$ (Males spend $\$702.96$, or $8.05\%$, more per transaction).
* At $90\%$, $95\%$, and $99\%$ confidence levels—and across bootstrap sample sizes of $300$, $3,000$, and $30,000$—the confidence intervals for male and female average spending **do not overlap**, confirming a statistically significant difference.

### 3. Marital Status vs. Purchase Amount
* **Unmarried Mean:** $\$9,265.91$ | **Married Mean:** $\$9,261.17$ (Difference: $\$4.74$).
* Confidence intervals **overlap across all confidence levels and sample sizes**, indicating no statistically significant difference in per-transaction spending based on marital status.

### 4. Age & Life-Stage Segmentation
* Spending increases steadily with age, rising from $\$8,933.46$ (`0–17`) to $\$9,463.66$ (`51+`), peaking in the `51–55` bracket at $\$9,534.81$.
* While `26–35` generates the highest total transaction volume ($39.92\%$), older cohorts (`36–50` and `51+`) exhibit significantly higher average order values with non-overlapping confidence intervals against younger segments (`0–17` and `18–25`).

---

## Actionable Business Recommendations
* **Gender-Targeted Campaigns:** Expand female customer acquisition and average order value (AOV) through tailored bundling and cross-selling in high-volume categories (`1`, `5`, `8`), while retaining high-spending male shoppers via loyalty perks.
* **Age-Based Merchandising:** Drive high-volume flash deals and mobile-first promotions for the `26–35` core demographic, while curating premium, high-ticket bundles for the `36–50` and `51+` segments.
* **Unified Marital Messaging:** Avoid splitting marketing budgets by marital status alone; instead, segment campaigns by **Age × Product Category** and **City Tier** (prioritizing high-volume City B and high-AOV City C).

---

## Repository Structure
```text
├── walmart_black_friday_eda.ipynb   # Main Jupyter Notebook with code, visualizations & statistical tests
├── walmart_black_friday_report.pdf  # Exported PDF report of the complete analysis
└── README.md                        # Project documentation and summary of findings
```

---

## Technologies & Libraries Used
* **Language:** Python 3
* **Data Manipulation:** `pandas`, `numpy`
* **Data Visualization:** `matplotlib`, `seaborn`
* **Statistical Analysis:** `scipy.stats`, Central Limit Theorem (CLT) & Bootstrap Resampling
