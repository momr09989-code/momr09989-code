# Omar Ebied

**Data Engineering Trainee at DEPI** · Computer Science & IT at Helwan National University · Giza, Egypt

I build SQL and Python pipelines and check that the numbers in a dashboard match the source data. I’m looking for data engineering internships and junior roles.

[LinkedIn](https://www.linkedin.com/in/omar-ebied-data/) · [Portfolio](https://momr09989-code.github.io/portfolio/) · [Project repositories](https://github.com/momr09989-code?tab=repositories)

**Tools I use**　SQL · Python · Azure SQL Database · SQL Server · SSIS · Power BI

## Databricks accreditation

**Academy Accreditation - Databricks Fundamentals** · Databricks Academy · December 26, 2026

[View certificate](https://momr09989-code.github.io/portfolio/#databricks-fundamentals) · [Verify credential](https://credentials.databricks.com/13c0a87e-dc54-4296-b57d-9da4185031ce)

| Skill | What I learned |
| --- | --- |
| **Databricks** | How a lakehouse lets engineers and analysts work with the same underlying data. |
| **Data Intelligence Platform** | How metadata gives teams context about what a dataset contains and how it’s used. |
| **Data Management Platforms** | How catalogs, access controls and lineage help teams find trusted data and trace a report back to its source. |

## Selected data engineering work

### [Nabd Masr · Traffic and transit on Azure](https://github.com/ahmeddaoud07/nabd-masr-data-platform)

How do you show the latest position of each bus alongside changing road speeds? For our DEPI capstone, **I designed the Azure SQL tables and wrote the T-SQL views** behind the dashboard. They cover six roads in Cairo and Alexandria, track 18 simulated buses and show two-hour speed trends.

**Data flow**　Traffic, weather and simulated GPS → Azure SQL Database → T-SQL views → Streamlit

### [Banking transactions · SQL Server warehouse](https://github.com/momr09989-code/banking-transactions-segmentation)

Our team loaded **1,056,320 transactions across 4,500 accounts** from the Berka dataset. The SSIS audit showed zero rejected rows. We compared the Power BI report with the warehouse totals to check that the figures agreed.

**Data flow**　Berka ledger → SSIS → SQL Server star schema → Power BI and DAX

## How I check data quality

In a retail ETL project, I combined Excel reference data with store and online sales from text and CSV files. I used SSIS lookups to validate customer and product IDs, then routed invalid rows to a table with a reason for each rejection.

| Input sales | Accepted | Rejected | Unaccounted for |
| ---: | ---: | ---: | ---: |
| 14 | 11 | 3 | **0** |

## More projects

- [Secure student records](https://github.com/momr09989-code/secure-student-records) — SQL Server access controls and 68 database checks across five user roles.
- [Satellite telemetry](https://github.com/momr09989-code/space-weather-satellite-analytics) — Aligning time series for solar power forecasting without using future observations.
- [SurgeScope](https://github.com/momr09989-code/ride-hailing-surge-prediction) — I selected 307,408 Lyft quotes for our prediction study after finding that all 385,663 Uber quotes had the same multiplier.
