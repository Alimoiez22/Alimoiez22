# Ali Moiez

**Data Engineer** in Lahore, Pakistan. I build batch and streaming data pipelines, and I test that what they produce is right.

- Data Engineer Intern at **NETSOL Technologies**, Lahore (Sep 2026 to present): batch and streaming pipelines on Google Cloud (Pub/Sub, Dataflow, BigQuery) and Microsoft Fabric (Data Factory, PySpark, Delta Lake on OneLake).
- BSc Computer Science (Artificial Intelligence), Islamia University of Bahawalpur, 2026.
- Portfolio: **[alimoiez22.github.io](https://alimoiez22.github.io/)** · [LinkedIn](https://www.linkedin.com/in/ali-moiez-/)

## Featured projects

| Project | What it shows | Stack |
|---|---|---|
| [**sentinel-aq**](https://github.com/Alimoiez22/sentinel-aq) | Incremental air-quality pipeline on real OpenAQ PM2.5 data from Lahore. Recovers from failures and proves the recovered data matches a golden rebuild, tested against a 15-fault catalogue. | Python, PostgreSQL, PostGIS, Airflow |
| [**ais-mobility-warehouse**](https://github.com/Alimoiez22/ais-mobility-warehouse) | Star-schema warehouse on 15.8M ship-tracking messages that reruns end to end with one command. Data-quality rules removed 42% of records; storing rows in location order made a small-area query 99× faster than a full scan. | PostgreSQL, PostGIS, MobilityDB, Docker |
| [**ais-streaming-lakehouse**](https://github.com/Alimoiez22/ais-streaming-lakehouse) | Flink vs Spark Structured Streaming on a replayed, disordered stream of real ship positions, with every output row checked against an exact DuckDB ground truth. | Kafka, Flink SQL, PySpark, DuckDB, Parquet |
| [**lahore-pm25-mlops**](https://github.com/Alimoiez22/lahore-pm25-mlops) | PM2.5 forecasts for Lahore built on Sentinel-AQ's verified data, always scored against simple baselines. MLflow registry, FastAPI service, drift monitoring. | LightGBM, MLflow, FastAPI, DuckDB |
| [**ais-vessel-type-classification**](https://github.com/Alimoiez22/ais-vessel-type-classification) | Predicts ship type from movement. Shows that splitting segments at random instead of by vessel inflates the score by 0.16. | scikit-learn, DuckDB |
| [**retail-forecasting-inventory-health**](https://github.com/Alimoiez22/retail-forecasting-inventory-health) | Final-year project: Store × SKU sales forecasting (11.28% MAPE vs 17.42% baseline) with a Power BI star schema. | XGBoost, MLflow, FastAPI, Power BI |

Every featured project has automated tests and CI on GitHub Actions.

## Skills

- **Data engineering:** ETL/ELT, batch and streaming pipelines, data warehousing, star-schema modelling, data quality, PySpark, Delta Lake, Kafka, Flink SQL, Airflow
- **Cloud:** Google Cloud (BigQuery, Dataflow, Pub/Sub), Microsoft Fabric (OneLake, Data Factory)
- **Code and databases:** Python, SQL, T-SQL, PostgreSQL, PostGIS, MobilityDB, DuckDB
- **ML and analytics:** scikit-learn, XGBoost, LightGBM, MLflow, Power BI (DAX), Tableau
- **Tools:** Docker, Git, GitHub Actions, FastAPI

## Earlier work

Business-analytics projects from 2025 (Power BI, Excel, Tableau, BigQuery), such as [Cyclistic BI Capstone](https://github.com/Alimoiez22/Cyclistic-BI-Capstone-Project) and the Accenture and Tata virtual internships.

📫 alimoiezasalamrajputt@gmail.com
