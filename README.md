# movies-quality-etl-redshift-pipeline
A complete serverless ETL pipeline that extracts movie dataset from S3, performs Data Quality checks using AWS Glue, filters only high-quality movies (IMDB Rating ≥ 8.5), and loads clean data into AWS Redshift. Includes SNS notifications for job status.


## Movies Quality ETL Pipeline to Redshift

A complete **ETL pipeline** that processes movie data, applies data quality checks, and loads only **high-quality movies** into AWS Redshift Data Warehouse.

## 🎯 Project Objective
To ingest **only quality movies** (high IMDB rating, complete data) from raw CSV into AWS Redshift using modern AWS services.

## 🛠 Tech Stack
- **AWS S3** - Raw data storage
- **AWS Glue Crawler** - Auto schema detection
- **AWS Glue Data Quality** - Quality rules
- **AWS Glue Visual ETL** - Data processing pipeline
- **AWS Redshift** - Final Data Warehouse
- **AWS EventBridge** - Event triggering
- **AWS SNS** - Email notifications

## 📊 Project Architecture

<img width="952" height="843" alt="image" src="https://github.com/user-attachments/assets/dad6784b-e052-4766-a938-350558170a30" />


## ✨ Features
- Automatic Data Quality Check (IMDB Rating ≥ 8.5)
- Only quality records loaded into Redshift
- Bad records stored separately in S3
- Email notification on job success/failure
- Fully serverless architecture

## 📁 Project Workflow

1. **Raw Data** → Upload CSV in S3 (`movies-data-analysis013/input/`)
2. **Glue Crawler** → Creates table in Glue Catalog 
3. **Data Quality Rules** → Checks data quality
4. **Glue Visual ETL** → Filters quality movies + loads to Redshift
5. **Redshift** → Final clean data stored
6. **SNS Notification** → Email alert after job completion

<img width="1851" height="638" alt="image" src="https://github.com/user-attachments/assets/839650e3-90d7-41f7-88b4-d30cb7d2a167" />


## 🗃️ AWS Resources Created

- **S3 Buckets**: `movies-data-analysis013`, `movie-temp21`
- **Glue Database**: `airline-datamart`
- **Glue Crawler**: `crawler-movie-dataset`
- **Glue ETL Job**: `ETL_Movie_Data_Analysis`
- **Redshift Schema**: `movie`
- **Redshift Table**: `movie.imdb_movie_rating`
- **SNS Topic**: `test-topic`

## 🚀 How to Run This Project

1. Upload CSV file in S3
2. Run Glue Crawler
3. Run Glue Visual ETL Job
4. Check data in Redshift
5. Receive email notification via SNS

## 📈 Results
- **66 High-Quality Movies** successfully loaded into Redshift
- Only movies with good IMDB rating and complete data are stored

- <img width="1452" height="382" alt="image" src="https://github.com/user-attachments/assets/add8678d-ea93-4254-a65b-77bfdc19603e" />


## 🔮 Future Improvements
- Daily automatic trigger using EventBridge
- Star Schema design
- Power BI / QuickSight Dashboard
- Incremental data loading

## 👤 Connect with Me

**Mohammad Karim**  
Data Engineering | AWS Cloud Enthusiast

- **📧Email**: karimcse07@gmail.com
- **📱Mobile**: +91 7065053815
- **🔗LinkedIn**: LinkedIn https://www.linkedin.com/in/mohammad-karim-973811258
---

**Built with ❤️ for learning AWS Data Engineering**
