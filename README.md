<h1 align="center">Hi, I'm Sai Teja Kolagani 👋</h1>
<p align="center"><b>AWS Data Engineer</b> · AWS · Python · SQL · Snowflake</p>
<p align="center">Bengaluru, India · <a href="https://www.linkedin.com/in/sai-teja-kolagani">LinkedIn</a> · <a href="mailto:saiteja.kolagani@gmail.com">Email</a></p>

---

## 👨‍💻 About me

I'm a AWS Data Engineer at **Tata Consultancy Services (TCS)** with 2+ years of experience supporting AWS and Snowflake data pipelines on an enterprise event-integration platform.

- 🔄 Keep a scheduled, bidirectional sync of **~200 events/day** running between enterprise CRM systems and third-party event platforms, orchestrated by **Step Function workflows** (Lambda, Glue, EventBridge). And supporting **250+ Step Functions in Production***.
- 📊 Built a **Glue → Snowflake monitoring pipeline** that replaced daily manual workflow checks with a single query showing each Step Function workflow's latest status
- 🐞 Closed **21+ Azure DevOps bugs** and deployed fixes across **DEV, QA and PROD** using Terraform
- 🔍 Strong on **idempotent loads, reconciliation, root cause analysis and failure recovery**
- 🧑‍🤝‍🧑 Acting point of contact for a 10-member AWS Integration Support team

## ⭐ Featured project: DataForge – DVD Rental Data Platform

An end-to-end, serverless **Medallion** pipeline (Bronze → Silver / Quarantine → Gold) on AWS and Snowflake. It ingests 15 DVD Rental source tables and builds an incremental Gold layer.

```mermaid
flowchart LR
    A[S3 Landing<br/>CSV + ready marker] --> B[Step Functions]
    B --> C[Lambda: Initialize Batch<br/>DynamoDB idempotency]
    C --> D[S3 Bronze<br/>raw CSV, partitioned]
    D --> E[Lambda: Silver Transformation<br/>Pandas + PyArrow]
    E --> F[S3 Silver<br/>Parquet]
    E --> Q[S3 Quarantine<br/>rejected rows + reason]
    F --> G[Snowflake Silver<br/>stored procedures + audit]
    G --> H[Lambda: Gold Transformation<br/>DynamoDB watermarks]
    H --> I[Snowflake Gold<br/>3 dims + 2 facts via MERGE]
```

| Capability | How it's done |
|---|---|
| **Orchestration** | AWS Step Functions with status checks and a failure path after every stage |
| **Idempotency** | DynamoDB table keyed on `upload_batch_id` stops duplicate batches from being processed twice |
| **Data quality** | Pandas + PyArrow standardise records, validate business keys and detect duplicates; bad rows go to Quarantine with a reason code |
| **Reconciliation** | `source rows = Silver rows + Quarantine rows` checked per table and batch (observed run: 4,581 = 1,767 + 2,814) |
| **Warehouse loading** | Snowflake stage, file format and parent/child stored procedures, with a table-level load audit |
| **Incremental Gold** | Snowflake `MERGE` into `DIM_CUSTOMER`, `DIM_FILM`, `DIM_STORE`, `FACT_RENTAL`, `FACT_PAYMENT`; a per-target DynamoDB watermark only advances after a successful write |
| **Observability** | Step Functions execution history, CloudWatch logs, Snowflake audit data |

**Stack:** Python · Pandas · PyArrow · NumPy · AWS Lambda · S3 · Step Functions · DynamoDB · CloudWatch · Snowflake · SQL

👉 **[View the repository](https://github.com/saiteja-kolagani/dataforge-dvd-rental-platform.git)**

## 🛠️ Tech stack

| | |
|---|---|
| **Languages** | Python, SQL, Pandas, PyArrow, NumPy |
| **AWS** | Glue, Lambda, S3, Step Functions, EventBridge, CloudWatch, DynamoDB, IAM, Secrets Manager |
| **Data warehouse** | Snowflake, ODS design, incremental loads, MERGE/UPSERT, stored procedures |
| **Data engineering** | ETL/ELT, Medallion architecture, idempotent processing, data quality validation, reconciliation, failure recovery, RCA |
| **Tools** | Git, GitHub, Azure DevOps, Terraform |

## 🌱 Currently

- 🎯 Preparing for **AWS Certified Data Engineer – Associate (DEA-C01)**
- 📚 Learning **PySpark** and **dbt**

## 📫 Let's connect

- LinkedIn: [linkedin.com/in/sai-teja-kolagani](https://www.linkedin.com/in/sai-teja-kolagani)
- Email: [saiteja.kolagani@gmail.com](mailto:saiteja.kolagani@gmail.com)

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=saiteja-kolagani&show_icons=true&hide_border=true" alt="GitHub stats" />
</p>
