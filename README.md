# Data Analytics Portfolio | Irene Okon

## About Me
I am a data analyst focused on turning raw, messy data into clear business decisions. I don't just build charts; I use data to answer specific business questions, identify inefficiencies, and provide actionable recommendations. 

This repository serves as my central hub. It contains my foundational practice projects across the data stack, while my comprehensive end-to-end projects are hosted in their own dedicated repositories.

##  Technical Toolkit
- **Languages:** Python (pandas, numpy, seaborn, matplotlib), SQL
- **Databases:** PostgreSQL
- **Visualization & BI:** Tableau, Excel (PivotTables, Advanced Formulas)
- **Environments:** VS Code, Jupyter, Git/GitHub

---

##  Capstone Projects (End-to-End)
*These are my flagship projects. Each repository contains the full workflow: problem definition, data cleaning, exploratory analysis, SQL querying, interactive dashboards, and executive memos.*

### 1. [Hospital Readmission Risk Analysis (Healthcare)](https://github.com/1-dara/healthcare-readmission)
**Tools: Python, PostgreSQL, Tableau**

Analyzed 99,493 patient encounters to identify high-risk cohorts for 30-day readmissions. Discovered counter-intuitive risk factors (younger patients and ER history) and delivered a strategic memo to reduce hospital penalties.

### 2. [Telco Customer Churn Analysis (Marketing)](https://github.com/1-dara/telco-churn)
**Tools: Python, Tableau**

Analyzed 7,032 telecom customers to identify churn drivers. Built an executive dashboard with KPIs showing that month-to-month contracts and lack of tech support for fiber optic users are the biggest retention risks.
  
### 3. [Loan Default Risk Analysis (Finance)](https://github.com/1-dara/loan-default-risk)
**Tools: Python, Tableau**

Analyzed 44,005 Lending Club loans to identify default patterns across loan purposes and credit grades. Built a 3-chart Tableau dashboard revealing a 22.36% capital default rate and highlighting Grade G / 60-month loans as highest risk.

### 4. [British Airways Customer Experience Intelligence](https://github.com/1-dara/british-airways-customer-experience)
**Tools: Python, Tableau**

Analyzed 3,456 Skytrax reviews across 7 service dimensions. Built a KPI-driven dashboard identifying WiFi and Inflight Entertainment as the weakest services and "never fly again" as the top complaint.

### 5. [Live Crypto Market Tracker](https://github.com/1-dara/live-crypto-data)
  **Tools: Python, GitHub, Google Sheets, Looker Studio**
  
  Automated data pipeline: Python fetches live CoinGecko API data → GitHub CSV → Google Sheets (`IMPORTDATA`) → Looker Studio live dashboard. Refreshes hourly.

### 6. [Live Weather Dashboard](https://github.com/1-dara/live-weather-data)
  **Tools: Python, GitHub Actions, Google Sheets, Looker Studio**
  
  Automated weather pipeline for 15 African cities: Open-Meteo API → Python → GitHub → Google Sheets → Looker Studio with geospatial map. Refreshes hourly.


### 7. [HIV Surveillance Dashboard: Africa](https://github.com/1-dara/hiv-surveillance)
  **Tools: Python, WHO GHO API, PostgreSQL, Tableau**

  End-to-end public health surveillance pipeline: WHO API ingestion → cleaning → PostgreSQL → SQL analysis → Tableau dashboard covering 51 African countries from 2000 to 2025.

### 8. [Maternal & Child Health Dashboard: Africa](https://github.com/1-dara/maternal-child-health)
  **Tools: Python, WHO GHO API, World Bank API, PostgreSQL, Tableau**

  Dual-API public health analysis across 54 African countries (2000–2023). Identified the "ANC paradox" in Nigeria and Sierra Leone's 1,250-point maternal mortality reduction.
  
### 9. [dbt HIV Surveillance Transformation Layer](https://github.com/1-dara/dbt-hiv-transforms)
  **Tools: dbt Core, PostgreSQL**

  Transformation layer for the HIV surveillance pipeline: takes raw WHO API data loaded into PostgreSQL and builds a clean, analysis-ready view with a calculated death-rate metric.
  
*(More capstones coming soon)*

---

##  Foundational Projects (In this repository)
These projects demonstrate my ability to handle data at each stage of the analytics lifecycle.

### 1. Excel: Business Intelligence & Pivots (`/excel`)
- **Goal:** Perform initial data audits and build executive summaries.
- **Outcome:** Analyzed Superstore data to find that the Central region had a profit margin half that of the West, and identified Furniture as a loss-making category.

### 2. SQL: Business Q&A (`/sql`)
- **Goal:** Extract insights from relational databases using advanced SQL.
- **Outcome:** Wrote a series of 8 queries (using `GROUP BY`, `JOIN`, `CTE`, and `CASE`) to prove that discounts above 40% consistently result in negative profit.

### 3. Python: Data Cleaning & EDA (`/python/superstore-python`)
- **Goal:** Clean raw data and perform statistical exploratory data analysis.
- **Outcome:** Converted text-based dates to datetime objects, engineered a "Days to Ship" feature, and generated scatter plots proving the direct correlation between high discounts and financial losses.

### 4. Tableau: Interactive Dashboards (`/tableau-dashboard`)
- **Goal:** Translate analytical findings into interactive, stakeholder-facing visuals.
- **Outcome:** Built and published dashboards highlighting regional profit margins and sub-category losses. 
  - *[View My Live Tableau Portfolio](https://public.tableau.com/app/profile/irene.peter.okon/vizzes)*

---

##  What I Focus On
1. **Data Integrity:** I don't just run queries; I audit missing values, fix encoding issues, and document my cleaning decisions.
2. **Business Context:** Every project ends with a "so what?" I provide recommendations that a manager can actually act on.
3. **Continuous Growth:** I am actively expanding my portfolio into new industries (Marketing, Finance, Supply Chain) to build versatile analytical skills.

##  Let's Connect
- **LinkedIn:** [Irene Okon](https://www.linkedin.com/in/irene-okon-1a7005432)
- **Email:** [ireneokon01@gmail.com](mailto:ireneokon01@gmail.com)