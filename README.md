# 📊 Sales Performance & Distribution Analytics for an FMCG Distributor | Python · PostgreSQL · Power BI

**Author:** Dan Le
**Date:** November 2026
**Tools Used:** Python (pandas, SQLAlchemy, Google Drive API), PostgreSQL, SQL, Power BI

---

## 📑 Table of Contents
1. [📌 Background & Overview](#-background--overview)
2. [📂 Dataset Description & Data Structure](#-dataset-description--data-structure)
3. [📥 Data Ingestion (Bronze Layer)](#-data-ingestion-bronze-layer)
4. [🧹 Data Cleaning & Testing (Silver Layer)](#-data-cleaning--testing-silver-layer)
5. [⭐ Data Modeling (Gold Layer)](#-data-modeling-gold-layer)
6. [📊 Visualization & Analysis](#-visualization--analysis)
7. [🔎 Insight & Recommendation](#-insight--recommendation)

---

## 📌 Background & Overview

### 🎯 Objective

**📖 What is this project about?**

**VietDist** is a fictional **FMCG trading & distribution company** (training case) operating in **3 regions** (Miền Bắc, Miền Trung, Miền Nam). Its sales data was spread across **10 Excel/CSV files** on Google Drive, and every report was **built by hand**.

This project builds an **end-to-end data pipeline** (**Google Drive → Python → PostgreSQL → Power BI**) on the **Medallion Architecture** (**Bronze → Silver → Gold**) to:
- ✔️ **Automate** data collection, cleaning and testing
- ✔️ Track sales performance against **multi-version targets** (v1, v2…)
- ✔️ Keep reports **historically accurate** when reps **change region or team**
- ✔️ Monitor **distribution channels**, **fill rate** and **promotion impact**

### 👤 Who is this project for?
- ✔️ **Sales Director & Regional Managers**
- ✔️ **Head of Distribution & Channel**
- ✔️ **Data / BI Team**

### ❓ Business Questions
- **Is each rep, team and region on track** against the **target plan in effect**?
- **How does actual compare** with the **original plan (v1)**?
- **Which channels and distributors** drive order value?
- **How good is the fill rate (OTIF)**, and **do promotions lift sales**?

---

## 📂 Dataset Description & Data Structure

### 📌 Data Source
- **Source:** Google Drive folder, read through a **Google Service Account**
- **Size:** **10 source files**, year **2024**
- **Format:** `.csv`, `.xlsx`, `.xlsb`

## 📊 Data Structure & Relationships

### 1️⃣ Tables Used

<details>
<summary><b>Click to expand — 10 source files</b></summary>

| File | Description |
|---|---|
| **sales_transactions** | Sales line items |
| **sales_target_plan** | Monthly target per rep, **one sheet per plan version** |
| **customer_master** | Customers |
| **product_master** | Products, category, cost |
| **distributor_orders** | Orders from distributors (`.xlsb`) |
| **distributor_master** | Distributor tier, region, channel |
| **employee_master** | Sales reps |
| **territory_mapping** | Region mapping |
| **return_transactions** | Returned goods |
| **promotion_program** | Promotion campaigns |

</details>

### 2️⃣ Data Architecture

```mermaid
flowchart LR
    A[Google Drive<br/>CSV · XLSX · XLSB] --> B[Python loaders]
    B --> C[(Bronze)] --> D[(Silver)] --> E[(Gold)] --> F[Power BI]
    B -. run log .-> L[(raw.ingest_log)]
```

| Layer | Schema | Content |
|---|---|---|
| **Bronze** | `bronze`, `raw` | **Raw data**, all columns as text, plus metadata. Every run is logged in `raw.ingest_log` |
| **Silver** | `silver` | **Cleaned, typed, deduplicated** tables, each with **SQL tests** |
| **Gold** | `gold` | **Star schema** (dimensions, facts, mart) for Power BI |

### 3️⃣ Repository Structure
```
01_ingestion/     Python: Drive connector, file parser, loaders
02_bronze/        ingest_log table
03_silver/        10 staging models + tests
04_gold/          dimensions, facts, mart
05_powerbi/       Power BI dashboard (.pbix)
```

---

## 📥 Data Ingestion (Bronze Layer)

### 1️⃣ Parse Every File Format
One parser handles **CSV, Excel and binary Excel (`.xlsb`)**. For **Vietnamese text**, it tries **UTF-8** first and falls back to **Windows-1258**.

```python
def parse_file(content, filename):
    if filename.endswith(".csv"):
        try:
            return pd.read_csv(io.BytesIO(content), encoding="utf-8-sig")
        except UnicodeDecodeError:
            return pd.read_csv(io.BytesIO(content), encoding="cp1258")
    if filename.endswith(".xlsb"):
        return pd.read_excel(io.BytesIO(content), engine="pyxlsb")
    return pd.read_excel(io.BytesIO(content))
```

### 2️⃣ Load Raw Data with Metadata
**Rule:** every column is stored as **text**, so **one bad value cannot break a load**. Each row gets **4 metadata columns**: **`source_file`**, **`source_platform`**, **`ingested_at`**, **`batch_id`**.

### ⚡ 3️⃣ One Loader for All Files, with No Duplicate Loads
`load_all.py` loads **every file in the folder**
📬 **Contact:** [LinkedIn](https://www.linkedin.com/in/<your-handle>)
