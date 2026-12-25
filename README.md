# RFM-Powered-Customer-Intelligence

### Python | Pandas | NumPy | Matplotlib | Seaborn | Data Analytics

## 📌 Project Overview

This project analyzes customer purchasing behavior using
Recency, Frequency, and Monetary (RFM) Analysis.

The primary objective is to segment customers based on
transaction history and identify actionable business insights
to support customer retention, targeted marketing,
customer loyalty, and data-driven decision-making.

### 🎯 Project Highlights

- Analyzed 23,050 customer transactions.
- Processed data for 1,000 unique customers.
- Developed a custom rule-based RFM scoring model.
- Classified customers into 7 behavioral segments.
- Identified 285 Champions and 83 At-Risk customers.
- Performed exploratory data analysis using Python.
- Created business-focused visualizations using Matplotlib and Seaborn.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| Python | Data analysis |
| Pandas | Data manipulation and aggregation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Google Colab | Notebook development |

---

## 📂 Dataset Description

The analysis uses two datasets.

### 1. Customer Master Data

Contains demographic information for 1,000 customers.

**Features:**
- CustomerID
- Name
- Email
- Gender
- Age
- City
- MaritalStatus
- NumChildren
- JoinDate

### 2. Customer Transactions

Contains 23,050 transaction records.

**Features:**
- CustomerID
- TransactionDate
- TransactionAmount

All transaction records matched customer IDs in the
customer master dataset.

---

## 🔄 Project Workflow

1. Data Collection
2. Data Exploration
3. Data Cleaning and Preparation
4. Dataset Integration
5. RFM Metric Calculation
6. Customer Scoring
7. Customer Segmentation
8. Exploratory Data Analysis
9. Data Visualization
10. Business Recommendations

---

## 📊 RFM Analysis

RFM stands for:

### Recency (R)

Measures the number of days since a customer's last transaction.

Lower recency indicates more recent purchasing activity.

### Frequency (F)

Measures the number of transactions made by a customer.

Higher frequency indicates more frequent purchasing activity.

### Monetary (M)

Measures the total transaction amount associated with a customer.

Higher monetary value indicates greater cumulative spending.

### RFM Scoring

Each metric is assigned a score between 1 and 5.

| Score | Recency (Days) | Frequency | Monetary |
|-------|----------------|-----------|----------|
| 5 | ≤ 30 | ≥ 30 | ≥ 25,000 |
| 4 | 31–60 | 25–29 | 20,000–24,999.99 |
| 3 | 61–90 | 20–24 | 15,000–19,999.99 |
| 2 | 91–180 | 15–19 | 10,000–14,999.99 |
| 1 | > 180 | < 15 | < 10,000 |

The project uses manually defined scoring thresholds.

**Reference Date:** 2025-07-29

---

## 📈 Customer Segmentation Results

| Customer Segment | Customers | Percentage |
|------------------|-----------|------------|
| Potential Loyalist | 414 | 41.4% |
| Champions | 285 | 28.5% |
| Others | 94 | 9.4% |
| Loyal Customers | 84 | 8.4% |
| At Risk | 83 | 8.3% |
| Big Spenders | 39 | 3.9% |
| Lost | 1 | 0.1% |
| **Total** | **1,000** | **100%** |

### 🔍 Key Findings

- 69.9% of customers belong to the Champions and
  Potential Loyalist segments.

- 83 customers are classified as At Risk,
  highlighting potential retention opportunities.

- 285 customers are classified as Champions,
  representing a highly engaged customer segment.

- Customer spending patterns were analyzed
  across demographic categories.

---

## 📉 Exploratory Data Analysis

### 1. Customer Segment Distribution

A bar chart illustrating the number of customers
in each RFM segment.

### 2. Age Distribution by Customer Segment

A boxplot comparing customer ages across segments.

### 3. Average Spending by Marital Status

A bar chart comparing average cumulative customer
spending across marital-status categories.

---

# 💡 Business Recommendations

Based on the RFM segmentation results, the following
business strategies are recommended to improve customer
engagement, retention, and marketing effectiveness.

These recommendations are proposed strategies and
have not yet been experimentally validated.

## 🎯 1. Segment-Specific Business Strategies

