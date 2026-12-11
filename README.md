# Ali Moiez

**Data Engineer** in Lahore, Pakistan. I build batch and streaming data pipelines, and I test that what they produce is right.

- Data Engineer Intern at **NETSOL Technologies**, Lahore (Oct 2026 to present; trainee since Sep 2026): batch and streaming pipelines on Google Cloud (Pub/Sub, Dataflow, BigQuery) and Microsoft Fabric (Data Factory, PySpark, Delta Lake on OneLake).
- BS Computer Science, Islamia University of Bahawalpur, 2026.
- Portfolio: **[alimoiez22.github.io](https://alimoiez22.github.io/)** · [LinkedIn](https://www.linkedin.com/in/ali-moiez-/)

## Featured projects

| Project | What it shows and the headline result | Stack |
|---|---|---|
| [**lahore-smog-attribution**](https://github.com/Alimoiez22/lahore-smog-attribution) | Do upwind crop fires explain Lahore's day-to-day winter PM2.5 after weather? Pre-registered test on 644 days: fires add no significant forecast gain; same-day link of +2.4 µg/m³ per 100 upwind fires (95% CI 0.9 to 3.9), checked with a downwind placebo. | Python, NASA FIRMS, ERA5, scikit-learn, statsmodels |
| [**sentinel-aq**](https://github.com/Alimoiez22/sentinel-aq) | Incremental air-quality pipeline on real OpenAQ PM2.5 data from Lahore. Recovers from failures (15-fault catalogue) and proves the result matches a golden rebuild: 48,672 hourly rows, 0 missing, extra or wrong. | Python, PostgreSQL, PostGIS, Airflow |
| [**ais-mobility-warehouse**](https://github.com/Alimoiez22/ais-mobility-warehouse) | Star-schema warehouse on 15.8M ship-tracking messages that reruns end to end with one command. Data-quality rules removed 42% of records; storing rows in location order made a small-area query 99× faster than a full scan. | PostgreSQL, PostGIS, MobilityDB, Docker |
| [**retail-forecasting-inventory-health**](https://github.com/Alimoiez22/retail-forecasting-inventory-health) | Final-year project: Store × SKU sales forecasting on synthetic data (11.28% MAPE vs 17.42% baseline) with a Power BI star schema. | XGBoost, MLflow, FastAPI, Power BI |
| [**lahore-pm25-mlops**](https://github.com/Alimoiez22/lahore-pm25-mlops) | PM2.5 forecasts for Lahore on Sentinel-AQ's verified data, always scored against simple baselines: 39.6 µg/m³ lower error than persistence at 12 hours (95% CI 26.0 to 53.0). MLflow registry, FastAPI service, drift monitoring. | LightGBM, MLflow, FastAPI |

Every featured project has automated tests and CI on GitHub Actions. Each README lists the tools and why they were chosen, the build steps, and the problems found along the way.

I build with AI coding assistants. I set the questions, run the checks and approve the design decisions. Much of the code and the first drafts of the write-ups come from the assistant, and each project says which parts.

### More projects

Both have tests and CI. I accepted their design decisions as a batch rather than one by one, so they are listed apart from the featured work.

- [ais-streaming-lakehouse](https://github.com/Alimoiez22/ais-streaming-lakehouse): Flink vs Spark Structured Streaming on a replayed, disordered stream of real ship positions, checked against an exact DuckDB ground truth. Under heavy disorder, 43% of Flink's and 64% of Spark's 5-minute windows were exactly right.
- [ais-vessel-type-classification](https://github.com/Alimoiez22/ais-vessel-type-classification): predicts ship type from movement; splitting segments at random instead of by vessel inflates the score by 0.16.

## Skills

- **Data engineering:** ETL/ELT, batch and streaming pipelines, data warehousing, star-schema modelling, data quality, PySpark, Delta Lake, Kafka, Flink SQL, Airflow
- **Cloud:** Google Cloud (BigQuery, Dataflow, Pub/Sub), Microsoft Fabric (OneLake, Data Factory)
- **Code and databases:** Python, SQL, T-SQL, PostgreSQL, PostGIS, MobilityDB, DuckDB
- **ML and analytics:** scikit-learn, XGBoost, LightGBM, MLflow, Power BI (DAX), Tableau
- **Tools:** Docker, Git, GitHub Actions, FastAPI

## Earlier work

Business-analytics projects from 2025 (Power BI, Excel, Tableau, BigQuery), such as [Cyclistic BI Capstone](https://github.com/Alimoiez22/Cyclistic-BI-Capstone-Project), [British Airways reviews](https://public.tableau.com/app/profile/ali.moiez/viz/CustomerInsightsfromBritishAirwaysReviews/Dashboard1) (Tableau, inspired by Mo Chen), and the Accenture and Tata job simulations on Forage.

## Certifications

- Google Business Intelligence Professional Certificate (Aug 2025)
- Business Analysis Foundations, IIBA (Jun 2025)
- Generative AI for Business Analysts, PMI (Jun 2025)
- SQL and Power BI courses from Codecademy and LinkedIn (May 2025)

Full list on [LinkedIn](https://www.linkedin.com/in/ali-moiez-/).

📫 alimoiezasalamrajputt@gmail.com
