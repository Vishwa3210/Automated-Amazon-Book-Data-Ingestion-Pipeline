# Automated-Amazon-Book-Data-Ingestion-Pipeline
End-to-End Web Scraping ETL Using Airflow &amp; PostgreSQL automates the extraction of book data from Amazon, cleans and deduplicates it using Pandas, and loads it into PostgreSQL. Apache Airflow orchestrates daily scheduling, task dependencies, retries, and reliable data ingestion.
Overview
This project implements an end-to-end ETL (Extract, Transform, Load) pipeline using Apache Airflow to orchestrate web scraping, data transformation, and relational data storage. The pipeline extracts book metadata from Amazon search results, cleans and deduplicates the data, and loads it into a PostgreSQL database on a scheduled basis.
The project demonstrates core data engineering concepts including DAG design, task orchestration, dependency management, XCom usage, and database integration.

Architecture
ETL Flow:
Extract – Scrape Amazon search pages using requests and BeautifulSoup
Transform – Clean, deduplicate, and structure data using pandas
Load – Persist processed data into PostgreSQL using Airflow hooks
Orchestration: Apache Airflow
Storage: PostgreSQL
Language: Python

Key Implementation Details
User-Agent Spoofing: Custom headers are used to mimic browser behavior and avoid request blocking.
Pagination Handling: Iterates through multiple Amazon result pages until the required number of records is collected.
Data Quality Controls: Duplicate book titles are removed before loading.
Failure Handling: DAG includes retry logic and configurable retry delays.
Idempotency: Table creation is safe to run multiple times using CREATE TABLE IF NOT EXIS
