# IT Expenditure Analysis — Power BI Dashboard

## Project Overview
This project analyzes enterprise **IT expenditure** across business units, geographic regions, IT functions, and cost categories using **Microsoft Power BI**. The objective is to provide financial transparency into **Actual vs. Forecast vs. Planned** IT spending, uncover root causes of budget variances, and support data-driven cost optimization.

### Core Business Question
> **How can the organization monitor, explain, and optimize its IT expenditure across regions, departments, and cost categories?**

---

## Executive KPI Summary (Full Year)

| Metric | Value |
| :--- | :--- |
| **Total Actual Spend** | **$866.41M** |
| **Total Planned Budget** | **$900.40M** |
| **Total Forecasted Spend** | **$890.54M** |
| **Variance vs. Plan ($)** | **-$33.99M** *(Under Budget)* |
| **Variance vs. Plan (%)** | **-3.77%** |
| **Variance vs. Forecast ($)** | **-$24.13M** *(-2.71%)* |
| **Dataset Scope** | **93,729 records** · 12 Months · 6 Regions · 23 Countries · 7 Business Areas · 5 IT Areas |

---

## Data Preparation & Data Modeling

1. **Multi-Sheet Consolidation (Power Query):**
   * Combined the `Data` sheet (`81,610` rows covering Jan–Aug Actuals and full-year Forecast/Plan) with the `Future Data` sheet (`12,119` rows covering Sep–Dec Actuals) via **Append Queries** into a complete 12-month dataset (`93,729` rows).
   * Disabled load on the staging `Future Data` query to keep the semantic model lightweight.
2. **Data Cleaning & Standardization:**
   * Standardized field naming (`Cost element name` → `Cost Element Name`), verified currency/numeric data types, and replaced missing (`null`) entries in `Actual`, `Forecast`, and `Plan` with `0`.
3. **Star-Schema Date Modeling:**
   * Created a dedicated **`Month_Dim`** lookup table (`Month` and `Month_Num` 1–12) linked via a **one-to-many (`1:*`)** single-direction relationship to `Data[Date]`, sorting month labels chronologically from **Jan to Dec**.
4. **Core DAX Measures:**
   * `Total Actual = SUM('Data'[Actual])`
   * `Total Forecast = SUM('Data'[Forecast])`
   * `Total Plan = SUM('Data'[Plan])`
   * `Variance vs Plan = [Total Actual] - [Total Plan]`
   * `Variance vs Plan % = DIVIDE([Variance vs Plan], [Total Plan], 0)`
   * `Variance vs Forecast = [Total Actual] - [Total Forecast]`
   * `Variance Color = IF([Variance vs Plan] > 0, "#D64550", "#1E8449")` *(Red = Overspend, Green = Under Budget)*

---

## Dashboard Pages

### Page 1: `Executive Overview`
* **Interactive Slicers:** Filter dynamically by `Region`, `Business Area`, and `Month`.
* **Headline KPI Cards:** Displays `Total Actual`, `Total Plan`, `Total Forecast`, `Variance vs Plan ($)`, and `Variance vs Plan (%)`.
* **Monthly IT Spend Trend (Combo Chart):** Compares monthly `Total Actual` columns against `Total Plan` and `Total Forecast` lines from January to December.
* **Budget Variance by Region (Clustered Bar Chart):** Highlights regional overspending in red and savings in green.
* **Actual IT Spend by Cost Element Group (Treemap):** Visualizes spend concentration across Labor, Depreciation & Amortization, Hardware & Software, Other, and Shared Services.

### Page 2: `Department & Cost Drilldown`
* **Interactive Slicers:** Filter by `Region`, `IT Area`, and `Cost Element Group`.
* **Actual vs. Plan Spend by IT Area (Clustered Bar Chart):** Compares planned vs. actual spending across Functional, BU Support, Infrastructure, Governance, and Enablement.
* **Budget Variance by Business Area (Clustered Bar Chart):** Identifies which business divisions exceeded or stayed within budget.
* **Detailed Cost Breakdown (Expandable Matrix):** Multi-level hierarchy (`Cost Element Group` → `Cost Element Sub Group`) with conditional color formatting on dollar and percentage variances.

---

## Key Analytical Findings

