# Hi, I'm Victor 👋

### Senior Data Engineer focused on scalable, reliable data pipelines and analytics engineering

I help companies turn raw data into accurate, timely data products, from batch and streaming pipelines to warehouses and the dashboards leadership uses to make decisions.

[LinkedIn](https://www.linkedin.com/in/victor-luiz-oliveira-silva/) · [Email](mailto:vlosgyn@gmail.com) · [GitHub](https://github.com/victorlos)

---

## 😀 About me

I'm a data engineer from Brazil with **8+ years of experience** across big tech, consulting and early-stage startups. Today I'm a **Senior Data Engineer at Pinterest**, building pipelines that support the Ads, Measurement, SalesOps and FinOps teams.

What I focus on:

- **Data pipelines at scale** with Spark, Trino, Airflow and Iceberg
- **Streaming and near real-time data** with Kafka and Flink
- **Analytics engineering**: layered, tested data models with dbt and Snowflake
- **Data warehousing and BI**: from source systems such as SAP HANA and Oracle to executive dashboards
- **AI-assisted data work**: LLM-powered pipelines and AI tooling to work faster

---

## 🚀 Highlights

- 💰 Increased the ads-organic dataset join rate by **3%+**, unlocking the analysis behind an ad-load optimization that delivered up to **1.1% revenue lift on a $300M/month stream** at Pinterest.
- ⚡ Optimized critical Spark SQL queries from **~22 hours to under 30 minutes (44x faster)**, preventing pipeline failures and saving over **$10K/year** in compute.
- 🧾 Led the migration of a **SOX-compliant billing pipeline** to a near real-time Iceberg source with **zero discrepancies**, landing data **3h earlier**. The migration pattern was later adopted by **15+ downstream tables**.
- 📡 Built a custom Airflow sensor for third-party S3 ingestion, delivering competitive analytics to Sales **2 days earlier** on average.
- 🤖 Built AI-powered pipelines that enrich the data catalog for newly created tables.
- 🏥 Built a health tech startup's data platform from scratch on AWS, including Kafka-based streaming dashboards for **ICU monitoring during COVID-19**.

---

## ⚙️ Technologies and tools

**Languages and processing**

![Python](https://img.shields.io/badge/Python-008080?style=flat&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-008080?style=flat&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache%20Spark-008080?style=flat&logo=apachespark&logoColor=white)
![Trino](https://img.shields.io/badge/Trino%20(Presto)-008080?style=flat&logo=trino&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-008080?style=flat&logo=dbt&logoColor=white)

**Orchestration and streaming**

![Apache Airflow](https://img.shields.io/badge/Apache%20Airflow-008080?style=flat&logo=apacheairflow&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-008080?style=flat&logo=apachekafka&logoColor=white)
![Apache Flink](https://img.shields.io/badge/Apache%20Flink-008080?style=flat&logo=apacheflink&logoColor=white)

**Storage, lakehouse and warehouses**

![Apache Iceberg](https://img.shields.io/badge/Apache%20Iceberg-008080?style=flat)
![Apache Hive](https://img.shields.io/badge/Apache%20Hive-008080?style=flat&logo=apachehive&logoColor=white)
![Snowflake](https://img.shields.io/badge/Snowflake-008080?style=flat&logo=snowflake&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-008080?style=flat&logo=databricks&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-008080?style=flat&logo=postgresql&logoColor=white)
![Oracle](https://img.shields.io/badge/Oracle-008080?style=flat)
![SAP HANA](https://img.shields.io/badge/SAP%20HANA-008080?style=flat&logo=sap&logoColor=white)

**Cloud and infrastructure**

![AWS](https://img.shields.io/badge/AWS%20(S3%20%7C%20EMR%20%7C%20Redshift%20%7C%20Athena)-008080?style=flat&logo=amazonwebservices&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-008080?style=flat&logo=docker&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-008080?style=flat&logo=terraform&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-008080?style=flat&logo=githubactions&logoColor=white)

**BI and visualization**

![Power BI](https://img.shields.io/badge/Power%20BI-008080?style=flat)
![Apache Superset](https://img.shields.io/badge/Apache%20Superset-008080?style=flat&logo=apachesuperset&logoColor=white)
![QlikView](https://img.shields.io/badge/QlikView-008080?style=flat)

---

## 🚧 Selected projects

### [aviation-weather-investigation](https://github.com/victorlos/aviation-weather-investigation)

How much does weather really delay U.S. flights? An end-to-end analytics engineering project that combines U.S. flight performance data (BTS) with daily NOAA weather observations to measure how rain, wind, storms, fog and freezing conditions affect delays and cancellations.

- **dbt running natively on Snowflake** (dbt Projects on Snowflake), with a tested, layered data model
- Airports matched to the nearest weather station with Snowflake's `HAVERSINE` function
- Daily **incremental** weather refresh orchestrated with Snowflake Tasks and `MERGE`
- CI/CD with **GitHub Actions** and the Snowflake CLI

### [stream-wikimedia](https://github.com/victorlos/stream-wikimedia)

A streaming pipeline that reads the public Server-Sent Events feed of every edit made to a Wikimedia project and produces each event to Kafka.

- Python producer → **Kafka** → **Flink** jobs
- Kafka Connect sink to **Snowflake**, with **dbt** staging models and fact marts
- Infrastructure as code with **Terraform** and a local stack with **Docker Compose**

### [usdt-brl-usd-weekend-predictability](https://github.com/victorlos/usdt-brl-usd-weekend-predicatbility)

If USDT-BRL rises over the weekend, does USD-BRL also rise when markets open on Monday? An exploratory analysis of whether crypto stablecoin rates can predict the traditional FX market. *(work in progress)*

---

## 🎓 Certifications and education

- **Astronomer** Certification DAG Authoring for Apache Airflow 3 (2026)
- **Astronomer** Certification for Apache Airflow 3 Fundamentals (2026)
- **Astronomer** Certified for AI Orchestration Fundamentals (2026)
- **SnowPro® Associate**: Platform Certification (2026)
- **AWS** Certified Cloud Practitioner (2024)
- Postgraduate degree in **Big Data** (2023)
- Bachelor's degree in **Computer Engineering** (2022)

---

## 💬 Contact

I'm always happy to talk about:

- Data engineering roles and collaborations
- Streaming, lakehouse and analytics engineering architectures
- Spark and SQL performance tuning

Reach me on [LinkedIn](https://www.linkedin.com/in/victor-luiz-oliveira-silva/) or by [email](mailto:vlosgyn@gmail.com).
