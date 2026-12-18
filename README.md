<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="Mahdi Kohan (Utana), BI and Data Engineer. Raw data in, woven insight out." src="assets/banner-dark.svg" width="100%">
</picture>

<p align="center">
  <a href="https://dataloomery.com">dataloomery.com</a> ·
  <a href="https://www.linkedin.com/in/mahdikohan">LinkedIn</a> ·
  <a href="mailto:fardkohan@gmail.com">fardkohan@gmail.com</a> ·
  📍 Yerevan · open to roles across the EU and remote
</p>

I turn messy operational data into reports and platforms people trust. In 20 years of IT I went from systems administration to SQL Server and PostgreSQL administration, and from 2020 to 2026 I built BI and data platforms for 30+ retail clients. Now I am building an open-source data platform with dbt, Airflow and BigQuery.

## 🔎 whoami.sql

```sql
SELECT   role, years, proof
FROM     mahdi.career
WHERE    open_to IN ('EU', 'remote')
ORDER BY started DESC;
```

```text
 role                          | years      | proof
-------------------------------+------------+------------------------------------------------------------
 Portfolio & learning          | 2026–now   | Nordlane: PostgreSQL/PostGIS → AWS Lambda → BigQuery,
                               |            | dbt star schemas, Airflow 3, CI, 14 decision records
 Senior BI & database engineer | 2020–2026  | star schemas over 3–4 ERPs for 30+ retail clients,
                               |            | up to 1B+ sales lines, SSIS, SSAS Tabular, Power BI,
                               |            | real-time Debezium CDC → ClickHouse for a client
 SQL Server & PostgreSQL DBA   | 2016–2020  | databases up to 4+ TB, Always On, HA/DR, tuning
 Systems administrator         | 2012–2016  | servers, networks, VMware, Linux, backups
 Started in IT                 | 2006       | retail ERP software, the same business seen
                               |            | from every layer of the stack since
(5 rows)
```

## 🧵 Career lineage

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/career-lineage-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/career-lineage-light.svg">
  <img alt="Career lineage: 2006 started in IT, 2012–2016 systems administrator, 2016–2020 database administrator, 2020–2026 BI, data and DB engineer, now an open-source data platform, next a data team in the EU." src="assets/career-lineage-dark.svg" width="100%">
</picture>

## 🧰 Stack

**Used in production:** Power BI · DAX · Power Query M · SSAS Tabular · SQL Server / T-SQL · SSIS · PostgreSQL · ClickHouse · Debezium · DAX Studio · Tabular Editor · Docker · VMware · Linux · PowerShell · Git · Veeam · NetBird · Mattermost

**Used in my portfolio project:** dbt · Apache Airflow · BigQuery · DuckDB · PostGIS · TypeScript / AWS Lambda (LocalStack) · Python (pytest, pandas) · GitHub Actions

**Learning next:** Kafka · Snowflake · Databricks · Apache Superset · Metabase

## 🔨 Projects

| Project | What it is |
|---|---|
| [**Nordlane Parcel**](https://github.com/mahdicohan/nordlane-data-platform) *(in progress)* | A reproducible data platform for a fictional last-mile delivery company: PostgreSQL/PostGIS, a TypeScript Lambda exporting to an S3 lake, BigQuery, dbt and Airflow, with every design decision recorded. |
| [**Retail analytics lab**](https://github.com/mahdicohan/clickhouse-retail-analytics) *(in progress)* | Synthetic retail data streamed from Python through PostgreSQL and ClickHouse into dashboards, all in containers. |
| [**PowerBIWOW**](https://github.com/mahdicohan/PowerBIWOW) | My solutions to Workout Wednesday Power BI challenges. |

## 🌍 Languages

Persian (native) · English (professional working) · German (B1 course completed, refreshing)

---

<sub>Off the keyboard: former member of Iran's national rock climbing team 🧗</sub>
