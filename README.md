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
Age = 
VAR RefDate = MAX ( fact_premiums[date] )
RETURN
    DATEDIFF ( dim_customer[dob], RefDate, YEAR )

Age Group = 
SWITCH(
    TRUE(),
    'dim_customer'[Age] >= 18 && 'dim_customer'[Age] <= 24, "18 - 24",
    'dim_customer'[Age] >= 25 && 'dim_customer'[Age] <= 30, "25 - 30",
    'dim_customer'[Age] >= 31 && 'dim_customer'[Age] <= 40, "31 - 40",
    'dim_customer'[Age] >= 41 && 'dim_customer'[Age] <= 50, "41 - 50",
    'dim_customer'[Age] >= 51 && 'dim_customer'[Age] <= 65, "51 - 65",
    'dim_customer'[Age] > 65, "65+",
   
)


Total Revenue = SUM('fact_premiums'[final_premium_amt(INR)])

Total Customers = DISTINCTCOUNT('fact_premiums'[customer_code])

DRG = DIVIDE([Total Revenue], DISTINCTCOUNT(dim_date[date]), 0)

DCG = DIVIDE([Total Customers], DISTINCTCOUNT(dim_date[date]), 0)

Last Month Revenue = 
CALCULATE (
    [Total Revenue],
    PREVIOUSMONTH ( dim_date[date] )
)

Last Month Customers = 
CALCULATE (
    [Total Customers],
    PREVIOUSMONTH ( dim_date[date] )
)

Revenue MoM % = 
DIVIDE(
    [Total Revenue] - [Last Month Revenue],
    [Last Month Revenue]
)

Customer MoM % = 
DIVIDE(
    [Total Customers] - [Last Month Customers],
    [Last Month Customers]
)

Est Settlement Amt = 
SUMX(
    fact_premiums,
    fact_premiums[final_premium_amt(INR)] * RELATED(fact_settlements[settlement %])
)


Total Policies = DISTINCTCOUNT('fact_premiums'[Policy_id])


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



