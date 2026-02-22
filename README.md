# 📊 AI SaaS Usage & Revenue Analytics

### End-to-End Power BI Business Intelligence Project

## 🔗 Live Report

View the published Power BI report here:  
👉 [AI SaaS Usage & Revenue Analytics – Live Dashboard](https://app.powerbi.com/groups/me/reports/4c7b5437-5752-4be9-a273-da3ef5723455/75d46a23085a9abb28c3?experience=power-bi)

---

## 🚀 Project Overview

This project simulates a real-world AI SaaS platform offering:

- LLM API
- Image Generation API
- Embeddings API

The objective of this analysis is to evaluate revenue sustainability, customer usage behavior, cost efficiency, and churn risk using Power BI.

This project demonstrates complete BI lifecycle implementation:

- Data modeling (Star Schema)
- DAX measure creation
- Time intelligence
- SaaS KPI framework
- Executive dashboard storytelling
- Business insight generation

---

# 🏢 Business Problem

AI SaaS platforms generate revenue through subscription tiers and API usage billing. Business leadership needs clarity on:

- Revenue growth and concentration
- Margin sustainability
- Customer adoption patterns
- API dependency
- Retention stability
- Churn risk exposure

This dashboard translates raw usage and invoice data into actionable executive insights.

---

# 🧱 Data Architecture

## 🔹 Star Schema Model

The model follows proper dimensional modeling best practices.

### Dimension Tables

**Customers_Dim**

- Customer_ID (PK)
- Customer_Name
- Industry
- Country
- Signup_Date
- Status

**Subscription_Plans_Dim**

- Plan_ID (PK)
- Plan_Name
- Monthly_Fee_USD
- Token_Limit

**Date_Dim**

- Calendar table (2023–2025)
- Year
- Quarter
- Month
- Month-Year
- YearMonthSort
- Marked as Date Table

---

### Fact Tables

**API_Usage_Log_Fact**

- One row = One API transaction
- Tokens_Used
- API_Calls
- Billed_Amount_USD

**Invoices_Fact**

- One row = One invoice
- Subscription_Fee_USD
- Total_Usage_Charges_USD
- Total_Invoice_Amount

---

## ✅ Modeling Decisions

- Proper Star Schema
- Single-direction relationships (Dimension → Fact)
- Date table connected to both fact tables
- Clear grain separation
- No artificial joins
- Time intelligence enabled
- Controlled slicer interactions

---

# 📈 KPI Framework

## 💰 Financial KPIs

- Total Revenue
- MRR (Monthly Recurring Revenue)
- ARR
- ARPU
- Total Cost
- Profit
- Profit Margin %
- Revenue by Plan

---

## 📊 Usage & Adoption KPIs

- Total Tokens Used
- Total API Calls
- MoM Usage Growth %
- Customer Usage Growth %
- API Usage Distribution %
- Customer Rank by Usage
- Active Customers
- Inactive Customers

---

## 🔁 Churn & Retention KPIs

- Current Month Active Customers
- Previous Month Active Customers
- Lost Customers
- Churn %
- Monthly Retention %
- Latest Churn %

---

# 📊 Dashboard Pages

---

## 🟢 1. Revenue & Profitability Overview

**Highlights**

- Total Revenue: $26.84K
- Profit Margin: 96.25%
- Revenue concentration by customer
- Cost-to-serve comparison
- Usage vs Profit Margin analysis

**Business Insight**
Revenue is concentrated among a small group of customers. Margin remains strong overall, but heavy usage does not always translate to higher contribution margin.

---

## 🔵 2. Customer Usage Behavior

**Highlights**

- Tokens used per customer
- API distribution (LLM, Embeddings, ImageGen)
- MoM usage growth trend
- Increasing usage customers
- Usage drop monitoring

**Business Insight**
LLM drives majority API consumption. Some customers show rapid expansion (185%+ growth), while overall engagement remains stable.

---

## 🔴 3. Churn & Retention Analysis

**Highlights**

- Latest Churn Rate: 66.7%
- Active Customers: 17
- Lost Customers: 4
- Monthly churn trend
- Monthly retention %

**Business Insight**
Churn spike creates revenue continuity risk. Retention requires proactive monitoring and early intervention strategy.

---

## 📄 4. Executive Summary

Consolidates:

- KPI Snapshot
- Strategic Insights
- Business Risks
- Actionable Recommendations

Designed for executive-level consumption.

---

# 🧠 Key Business Insights

- Revenue concentration risk exists.
- Profit margin is strong but usage-sensitive.
- LLM API dominates platform dependency.
- Customer growth uneven across segments.
- Emerging churn risk impacts sustainability.
- Cost-to-serve imbalance visible in heavy usage accounts.

---

# 🎯 Strategic Recommendations

1. Protect high-value customers via proactive engagement.
2. Encourage plan upgrades for heavy API users.
3. Implement early churn detection using rolling usage monitoring.
4. Diversify revenue base to reduce dependency risk.
5. Optimize pricing based on contribution margin.
6. Segment customers into High Growth / Stable / At Risk / Churned.

---

# 🛠 Tools & Technologies

- Power BI Desktop
- Power Query (M Language)
- DAX
- Star Schema Modeling
- Time Intelligence
- SaaS KPI Design
- Business Storytelling

---

# 🧪 Challenges & Fixes

- Fixed Month sorting using YearMonthSort
- Corrected churn calculation logic
- Handled blank KPI values with COALESCE
- Removed zero-growth noise from visuals
- Controlled slicer interactions
- Validated time intelligence measures

---

# 📌 Business Impact

This dashboard enables leadership to:

- Monitor revenue sustainability
- Track customer dependency risk
- Evaluate margin efficiency
- Detect churn early
- Improve pricing strategy
- Support data-driven SaaS decisions

---

# 📁 Repository Structure

AI_SaaS_Analytics/
│
├── data/ # Raw and processed datasets
│
├── models/ # Data model documentation / schema diagrams
│
├── images/ # Dashboard screenshots used in README
│
├── docs/
│ └── business_insights.md # Detailed written business insights
│
├── AI_SaaS_Analytics.pbix # Power BI report file
│
└── README.md # Project documentation

---

# 🎓 Portfolio Positioning

This project represents portfolio-level SaaS analytics and simulates real-world reporting used in:

- Monthly Business Reviews (MBR)
- Executive Reporting
- SaaS Growth Strategy
- Product Analytics Teams

---

## 👤 Author

**Prashanth Sharma Pappu**  
Data Analyst | Python | SQL | Power BI  
Turning Data into Business Insights

---

⭐ If you found this project useful, feel free to explore or connect.
