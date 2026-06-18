# Unified Data Warehouse & BI System for CRM–ERP Analytics

A complete **Sales Data Warehouse and Business Intelligence system** built to enable data-driven decision-making. The system integrates raw CRM and ERP data through a three-layer ETL pipeline, stores it in a structured SQL Server warehouse, visualizes insights through Power BI, and extends reporting with predictive ML models.

> **NED University of Engineering & Technology** — Department of Computer Science & Information Technology

---

## 👥 Team

| Name | Roll No |
|------|---------|
| Iqra Nawaz | DT-22005 |
| Sameen Fatima | DT-22027 |
| Laiba Nadeem | DT-22028 |

---

## 🏗️ System Architecture

The pipeline follows a **Medallion (3-Layer)** architecture:

```
Raw Data (CRM + ERP CSVs)
        │
        ▼
  🥉 Bronze Layer  ←  Raw ingestion via SQL scripts
        │
        ▼
  🥈 Silver Layer  ←  Cleaning, deduplication, standardization
        │
        ▼
  🥇 Gold Layer    ←  Star Schema: fact_sales + dim_customers + dim_products
        │
        ▼
  📊 Power BI Dashboard + 🤖 ML Models
```

---

## 🛠️ Tools & Technologies

| Component | Tool / Technology |
|-----------|------------------|
| Database Management | Microsoft SQL Server |
| ETL Implementation | SQL Queries & Stored Procedures |
| Data Modeling | Star Schema |
| Query Language | SQL |
| Reporting & Dashboards | Power BI (DAX Measures) |
| ML Models | Python (scikit-learn, pandas, NumPy) |
| Notebook Environment | Google Colab |

---

## 📁 Repository Structure

```
DWBI_COURSE_PROJECT/
│
├── datasets/                   # Raw CRM and ERP source data (CSV files)
│
├── docs/                       # Architecture and design documentation
│   ├── etl.drawio              # ETL flow diagram
│   ├── data_architecture.drawio
│   ├── data_catalog.md         # Dataset descriptions and metadata
│   ├── data_flow.drawio
│   └── data_models.drawio      # Star schema diagram
│
├── scripts/                    # SQL scripts for ETL pipeline
│   ├── bronze/                 # Raw data extraction and loading
│   ├── silver/                 # Cleaning and transformation
│   └── gold/                   # Analytical model creation
│
├── tests/                      # Data quality check scripts
│
├── ML_model.ipynb              # Churn prediction + customer segmentation (Python)
├── Visualization.pbix          # Power BI dashboard file
├── DWBI_PROJECT_REPORT.docx    # Full project report
├── README.md
└── LICENSE
```

---

## 📊 Power BI Dashboard

The dashboard visualizes the Gold Layer data and tracks key business KPIs:

| KPI | Value |
|-----|-------|
| 💰 Total Sales | ~29 Million |
| 📈 Profit Margin | ~39% |
| 🌍 Top Regions | United States, Australia |
| 🏆 Best-Selling Products | Mountain-200, Road-150 |

**Dashboard Visuals:** Sales by Product (bar chart) · Sales by Country (pie chart) · Sales & Profit Over Time (line chart)

---

## 🤖 Predictive Analytics & ML Models

Two ML models were developed in Python to extend BI capabilities from *descriptive* to *predictive and prescriptive* analytics.

### (A) Customer Churn Prediction — Logistic Regression

**Goal:** Identify customers likely to stop purchasing.

**Model Performance:**
- **Accuracy: 98.9%**
- Precision (churned class): 0.82
- Recall (churned class): 1.00

**Key Feature Insights (by Odds Ratio):**

| Feature | Odds Ratio | Interpretation |
|---------|------------|---------------|
| days_since_last_purchase | 4.24×10⁷ | Strongest churn driver — inactive customers are highest risk |
| avg_order_value | 15.67 | High one-time buyers are more likely to churn |
| total_orders | 5.53 | Frequent orders strongly reduce churn |
| customer_tenure | 1.36 | Longer relationships slightly reduce churn |
| total_sales | 0.06 | Higher lifetime spending greatly reduces churn |

**Business Use:** Proactively flag at-risk customers; enable personalized re-engagement campaigns.

---

### (B) Customer Segmentation — K-Means Clustering

**Goal:** Identify natural customer groups based on purchasing behavior.  
**Optimal k:** 4 clusters (determined via Elbow Method)

| Cluster | Segment | Key Characteristics | Recommended Action |
|---------|---------|--------------------|--------------------|
| 0 | High-Value, At-Risk | Very high sales but ~266 days inactive | Re-engage via loyalty offers |
| 1 | New & Low-Value | New customers, small first purchases | Nurture for repeat sales |
| 2 | Active & Loyal | Frequent, consistent buyers | Reward and retain |
| 3 | Mid-Value, Occasional | Medium spenders, infrequent visits | Cross-sell complementary products |

**Business Use:** Enables targeted marketing; provides customer personas for CRM strategy alignment.

---

### Combined Insight

> The **Churn Model** tells *"who might leave"*, while the **Clustering Model** tells *"who they are"*. Together, they reveal the business's biggest challenge: **retaining high-value one-time buyers** — shifting focus from acquisition to retention.

---

## 🚀 Getting Started

### Prerequisites

- Microsoft SQL Server (or SQL Server Express)
- Power BI Desktop
- Python 3.x with: `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`

### Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/dwbi-crm-erp-analytics.git
   ```

2. Load raw datasets from `datasets/` into SQL Server using scripts in `scripts/bronze/`

3. Run Silver layer scripts for cleaning, then Gold layer scripts for the star schema

4. Open `Visualization.pbix` in Power BI Desktop and connect to your SQL Server instance

5. For ML models, open `ML_model.ipynb` in Jupyter/Colab and upload `sales_details.csv` and `cust_info.csv` from `datasets/`

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
