# AWS Data Engineering Project

## Project Overview
This project demonstrates an **end-to-end data engineering pipeline** built on AWS using services such as **S3, Glue, Athena, Redshift, and Spark**. The pipeline ingests raw data, performs transformations, and stores processed data for analysis and visualization.  

The goal of this project is to simulate a real-world data engineering workflow and showcase cloud-based data pipeline design, ETL operations, and data analytics.

---

## Architecture
![Architecture Diagram](docs/architecture.png)  
*Optional: Add a diagram showing S3 → Glue → Redshift → Athena/QuickSight workflow.*

---

## AWS Services Used
- **Amazon S3**: Storage for raw and processed data.
- **AWS Glue**: ETL service to process and transform data.
- **Amazon Athena**: Query processed data directly from S3.
- **Amazon Redshift**: Cloud data warehouse for analytics.
- **Apache Spark**: Distributed data processing engine used via Glue jobs.
- **Amazon QuickSight** *(optional)*: Data visualization for analytics dashboards.

---

## Features / Enhancements I Added
- Created custom **Spark DataFrame transformations** including window functions and aggregations.
- Implemented **UDFs** for complex column transformations.
- Added **data validation and cleaning steps** to handle missing and corrupted records.
- Optimized ETL workflow using **repartitioning, coalesce, and caching** for performance.
- Included **sample queries and analytics dashboards** for processed data.

---

## How to Run the Project

1. **Clone the repository**
```bash
git clone https://github.com/Omshree3/aws-data-engineering-project.git
cd aws-data-engineering-project
