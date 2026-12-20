# Mahmoud Abdelbary

**Data Engineer** — Riyadh, Saudi Arabia

I build pipelines that turn messy public data into something a person can act on:
ingestion, a clean warehouse layer, a dimensional model, and a number that answers
a question.

## What I work with

`Python` · `SQL` · `PostgreSQL` · `Airflow` · `PySpark` · `AWS (S3, Glue, RDS)` ·
`Power BI` · `DAX` · `Docker` · `Git`

## Projects

### [Cyber Threat Intelligence Data Platform](https://github.com/abdelbarymahmoud2-arch/cyber-threat-intelligence-platform)
Turns NVD, CISA KEV and FIRST EPSS feeds plus an asset inventory into one ranked
queue of what to fix first. Medallion architecture (raw → typed → dimensional),
a galaxy schema in PostgreSQL, a documented 0-100 risk score, and alerts above 85.
Runs with `docker compose`, offline on bundled sample payloads or against the live
feeds.

`Python` `PostgreSQL` `Airflow` `Docker` `Streamlit` `Power BI`

### [Mobolist Catalogue Tracker](https://github.com/abdelbarymahmoud2-arch/mobolist-scraper)
A scraper with a memory: it reads the Mobolist phone catalogue and, on every run,
labels each product NEW, UPDATED or UNCHANGED by comparing a record hash with the
previous snapshot — including a field-level diff, so a price change is reported as
a price change. Raw HTML is archived per run so any parse can be re-checked.

`Python` `Playwright` `PostgreSQL` `Power BI`

### [GravityBook ETL Data Warehouse](https://github.com/abdelbarymahmoud2-arch/mahmoud_abdelbary)
An end-to-end SSIS solution: transactional source → star schema, SCD Type 2 on the
dimensions, lookups to resolve surrogate keys in the fact tables.

`SQL Server` `SSIS` `Data Warehouse`

## How I work

I would rather ship something that runs and say plainly what it does not do than
ship something that looks complete. Every project here has a "limitations" section
for that reason, and the parts that are easy to get quietly wrong — version ranges,
score arithmetic, change detection — have tests.

## Contact

- Email: abdelbarymahmoud2@gmail.com
- LinkedIn: [mahmoud-abdelbary1](https://www.linkedin.com/in/mahmoud-abdelbary1)
- Location: Riyadh, Saudi Arabia
