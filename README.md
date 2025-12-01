>>Delta Lake Assignment – Overview (Short Description)

This project demonstrates how to build a Delta Lake–based data pipeline for an e-commerce company (ShopEZ) using Databricks. The pipeline ingests daily order data, applies transformations, stores the data in Delta format with partitioning, and showcases important Delta Lake features.

✔ Key Steps Implemented

Data Ingestion
Loaded sample order dataset into a Spark DataFrame and added a derived column order_date.

Delta Table Write with Partitioning
Wrote data as a Delta table partitioned by country and order_date to improve query performance.

Partition Verification & Pruning
Verified partitions in DBFS and ran filtered queries to show improved performance using partition pruning.

Delta Lake Time Travel
Updated certain rows and queried older versions of the Delta table to demonstrate time-travel support.

Schema Evolution
Added new fields (payment_method, coupon_code) and wrote new data using mergeSchema=True.

Updates & Deletes
Performed Delta operations:

Updated some orders to CANCELLED.

Deleted orders below a certain amount.

Optimization (Bonus)
Used OPTIMIZE and optional ZORDER to compact small files and improve read performance.

Small Files Problem (Bonus)
Explained how too many partitions create small files and how OPTIMIZE resolves this issue.

🎯 Outcome

This assignment demonstrates efficient data storage, ACID reliability, schema flexibility, and performance optimizations possible using Delta Lake on Databricks.
