# movies-quality-etl-redshift-pipeline
A complete serverless ETL pipeline that extracts movie dataset from S3, performs Data Quality checks using AWS Glue, filters only high-quality movies (IMDB Rating ≥ 8.5), and loads clean data into AWS Redshift. Includes SNS notifications for job status.
