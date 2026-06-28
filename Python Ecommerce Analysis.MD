# 🛒 Olist E-Commerce Data Analysis (2016–2018)
**End-to-End Python Data Analysis Project | pandas · matplotlib · seaborn · numpy · Jupyter**

---

## 📌 Project Overview

This project presents a comprehensive end-to-end data analysis of the **Olist Brazilian E-Commerce Marketplace**, using Python as the primary tool for all data cleaning, transformation, analysis, and visualisation. I analysed over **96,000 delivered orders** spanning 2 years to answer five critical business questions that can guide strategic decisions around revenue, logistics, customer geography, sales trends, and payment behaviour.

> Olist is a Brazilian marketplace aggregator that connects small businesses to customers across Brazil — similar to a mini-Amazon.

![My Image](https://github.com/R887645/Olist-E-Commerce-Data-Analysis-2016-2018-/blob/main/dashboard_page1_sales_revenue.png?raw=true)


![My Image](https://github.com/R887645/Olist-E-Commerce-Data-Analysis-2016-2018-/blob/main/dashboard_page2_operations_behaviour.png?raw=true)

The project demonstrates the full data analytics pipeline — from loading and cleaning 8 interrelated CSV files through to interactive dashboards and a business-ready presentation.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3 | Primary language for all analysis |
| pandas | Data loading, cleaning, merging, aggregation |
| matplotlib | Chart creation and visualisations |
| seaborn | Statistical visualisations and styled charts |
| numpy | Numerical operations and linear regression |
| Jupyter Notebook | Interactive coding and documentation environment |

---

## 📂 Repository Structure

```
olist-ecommerce-analysis/
│
├── notebook/
│   └── TDI_Capstone_Olist_Ecommerce.ipynb   # Full Jupyter Notebook
│
├── dashboard/
│   └── Olist_Dashboard.html                  # Interactive HTML dashboard
│
├── charts/
│   ├── chart1_category_revenue.png
│   ├── chart2_category_trend.png
│   ├── chart3_delivery_vs_reviews.png
│   ├── chart4_delivery_boxplot.png
│   ├── chart5_monthly_trend.png
│   ├── chart6_forecast.png
│   ├── chart7_state_analysis.png
│   ├── chart8_avg_revenue_state.png
│   ├── chart9_payment_analysis.png
│   ├── chart10_instalments.png
│   ├── dashboard_page1_sales_revenue.png
│   └── dashboard_page2_operations_behaviour.png
│
├── report/
│   └── Olist_Ecommerce_Capstone_Report.docx  # Full analysis report
│
├── presentation/
│   └── Olist_Ecommerce_Presentation.pptx     # Senior management slides
│
└── README.md
```

---

## 🗄️ Dataset

| Dataset | Records | Source |
|---------|---------|--------|
| Olist Brazilian E-Commerce Public Dataset | 99,441 orders | [Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) |

**Dataset Coverage:** October 2016 – August 2018

The dataset is split across **8 interrelated CSV files:**

| File | Description | Rows |
|------|-------------|------|
| `olist_orders_dataset.csv` | All orders with status and timestamps | 99,441 |
| `olist_order_items_dataset.csv` | Products per order, price and freight | 112,650 |
| `olist_customers_dataset.csv` | Customer ID, city, state | 99,441 |
| `olist_products_dataset.csv` | Product ID, category, dimensions | 32,951 |
| `olist_sellers_dataset.csv` | Seller ID, city, state | 3,095 |
| `olist_order_payments_dataset.csv` | Payment type, instalments, value | 103,886 |
| `olist_order_reviews_dataset.csv` | Review score and comments | 99,224 |
| `product_category_name_translation.csv` | Portuguese to English category names | 71 |

---

## ❓ Research Questions

This analysis is guided by **5 business research questions:**

| # | Research Question | Focus Area |
|---|------------------|------------|
| Q1 | Which product categories generate the most revenue, and which are declining? | Revenue & Products |
| Q2 | How does delivery time impact customer review scores? | Logistics & Satisfaction |
| Q3 | What are the monthly sales trends, and what does the future look like? | Sales Trends & Forecast |
| Q4 | Which states/regions have the most valuable customers? | Customer Geography |
| Q5 | What payment methods are most popular, and how do they relate to order value? | Payment Behaviour |

---

## ⚙️ Project Pipeline

```
Phase 1 → Library Imports & Setup
Phase 2 → Loading All 8 Datasets
Phase 3 → Initial Data Exploration
Phase 4 → Data Cleaning & Validation
Phase 5 → Merging into Master DataFrame
Phase 6 → Analysis & Visualisation (5 Research Questions)
Phase 7 → Summary Dashboard
Phase 8 → Key Findings Summary
```

---

## 🧹 Phase 1–3: Setup, Loading & Exploration

### Libraries Used

```python
import pandas as pd          # Data loading and manipulation
import matplotlib.pyplot as plt   # Chart creation
import matplotlib.ticker as mticker  # Axis formatting
import seaborn as sns         # Statistical visualisations
import numpy as np            # Numerical operations
import warnings

warnings.filterwarnings('ignore')
sns.set_theme(style='whitegrid')
plt.rcParams['figure.figsize'] = (12, 6)
```

### Initial Exploration

All 8 datasets were loaded and inspected for shape, column names, data types, and missing values before any cleaning was applied.

| Dataset | Rows | Missing Value Action |
|---------|------|---------------------|
| orders | 99,441 | Date conversion + status filter |
| order_items | 112,650 | None required |
| customers | 99,441 | None required |
| products | 32,951 | Category translation merge |
| sellers | 3,095 | None required |
| payments | 103,886 | None required |
| reviews | 99,224 | None required |
| category_translation | 71 | None required |

---

## 🧹 Phase 4: Data Cleaning & Validation

### Step 1 — Date Conversion

All five timestamp columns were converted from string to datetime format to enable time-based calculations.

```python
date_columns = [
    'order_purchase_timestamp',
    'order_approved_at',
    'order_delivered_carrier_date',
    'order_delivered_customer_date',
    'order_estimated_delivery_date'
]
for col in date_columns:
    orders[col] = pd.to_datetime(orders[col])
```

### Step 2 — Status Filtering

Only delivered orders were retained for revenue and customer analysis.

```python
orders_delivered = orders[orders['order_status'] == 'delivered'].copy()
# Result: 96,470 delivered orders from 99,441 total
```

### Step 3 — Missing Delivery Dates

A check confirmed that **less than 5%** of delivered orders had a missing customer delivery date — these were dropped following standard data cleaning practice, representing negligible data loss.

```python
orders_delivered = orders_delivered.dropna(
    subset=['order_delivered_customer_date']
)
```

### Step 4 — Engineered Columns

Two new columns were created for use in trend and delivery analysis:

```python
# Year-Month for trend charts (e.g. '2017-05')
orders_delivered['order_month'] = (
    orders_delivered['order_purchase_timestamp'].dt.to_period('M')
)

# Delivery time in days
orders_delivered['delivery_days'] = (
    orders_delivered['order_delivered_customer_date'] -
    orders_delivered['order_purchase_timestamp']
).dt.days
```

### Step 5 — State Name Mapping

Brazilian 2-letter state codes were mapped to full state names for cleaner chart labels.

```python
state_names = {
    'SP': 'São Paulo', 'RJ': 'Rio de Janeiro',
    'MG': 'Minas Gerais', 'RS': 'Rio Grande do Sul', ...
}
master['customer_state'] = master['customer_state'].map(state_names)
```

---

## 🔄 Phase 5: Merging into Master DataFrame

All relevant tables were merged sequentially using pandas joins — mirroring a SQL JOIN approach.

```python
# Step 1: Delivered orders + order items
master = orders_delivered.merge(order_items, on='order_id', how='inner')

# Step 2: Add product details
master = master.merge(products, on='product_id', how='left')

# Step 3: Add English category names
master = master.merge(category_translation, on='product_category_name', how='left')

# Step 4: Add customer location
master = master.merge(customers, on='customer_id', how='left')

# Add revenue column
master['total_revenue'] = master['price'] + master['freight_value']
```

**Final master DataFrame shape:** 112,194 rows × 35 columns

---

## 📊 Phase 6: Analysis & Findings

### Q1 — Revenue by Product Category

**Top 10 Categories by Total Revenue:**

| Rank | Category | Total Revenue (R$) |
|------|----------|-------------------|
| 1 | health_beauty | R$ 1,412,090 |
| 2 | watches_gifts | R$ 1,264,017 |
| 3 | bed_bath_table | R$ 1,225,209 |
| 4 | sports_leisure | R$ 1,118,063 |
| 5 | computers_accessories | R$ 1,032,604 |
| 6 | furniture_decor | R$ 880,330 |
| 7 | housewares | R$ 758,392 |
| 8 | cool_stuff | R$ 691,681 |
| 9 | auto | R$ 669,320 |
| 10 | garden_tools | R$ 567,146 |

**Bottom 10 Categories (Declining/Weak):**

| Rank | Category | Total Revenue (R$) |
|------|----------|-------------------|
| 1 | fashio_female_clothing | R$ 3,218 |
| 2 | fashion_sport | R$ 2,658 |
| 3 | la_cuisine | R$ 2,389 |
| 4 | arts_and_craftmanship | R$ 2,184 |
| 5 | diapers_and_hygiene | R$ 2,046 |
| 6 | flowers | R$ 1,599 |
| 7 | home_comfort_2 | R$ 1,171 |
| 8 | cds_dvds_musicals | R$ 955 |
| 9 | fashion_childrens_clothes | R$ 599 |
| 10 | security_and_services | R$ 325 |

> **Revenue gap: R$ 1,412,090 (top) vs R$ 325 (bottom)**

---

### Q2 — Delivery Time vs Customer Satisfaction

| Review Score | Avg Delivery Days | Interpretation |
|-------------|------------------|----------------|
| 1 star | 20.6 days | Very slow — customers severely dissatisfied |
| 2 stars | 17.1 days | Slow — noticeable dissatisfaction |
| 3 stars | 13.8 days | Average — neutral experience |
| 4 stars | 11.4 days | Fast — customers generally satisfied |
| 5 stars | 10.2 days | Fastest — customers highly satisfied |

> **Key insight:** 1-star orders take 2× longer to arrive than 5-star orders. Delivering under 10 days consistently produces 5-star reviews.

```python
# Delivery days calculation
delivery_reviews = orders_delivered.merge(
    reviews[['order_id', 'review_score']], on='order_id', how='inner'
)
avg_delivery_by_score = (
    delivery_reviews.groupby('review_score')['delivery_days']
    .mean().round(1).reset_index()
)
```

---

### Q3 — Monthly Sales Trends & Forecast

A **linear regression forecast** using numpy was applied to project revenue 6 months beyond the dataset.

```python
x_vals = np.arange(len(monthly_sales))
y_vals = monthly_sales['total_revenue'].values

# Fit linear regression
coeffs = np.polyfit(x_vals, y_vals, deg=1)
slope, intercept = coeffs

# Monthly revenue growth rate
print(f'Revenue growing by R$ {slope:,.0f} per month')
# Result: R$ 51,843 per month
```

| Metric | Value |
|--------|-------|
| Order growth 2017 → 2018 | 775% |
| Monthly revenue growth rate | R$ 51,843/month |
| Peak month | November 2017 (Black Friday) |
| Forecasted December 2018 | R$ 1,256,000 |

---

### Q4 — Customer Geography

| State | Total Revenue | Unique Customers | Avg Revenue/Customer |
|-------|--------------|-----------------|---------------------|
| São Paulo | R$ 5,768,518 | 40,494 | R$ 142.45 |
| Rio de Janeiro | R$ 2,055,402 | 12,350 | R$ 166.43 |
| Minas Gerais | R$ 1,818,892 | 11,354 | R$ 160.20 |
| Rio Grande do Sul | R$ 861,279 | 5,344 | R$ 161.17 |
| Paraná | R$ 781,709 | 4,923 | R$ 158.79 |
| Santa Catarina | R$ 595,128 | 3,546 | R$ 167.83 |
| Bahia | R$ 591,138 | 3,256 | R$ 181.55 |
| Distrito Federal | R$ 346,123 | 2,080 | R$ 166.41 |
| Goiás | R$ 334,212 | 1,957 | R$ 170.78 |
| Espírito Santo | R$ 317,658 | 1,995 | R$ 159.23 |

> **Key insight:** Bahia leads in average spend per customer at R$ 181.55 — a hidden high-value market despite lower total volume.

---

### Q5 — Payment Behaviour

| Payment Type | Transactions | % Share | Avg Order Value |
|-------------|-------------|---------|----------------|
| Credit Card | 74,579 | 74.0% | R$ 162.25 |
| Boleto | 19,784 | 19.0% | R$ 144.11 |
| Voucher | 5,775 | 5.5% | R$ 62.43 |
| Debit Card | 1,528 | 1.5% | R$ 139.61 |

> **Key insight:** Credit card dominates at 74% with the highest average order value. The most popular instalment choice is 1 month — customers pay in full rather than splitting.

---

## 📊 Phase 7: Dashboards

Two summary dashboards were built using matplotlib subplots, combining all charts into two full-page views.

**Dashboard 1 — Sales & Revenue:**
- Top 15 categories by revenue
- Revenue trend 2017 vs 2018
- Monthly sales trend (dual axis)
- Revenue forecast

**Dashboard 2 — Operations & Behaviour:**
- Avg delivery time by review score
- Top 10 states by revenue
- Payment method pie chart
- Credit card instalment preferences

---

## 📈 Phase 8: Key Findings Summary

| Metric | Value |
|--------|-------|
| Total Delivered Orders | 96,470 |
| Total Unique Customers | 96,096 |
| Total Revenue | R$ 15,428,307 |
| Avg Order Value | R$ 159.83 |
| Avg Delivery Time | 12.0 days |
| Avg Review Score | 4.16 / 5.0 |
| 1-star avg delivery | 20.6 days |
| 5-star avg delivery | 10.2 days |
| Monthly growth rate | R$ 51,843/month |
| Top state | São Paulo — R$ 5.77M |
| Top category | health_beauty — R$ 1.41M |
| Top payment method | Credit Card — 74% of transactions |

---

## 💡 Key Recommendations

| # | Recommendation | Business Value |
|---|---------------|----------------|
| 1 | Scale health_beauty & watches_gifts through seller recruitment | Invest in proven revenue leaders |
| 2 | Deliver under 10 days to consistently earn 5-star reviews | Every day saved = higher satisfaction |
| 3 | Prepare for November Black Friday — platform's peak month | Inventory and logistics readiness |
| 4 | Expand marketing into Bahia, Goiás and Distrito Federal | High avg spend per customer |
| 5 | Protect and enhance the credit card checkout experience | 74% of revenue flows through card |

---

## 📄 Deliverables

| Deliverable | Description |
|-------------|-------------|
| `TDI_Capstone_Olist_Ecommerce.ipynb` | Full Jupyter Notebook with code, comments and outputs |
| `Olist_Dashboard.html` | Interactive HTML dashboard with slicers and labelled charts |
| `Olist_Ecommerce_Capstone_Report.docx` | Detailed Word report — methodology, findings, recommendations |
| `Olist_Ecommerce_Presentation.pptx` | PowerPoint slides for senior management |
| `dashboard_page1_sales_revenue.png` | Dashboard 1 — Sales & Revenue |
| `dashboard_page2_operations_behaviour.png` | Dashboard 2 — Operations & Behaviour |

---

## 👩‍💻 Author

**Abdul-Azeez Rofiah Kehinde**
Data Analyst · Business Intelligence Professional · Power Platform Enthusiast

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?logo=linkedin)](https://www.linkedin.com/in/rofiah-abdul-azeez/)
[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-navy)](https://rofiahportfolio.mystrikingly.com/)

---

## 📚 References

1. Olist (2018). *Brazilian E-Commerce Public Dataset by Olist*. Kaggle. https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce
2. McKinney, W. (2022). *Python for Data Analysis, 3rd Edition*. O'Reilly Media.
3. Hunter, J.D. (2007). *Matplotlib: A 2D Graphics Environment*. Computing in Science & Engineering, 9(3), 90–95.
4. Waskom, M. (2021). *Seaborn: Statistical Data Visualization*. Journal of Open Source Software, 6(60), 3021.

---

*This project was completed as part of the TDI Python Data Analysis Capstone Programme.*
**[Access the Notebook Here](https://github.com/R887645/Olist-E-Commerce-Data-Analysis-2016-2018-/blob/main/TDI%20Python%20Data%20Analysis%20Capstone%20Project.ipynb)**