| Customer Segment | Customers | Recommended Strategy |
|------------------|-----------|----------------------|
| Champions | 285 | VIP programs, exclusive rewards, referral incentives |
| Potential Loyalist | 414 | Loyalty programs, personalized offers, repeat-purchase incentives |
| Loyal Customers | 84 | Cross-selling, personalized recommendations, loyalty rewards |
| At Risk | 83 | Win-back campaigns, targeted discounts, re-engagement communication |
| Big Spenders | 39 | Premium services, exclusive bundles, personalized experiences |
| Others | 94 | Further behavioral analysis and targeted segmentation |
| Lost | 1 | Individual review and possible reactivation strategy |

---

## 📌 2. Customer Retention Strategy

### Observation

83 customers (8.3%) are classified as At Risk.

### Recommendation

- Develop personalized win-back campaigns.
- Offer relevant incentives to encourage repeat purchases.
- Send targeted re-engagement communications.
- Monitor customer activity after campaign execution.

### Business Objective

Reduce customer disengagement and improve retention.

### Suggested KPIs

- Customer Retention Rate
- Customer Reactivation Rate
- Repeat Purchase Rate

---

## 📌 3. Customer Loyalty Strategy

### Observation

414 customers (41.4%) belong to the Potential Loyalist segment.

### Recommendation

- Introduce customer loyalty programs.
- Provide personalized product recommendations.
- Offer rewards for repeat purchases.
- Encourage participation in loyalty initiatives.

### Business Objective

Convert Potential Loyalists into loyal, repeat customers.

### Suggested KPIs

- Repeat Purchase Rate
- Purchase Frequency
- Loyalty Program Conversion Rate

---

## 📌 4. High-Value Customer Strategy

### Observation

285 customers (28.5%) are classified as Champions.

### Recommendation

- Introduce VIP customer recognition programs.
- Offer exclusive rewards and early-access benefits.
- Encourage referrals through incentive programs.
- Provide personalized customer experiences.

### Business Objective

Maintain engagement among valuable customers
and encourage long-term loyalty.

### Suggested KPIs

- Customer Retention Rate
- Purchase Frequency
- Revenue per Customer
- Referral Conversion Rate

---

## 📌 5. Marketing Optimization Strategy

### Observation

Customers demonstrate different purchasing behaviors
across RFM segments.

### Recommendation

- Develop segment-specific marketing campaigns.
- Personalize communication based on purchasing behavior.
- Allocate marketing resources according to campaign objectives.
- Conduct A/B testing to evaluate campaign effectiveness.

### Business Objective

Improve marketing relevance and campaign performance.

### Suggested KPIs

- Campaign Conversion Rate
- Customer Engagement Rate
- Incremental Revenue Uplift
- Marketing Return on Investment

---

## 📌 6. Customer Segmentation Improvement

### Observation

94 customers (9.4%) belong to the Others segment.

### Recommendation

- Examine individual RFM scores within this group.
- Identify additional behavioral patterns.
- Refine segmentation rules.
- Compare fixed scoring thresholds with quantile-based scoring.

### Business Objective

Improve segmentation quality and marketing targeting.

---

## 📊 Business Performance Measurement

| Business Objective | KPI |
|--------------------|-----|
| Improve Customer Retention | Retention Rate |
| Increase Customer Loyalty | Repeat Purchase Rate |
| Recover At-Risk Customers | Reactivation Rate |
| Increase Customer Engagement | Purchase Frequency |
| Improve Marketing Effectiveness | Campaign Conversion Rate |
| Measure Business Impact | Incremental Revenue Uplift |

**Important:** The project identifies opportunities for
business improvement. Actual campaign effectiveness,
revenue uplift, and retention improvements require
additional testing and measurement.

---

## 🏆 Project Achievements

✅ Analyzed 23,050 transaction records.

✅ Integrated customer demographic and transaction datasets.

✅ Developed a custom RFM scoring framework.

✅ Segmented 1,000 customers into 7 behavioral categories.

✅ Identified customer retention and loyalty opportunities.

✅ Created business-focused data visualizations.

✅ Proposed actionable customer engagement strategies.

---

## 💼 Skills Demonstrated

- Python Programming
- Data Cleaning
- Data Manipulation
- Exploratory Data Analysis
- Customer Segmentation
- RFM Analysis
- Data Visualization
- Business Analytics
- Analytical Problem Solving
- Business Recommendations

---

## 📌 Conclusion

This project demonstrates how Python-based customer 
segmentation can transform transaction records into
meaningful business insights.

By applying RFM analysis, customers were classified
into behavioral segments that can support
data-driven marketing and retention decisions.

The project showcases practical skills in Python,
data analysis, visualization, and business problem-solving.

---
