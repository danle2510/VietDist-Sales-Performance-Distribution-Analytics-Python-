# 📊 Sales Performance & Distribution Analytics for an FMCG Distributor | Python · PostgreSQL · Power BI

**Author:** Dan Le
**Date:** November 2026
**Tools Used:** Python, PostgreSQL, SQL, Power BI

---

## 📑 Table of Contents
1. [📌 Background & Overview](#-background--overview)
2. [📂 Dataset Description & Data Structure](#-dataset-description--data-structure)
3. [📥 Data Ingestion (Bronze Layer)](#-data-ingestion-bronze-layer)
4. [🧹 Data Profiling & Cleaning (Silver Layer)](#-data-profiling--cleaning-silver-layer)
5. [⭐ Data Modeling (Gold Layer)](#-data-modeling-gold-layer)
6. [📊 Visualization & Analysis](#-visualization--analysis)
7. [🔎 Insight & Recommendation](#-insight--recommendation)

---

## 📌 Background & Overview

### 🎯 Objective

**📖 What is this project about?**

**VietDist** is a fictional **FMCG trading & distribution company** (training case) operating in **3 regions**, with **200+ sales reps** and **1,500+ distributors**. Its sales data was spread across **10 Excel/CSV files** on Google Drive, and every report was **built by hand**.

This project builds an **end-to-end data pipeline** (**Google Drive → Python → PostgreSQL → Power BI**) on the **Medallion Architecture** (**Bronze → Silver → Gold**) to:
- ✔️ **Automate** data collection and cleaning
- ✔️ Track sales performance against **multi-version targets**
- ✔️ Keep reports **historically accurate** when reps or distributors **change region or tier**
- ✔️ Monitor **distribution channels**, **fill rate** and **promotion impact**

### 👤 Who is this project for?
- ✔️ **Sales Director & Regional Managers**
- ✔️ **Head of Distribution & Channel**
- ✔️ **Data / BI Team**

### ❓ Business Questions
- **Is each rep, team and region on track** against the **target plan in effect**?
- **How does actual compare** with the **original plan (v1)** and with **last year**?
- **Which channels and distributors** drive order value?
- **How good is the fill rate (OTIF)**, and **do promotions lift sales**?

---

## 📂 Dataset Description & Data Structure

### 📌 Data Source
- **Source:** Google Drive (department files)
- **Size:** **10 source files**
- **Format:** `.csv`, `.xlsx`, `.xlsm`, `.xlsb`

## 📊 Data Structure & Relationships

### 1️⃣ Tables Used

<details>
<summary><b>Click to expand — 10 source files</b></summary>

| ID | File | Format | Refresh | Description |
|---|---|---|---|---|
| SRC-01 | **sales_transactions** | `CSV` | Daily | Sales line items |
| SRC-02 | **sales_target_plan** | `XLSX` | Per revision | Monthly target per rep, **multiple versions** |
| SRC-03 | **customer_master** | `CSV` | Weekly | Customer information |
| SRC-04 | **product_master** | `XLSM` | Monthly | Product, category, cost |
| SRC-05 | **distributor_orders** | `XLSB` | Daily | Orders from distributors |
| SRC-06 | **distributor_master** | `CSV` | Weekly | Distributor tier, region, channel |
| SRC-07 | **employee_master** | `XLSX` | On change | Rep region / team |
| SRC-08 | **territory_mapping** | `XLSX` | Quarterly | Region mapping |
| SRC-09 | **return_transactions** | `CSV` | Daily | Returned goods |
| SRC-10 | **promotion_program** | `XLSX` | Per campaign | Promotion campaigns |

</details>

### 2️⃣ Data Architecture

```mermaid
flowchart LR
    A[Google Drive<br/>CSV · XLSX · XLSM · XLSB] --> B[Python loaders]
    B --> C[(Bronze<br/>raw)] --> D[(Silver<br/>staging)] --> E[(Gold<br/>dwh)] --> F[Power BI]
```

| Layer | Schema | Content |
|---|---|---|
| **Bronze** | `raw` | **Raw data**, loaded as-is, with metadata |
| **Silver** | `staging` | **Cleaned, typed, deduplicated, tested** data |
| **Gold** | `dwh` | **Star schema + mart tables** for Power BI |

---

## 📥 Data Ingestion (Bronze Layer)

### 1️⃣ Connect to Google Drive & Parse Files
- A **Google Service Account** reads every file in the source folder.
- One **`file_parser`** module handles **all 4 formats**:
  - **XLSB** → `pyxlsb`
  - **XLSM** → `openpyxl` (**macros ignored**)
  - **CSV** → **UTF-8** for **Vietnamese text**

### 2️⃣ Load Raw Data with Metadata
**Rule:** every column is stored as **`TEXT`**, so **one bad value cannot break a load**. Each row gets **4 metadata columns**:

| Column | Description |
|---|---|
| **`_source_file`** | Original file name |
| **`_source_platform`** | `google_drive` / `onedrive` |
| **`_ingested_at`** | Load timestamp |
| **`_batch_id`** | Unique ID per pipeline run |

<details>
<summary><b>Click to expand — Loader code (sales_transactions)</b></summary>

```python
def run():
    batch_id = str(uuid.uuid4())
    engine = get_engine()
    files = list_files_in_folder(FOLDER_ID)

    for f in files:
        try:
            raw_bytes = download_file_as_bytes(f['id'])
            df = parse_file(raw_bytes, f['name'])
            df = add_metadata(df, f['name'], 'google_drive', batch_id)
            rows = load_to_bronze(df, 'sales_transactions', if_exists='append')
            # write SUCCESS to raw.ingest_log
        except Exception as e:
            # write FAILED + error_message to raw.ingest_log
            print(f'ERROR: {f["name"]} — {e}')
```

</details>

### ⚠ 3️⃣ Handle Multi-Version Sales Targets
**Challenge:** the target file gets a **new version every time the plan is revised** (**v1, v2, v3…**), stored either as separate files or as separate sheets. **This is the hardest part of the project.**

**Action:**
- ✔️ Read and store **every version**, and **NEVER overwrite** an old one
- ✔️ Remove the **"TỔNG" (total) rows**
- ✔️ **Unpivot** the wide month columns (**T1…T12**) into **long format**

---

## 🧹 Data Profiling & Cleaning (Silver Layer)

### 1️⃣ Data Profiling
**Before any cleaning**, every `raw.*` table was profiled for **row count**, **% null in key columns** and **number of duplicates**.

```sql
SELECT COUNT(*)                                   AS total_rows,
       COUNT(*) - COUNT(customer_id)              AS null_customer_id,
       COUNT(*) - COUNT(DISTINCT order_line_id)   AS duplicate_rows
FROM raw.sales_transactions;
```

📄 **Key Findings** and how each issue was handled are documented in **[`docs/data_issues.md`](docs/data_issues.md)**.

### 2️⃣ Cleaning Rules
Applied to **all 10 staging tables**:
- ✔️ **Cast** every column to its **correct data type** (`date`, `numeric`, `text`)
- ✔️ **Remove** `null` / `'nan'` strings and **trim** text
- ✔️ **Deduplicate** on the **business key**
- ✔️ **Test** `not_null` + `unique` on every primary key → **Target: 0 test failures**

### ⚡ 3️⃣ Target Versioning Logic
| Target month | v1 (Jan) | v2 (Jul) | v3 (Oct) | Version in effect |
|---|---|---|---|---|
| **Jan – Jun** | ✓ | | | **v1** |
| **Jul – Sep** | ✓ | ✓ | | **v2** |
| **Oct – Dec** | ✓ | ✓ | ✓ | **v3** |

➡️ **Solution:** each target row carries **`version`**, **`effective_from`**, **`effective_to`** and **`is_latest`**, which supports both **Actual vs Plan in effect** and **Actual vs v1**.

---

## ⭐ Data Modeling (Gold Layer)

### 1️⃣ Star Schema

<details>
<summary><b>Click to expand — Tables</b></summary>

| Table | Type | Description | History |
|---|---|---|---|
| **`dim_date`** | Dimension | Day → year, **fiscal year (Sep–Aug)** | Static |
| **`dim_employees`** | Dimension | Reps + region/team history | **SCD Type 2** |
| **`dim_distributors`** | Dimension | Tier, region, channel | **SCD Type 2** |
| **`dim_customers`** | Dimension | Customers, loyalty tier | SCD Type 1 |
| **`dim_products`** | Dimension | Product, category, cost | SCD Type 1 |
| **`fact_sales`** | Fact | **1 row per line item** | — |
| **`fact_targets`** | Fact | **Rep × month × version** | **Temporal** |
| **`fact_returns`** | Fact | Returned goods | — |
| **`mart_sales_vs_target`** | Mart | Actual vs target by month/rep | — |
| **`mart_distributor_performance`** | Mart | Distributor KPIs | — |

</details>

### ⚡ 2️⃣ SCD Type 2 — Keeping History Correct
**Problem:** when a rep **moves region**, the **old sales must stay** with the **old region**.

➡️ **Solution:** **close the old record**, **create a new one**, and join facts **BY DATE**:

```sql
JOIN dwh.dim_employees e
  ON e.employee_code = f.employee_code
 AND f.order_date BETWEEN e.effective_from AND e.effective_to
```

### 3️⃣ Fiscal Year
**Fiscal year = 1 Sep – 31 Aug.** For example, both `2023-10-01` and `2024-01-01` fall in **FY2023**.

---

## 📊 Visualization & Analysis

### 1️⃣ Sales Performance Overview
![Sales Performance](images/sales_performance.png)

- **KPIs:** **Net Revenue**, **Target**, **Achievement %**, **YoY**, **Forecast %**, **Returns**, **Active Customers**
- **Visuals:** Actual vs Target by month, **Actual vs Plan Version**, **Top 10 customers**, **Employee ranking**, **Product performance**

### 2️⃣ Distribution & Channel Performance
![Distribution & Channel](images/distribution_channel.png)

- **KPIs:** **Total Orders**, **Order Value**, **Fill Rate (OTIF)**, **On-time Rate**, **Active Distributors**, **Avg Lead Time**
- **Visuals:** Order trend, **Channel mix**, **Region × Tier**, **Distributor performance**, **Promotion before vs during**

---

## 🔎 Insight & Recommendation

<!-- TODO: confirm each number after fixing the Target and YoY measures -->

| # | 🔍 Insight | ➡️ Recommendation |
|---|---|---|
| 1 | **Traditional Trade** contributes **~42%** of order value, ahead of **E-commerce (~31%)** and **Modern Trade (~27%)**. | **Prioritize stock availability and fill rate** for TT distributors. |
| 2 | **Fill rate (~34%)** and **on-time rate (~41%)** are **LOW**. | **Identify the distributors and SKUs** behind late or short deliveries. |
| 3 | Promotion results are **mixed**: some campaigns lift sales, **others do not**. | **Measure uplift % and ROI** per campaign, and **stop the ones that do not pay off**. |

**➡️ Key Takeaway: Better Fill Rate in Traditional Trade = The Fastest Path to Revenue Growth**

### 🚀 Next Steps
- [ ] Show the **target for the plan version in effect** each month, plus **YoY** for calendar and fiscal years
- [ ] Add an **alert for distributors with no orders in 30+ days**
- [ ] Add an **Inventory & Days of Supply** page

---

📬 **Contact:** [LinkedIn](https://www.linkedin.com/in/<your-handle>)
