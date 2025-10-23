# Yelp Business Review-Analysis

## Project Overview

This project implements a complete **Extract, Transform, Load (ETL)** pipeline for analyzing the massive Yelp Review dataset alongside the Yelp Business dataset. It features a scalable, cloud-native architecture using **AWS S3** and **Snowflake**, with a custom **Sentiment Analysis User-Defined Function (UDF)** to enrich the data for deep **SQL**-based analysis.

## 🛠️ Technologies Used

* **Data Source:** Yelp Reviews dataset from Yelp website
* **Data Preparation:** Python (Pandas/JSON)
* **Cloud Storage:** AWS S3
* **Data Warehouse:** Snowflake
* **Analysis:** SQL, Python UDF

## 🚀 Workflow

The project follows these stages:

1.  **Extraction:** The two primary datasets, the large yelp_review JSON and the smaller yelp_businesses JSON, are downloaded and placed into the local data/ directory of the repository.
2.  **Transformation (Initial):** The Python script Yelp_file_split.py is executed to process the massive yelp_review file.
This script performs an essential transformation: it splits the single large JSON into 10 smaller, ingestion-ready JSON files to enable faster, parallel data loading into Snowflake.
3.  **Loading (Staging):** The 10 split review files and the single business file are uploaded to specific prefixes (e.g., /reviews/ and /businesses/) within an AWS S3 bucket.
This S3 bucket acts as the cloud staging area, ready for ingestion into the data warehouse.
4.  **Transformation & Loading (Snowflake):** Created two empty VARIANT tables: yelp_reviews and yelp_businesses to load the raw JSON data from the S3 Stage. 
Created two empty Structured tables: tbl_yelp_reviews and tbl_yelp_businesses to select and load necessary information from the two VARIANT tables.
During the creation of the tbl_yelp_reviews table, the Snowflake Python UDF analyze_sentiment is called to predict and add a sentiment label (Positive/Negative/Neutral) to every review record.
5.  **Analysis:** SQL statements are executed to perform complex joins, CTEs, row number function and aggregations, providing key business insights.