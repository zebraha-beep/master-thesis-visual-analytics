# 📊 Visual Analytics for Exploring the Role of Data Visualization in Diverse Industrial Contexts

**Author:** Jihye Kim
**Degree:** M.Sc. Data Science
**University:** University of Europe for Applied Sciences, Potsdam
**Submitted:** August 25, 2025
**Supervisors:** Prof. Dr. T. A. Khan · Mr. S. Faiz

---

## Abstract
This thesis investigates how visual analytics (VA) transforms complex industrial data into actionable intelligence across four major sectors. It develops a systematic framework showing that interactive visualization is the critical bridge between raw data accumulation and strategic decision-making — enabling domain experts to analyze and validate large-scale multivariate datasets without deep statistical expertise.

---

## Datasets

| Dataset | Description | Size |
|---|---|---|
| Industrial PPI | Domestic PPI by NACE Rev.2 sector · Jan 2021 – Oct 2024 | 24 manufacturing sectors |
| US E-Commerce | Multi-dimensional sales data · Products, geography, customer segments, shipping modes | 2020 |
| Global Education | Enrollment, completion, literacy, gender gaps, unemployment correlation | 202 countries |
| US Real Estate | Price, location, size, listing status across all US states | 2.2M+ listings |

---

## Visualizations

### Part 1 — Industrial PPI (NACE Rev.2)
- Stacked Bar Chart: PPI by Month and Industry Sector
- Pie Chart: Count of Records by Industry Sector (Top 20)
- Heatmap: Count of Records by Industry Sector
- Radar Chart: Count of Records by Industry Sector
- Waterfall Chart: Sum of PPI by Industry Sector
- Donut Chart: Count of Records by Industry Sector (Top 20)

### Part 2 — US E-Commerce
- Heatmap: Count of Records by Category
- Bar Chart: Count of Records by City
- Multi Pie Charts: Count by City and Product Name
- Multi Pie Charts: Sum of Sales by City and Ship Mode
- Heatmap: Sum of Sales by City (Top 50)

### Part 3 — Global Education
- Pie Chart: Female Lower Secondary Completion Rate (Top 20)
- Bubble Map: Completion Rate by Country (202 countries)
- Horizontal Bar Chart: Unemployment Rate by Country
- Grouped Bar Chart: Unemployment Rate vs Math Proficiency
- Pie Chart: Youth Female Literacy Rate (Top 20)

### Part 4 — US Real Estate
- Pie Chart: Sum of Price by City (Top 20)
- Area Chart: Sum of House Size by State
- Heatmap: Count of Records by Status and City

---

## Key Findings

| Dataset | Key Finding |
|---|---|
| Industrial PPI | Basic Metals showed highest volatility; Food Products rose 31% (2021–2023) |
| US E-Commerce | Top 20% of markets generate ~80% of revenue (Pareto distribution) |
| Global Education | Post-Soviet systems lead in female secondary completion; Sub-Saharan Africa shows persistent gender gaps |
| US Real Estate | Location is primary price determinant; FL, NY, CA dominate aggregate market value |

---

## Tech Stack
Python · Pandas · NumPy · Matplotlib · Seaborn · Amazon QuickSight · R (tidyverse, forecast) · Tableau · Power BI
