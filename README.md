# 🌍 Global Conflicts Data Engineering Project

**Objective:** Build a real-world **AWS data engineering pipeline** to clean, transform, and optimize conflict data for analysis.  

✅ Focus: ETL pipeline, Parquet optimization, partitioning, and Athena queries.  

---

## 🛠 Tech Stack & AWS Services

| Service | Role |
|---------|------|
| **AWS S3** | Store raw & processed data 🗄️ |
| **AWS Glue** | ETL & transformations 🔧 |
| **AWS Athena** | Query & analyze data 📊 |
| **PySpark / Python** | ETL scripting 🐍 |

---

## 📂 Dataset

- **Source:** [UCDP Global Conflict Data](https://ucdp.uu.se/downloads/) 🌐  
- **Raw Size:** 76 MB  
- **Columns:** `year`, `country`, `conflict_type`, `deaths`, `notes`  
- **Goal:** Transform raw CSV → Parquet → partition by `year`  

---

## 🚀 Project Steps (Step-by-Step)

### 1️⃣ Upload Raw Data to S3
- Bucket: `s3://global-conflict-dataset-analysis/raw/`  
- File type: CSV  
- ✅ Creates the **raw data lake layer**

---

### 2️⃣ Glue Crawler
- Crawls raw S3 data → builds **Glue Data Catalog table**  
- Table: `global_conflicts_raw`  
- ✅ Makes dataset queryable via Athena

---

### 3️⃣ Glue ETL Job
- Reads raw data from Glue Catalog  
- 🔹 Cleans data:
  - Removes duplicates  
  - Drops nulls  
- 🔹 Converts CSV → Parquet  
- 🔹 Partitions data by `year`  
- Writes processed data to: `s3://global-conflict-dataset-analysis/processed/`  

**Impact:**  
- Data scanned reduced: **76 MB → 1.14 MB**  
- Queries faster and cheaper  
- Fully scalable for large datasets

---

### 4️⃣ Athena Queries
```sql
-- Total conflicts
SELECT COUNT(*) FROM processed_conflicts;

-- Filtered query
SELECT country, deaths 
FROM processed_conflicts 
WHERE year = 2020;

-- Column pruning example
SELECT country FROM processed_conflicts;