### 1. Seasonality & Year-End December Surge
* Although the organization finished **$33.99M (-3.77%) under plan** for the full year, spending fluctuated sharply across months.
* **January** started **-$28.25M (-32.58%) under plan** ($58.46M actual vs. $86.71M plan), and spending remained below plan for most of the year.
* **December** saw a sharp year-end surge to **$94.56M actual vs. $73.04M plan (+$21.52M / +29.46% overspend)**—driven by **Infrastructure (+$15.07M)**, **Labor (+$11.23M)**, and **Hardware & Software (+$9.02M)**.

### 2. Regional Performance (Europe vs. USA)
* **USA** accounts for **84.5%** of total IT expenditure (**$732.39M**) and drove overall savings at **-$38.54M (-5.00%) under plan**.
* **Europe** was the **only major region to overspend**, finishing **+$7.07M (+6.76%) over plan** ($111.73M actual vs. $104.66M plan), led by **Germany (+$3.08M / +33.54%)**, **United Kingdom (+$2.82M / +6.80%)**, and **Spain (+$2.67M / +54.01%)**. Within Europe, overruns were concentrated in **Hardware & Software (+14.25%)**, **Shared Services (+14.03%)**, and **Other (+180.98%)**.

| Region | Actual | Forecast | Plan | Variance vs. Plan | Variance % |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **USA** | $732.39M | $754.03M | $770.93M | -$38.54M | -5.00% |
| **Europe** | $111.73M | $108.45M | $104.66M | +$7.07M | +6.76% |
| **Latin America** | $11.84M | $13.55M | $13.62M | -$1.78M | -13.07% |
| **Aus and NZ** | $6.79M | $7.52M | $7.32M | -$0.54M | -7.32% |
| **Canada** | $3.36M | $3.87M | $3.87M | -$0.51M | -13.15% |
| **Africa & Asia** | $0.31M | $3.12M | $0.00M | +$0.31M | — |

### 3. IT Area & Business Area Variances
* **Infrastructure** is the **only overspending IT Area** (**+$8.20M / +3.39% over plan**, $250.01M actual) and the **only overspending Business Area** (**+$5.57M / +2.23% over plan**, $255.34M actual).
* **Functional** ($274.05M actual vs. $298.81M plan) delivered the largest savings at **-$24.76M (-8.29%)**, followed by the **BU** business area at **-$15.65M (-11.27%)**.

### 4. Cost Drivers & Labor Mix Shift
* **Labor** represents **52.6% ($455.48M)** of total IT spend. Drilling into sub-groups reveals a clear workforce shift: **External Labor ($260.10M)** ran **+$4.10M (+1.60%) over plan**, whereas **Internal Labor ($195.38M)** finished **-$14.78M (-7.04%) under plan**, indicating heavier reliance on external contractors.
* **Software (+$11.32M / +50.44%)** and **Telecomm (+$11.41M / +120.96%)** recorded the steepest percentage overruns against planned budgets.

---

## Actionable Recommendations

1. **Enforce Q4 Spend Controls to Curb the December Spike:** Audit the **+$21.52M (+29.5%)** December overrun—specifically Infrastructure and Hardware/Software purchases—and introduce stricter Q4 procurement cutoffs.
2. **Conduct a Targeted Budget Review in Europe:** Focus cost-containment efforts on **Germany, the UK, and Spain**, reviewing European Hardware/Software contracts and Shared Services allocations (+14.0% vs. plan).
3. **Optimize External vs. Internal Labor Mix:** Convert recurring **External Labor** contractor roles (+$4.10M over plan) into permanent **Internal Labor** positions where feasible to reduce unit labor costs.
4. **Re-Baseline Infrastructure, Software, and Telecomm Budgets:** Reallocate underutilized funds from **Functional** and **BU** budgets toward **Infrastructure**, while auditing Software license renewals (+50.4%) and Telecomm contracts (+121.0%).

---

## Repository Contents
* `IT Expenditure.pbix` — Complete Power BI Desktop report including Power Query transformations, `Month_Dim` star-schema model, DAX measures, and two interactive dashboard pages.
* `IT Expenditure dataset.xlsx` — Source Excel dataset (`Data` and `Future Data` sheets).
* `README.md` — Project overview, methodology, key findings, and strategic recommendations.
