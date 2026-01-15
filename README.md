# Insurance Analytics Pilot Dashboard 🛡️📊

**Production-ready Power BI template** for insurance sales analytics, built from real policy, customer, and settlement data. Features dynamic KPIs, growth tracking, and segmentation by sales channel, age group, and geography.

## 🎯 Key Analytics Delivered

| **Metric** | **Granularity** | **Visuals** |
|------------|-----------------|-------------|
| Total Revenue & Customers | Daily/Monthly | KPI cards, trend lines |
| Revenue/Customer Growth % | Day-over-day | Growth rate cards |
| Policies Sold MoM % | Monthly | Trend chart |
| Revenue by Sales Mode | % Split + Trends | Donut, stacked bars |
| Age Group Analysis | Banded (18-24, 25-30...) | Matrix, settlement % |
| City × Age Group | Cross-tab | Revenue/customers matrix |

## 📊 Data Model (Star Schema)


- **1.2M+ policy sales rows** (`fact_premiums.csv`)
- Sales modes: `Offline-Agent`, `Offline-Direct`, `Online-App`, `Online-Website`
- Age banding: `18-24`, `25-30`, `31-40`, `41-50`, `51-65`, `65+`

## 🚀 Key DAX Patterns

### 1. **Trend Toggle** (Revenue ↔ Customers)
```dax
Selected Metric Value :=
VAR Selected = SELECTEDVALUE('Measure Selector'[Metric], "Revenue")
RETURN
SWITCH(Selected, "Revenue", [Total Revenue], "Customers", [Daily Customers])


Revenue Growth % :=
DIVIDE([Total Revenue] - CALCULATE([Total Revenue], DATEADD(dim_date[date], -1, DAY)),
       CALCULATE([Total Revenue], DATEADD(dim_date[date], -1, DAY)))


Age := DATEDIFF(dim_customer[dob], MAX(dim_date[date]), YEAR)


Revenue % by Sales Mode :=
DIVIDE([Total Revenue], CALCULATE([Total Revenue], ALL(fact_premiums[salesmode])))


Global Filters: Sales Mode | Age Group | City | Month | Policy ID
Trend Switch: Revenue ↔ Customer Count  
Drill: Day → Month
Pages: Overview | Sales Mode | Age Group Analysis


data/
├── dim_customer.csv      # 759K customers
├── fact_premiums.csv     # 1.3M policy sales
├── dim_date.csv
├── dim_policies.csv
├── fact_settlements.csv  # Age → settlement %
└── meta_data.txt         # Schema docs


## 📊 Live Dashboard

[![Power BI Dashboard]("https://app.powerbi.com/view?r=eyJrIjoiYjQ4ZTNiN2QtNTZjYS00ZTc5LWEyMzAtYWFhMzk1ZDE1NTcyIiwidCI6ImM2ZTU0OWIzLTVmNDUtNDAzMi1hYWU5LWQ0MjQ0ZGM1YjJjNCJ9")

**Live Demo** 👆 [Click to interact](https://app.powerbi.com/view?r=eyJrIjoiYjQ4ZTNiN2QtNTZjYS00ZTc5LWEyMzAtYWFhMzk1ZDE1NTcyIiwidCI6ImM2ZTU0OWIzLTVmNDUtNDAzMi1hYWU5LWQ0MjQ0ZGM1YjJjNCJ9")



