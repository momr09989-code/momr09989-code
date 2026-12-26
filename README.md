# Omar Ebied

**Data Engineering Trainee at DEPI** · Computer Science & IT at Helwan National University · Giza, Egypt

I build SQL and Python pipelines and check that the numbers in a dashboard match the source data. I’m looking for data engineering internships and junior roles.

[LinkedIn](https://www.linkedin.com/in/omar-ebied-data/) · [Portfolio](https://momr09989-code.github.io/portfolio/) · [Project repositories](https://github.com/momr09989-code?tab=repositories)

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
- [SurgeScope](https://github.com/momr09989-code/ride-hailing-surge-prediction) — Selecting ride quotes and comparing models with time-ordered validation.
