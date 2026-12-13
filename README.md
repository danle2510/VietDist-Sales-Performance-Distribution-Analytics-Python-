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
`load_all.py` loads **every file in the folder** into its own Bronze table. It **reads the ingest log first** and **skips files already loaded successfully**, so the pipeline **can be re-run safely**.

<details>
<summary><b>Click to expand — load_all.py</b></summary>

```python
def run():
    batch_id = str(uuid.uuid4())
    engine = get_engine()
    files = list_files_in_folder(FOLDER_ID)
    files = [f for f in files if f['name'].lower().endswith(SUPPORTED)]
    skip = get_loaded_files(engine)                 # files already loaded = SUCCESS in ingest_log
    files = [f for f in files if f['name'] not in skip]

    for f in files:
        load_one_file(engine, f, batch_id)          # parse → add metadata → load → write log
```

Every file writes **SUCCESS** or **FAILED** (with the error message) to `raw.ingest_log`.

</details>

### ⚠ 4️⃣ Multi-Version Sales Targets
**Challenge:** the target workbook gets a **new sheet every time the plan is revised** (**v1, v2…**).

**Action:** `load_sales_target.py` reads **every sheet**, keeps the **sheet name** for each row, **skips sheets already loaded**, and **NEVER overwrites** an older version.

---

## 🧹 Data Cleaning & Testing (Silver Layer)

### 1️⃣ Cleaning Rules
Applied to **all 10 staging models** (`stg_customers`, `stg_products`, `stg_employees`, `stg_distributor_orders`…):
- ✔️ **Cast** columns to their **correct data type**
- ✔️ **Trim** text and **remove** empty or `'nan'` values
- ✔️ **Deduplicate** by keeping the **latest row** per business key (`ROW_NUMBER() … ORDER BY ingested_at DESC`)

### 2️⃣ Data Quality Tests
Each model ends with a **test query** that returns **PASS / FAIL** for every rule. **Target: 0 failures.**

<details>
<summary><b>Click to expand — Tests for stg_sales_transactions</b></summary>

```sql
WITH tests AS (
    SELECT 'not_null: order_id' AS test, COUNT(*) AS failures
    FROM silver.stg_sales_transactions WHERE order_id IS NULL
    UNION ALL
    SELECT 'unique: (order_id, product_id)', COUNT(*)
    FROM (SELECT order_id, product_id FROM silver.stg_sales_transactions
          GROUP BY order_id, product_id HAVING COUNT(*) > 1) t
    UNION ALL
    SELECT 'net_amount = gross_amount - discount_amount', COUNT(*)
    FROM silver.stg_sales_transactions
    WHERE ABS(net_amount - (gross_amount - discount_amount)) > 1
)
SELECT test, failures,
       CASE WHEN failures = 0 THEN 'PASS' ELSE 'FAIL' END AS status
FROM tests;
```

</details>

### ⚡ 3️⃣ Target Versioning Logic
| Target month | v1 (Jan) | v2 (Jul) | Version in effect |
|---|---|---|---|
| **Jan – Jun** | ✓ | | **v1** |
| **Jul – Dec** | ✓ | ✓ | **v2** |

➡️ **Solution:** for each **rep × month**, the **highest version number** is the one in effect (**`is_latest = TRUE`**). **`valid_from` / `valid_to`** record when each version was in use. **A future v3 works without any code change.**

```sql
ROW_NUMBER() OVER (
    PARTITION BY employee_id, year, month
    ORDER BY version_number DESC, version_date DESC
) AS version_rank,                                   -- version_rank = 1  →  is_latest
LEAD(version_date) OVER (
    PARTITION BY employee_id, year, month
    ORDER BY version_number
) AS next_version_date                               -- next_version_date - 1  →  valid_to
```

✔️ **Tested:** each rep and month has **exactly 1 latest version**, Jan–Jun = **v1**, Jul–Dec = **v2**, and **no rows lost**.

---

## ⭐ Data Modeling (Gold Layer)

### 1️⃣ Data Model

![Data Model](images/data_model.png)

<details>
<summary><b>Click to expand — Tables</b></summary>

| Table | Type | History |
|---|---|---|
| **`dim_date`** | Dimension, with **fiscal year (Sep–Aug)** | Static |
| **`dim_employees`** | Dimension | **SCD Type 2** |
| **`dim_distributors`** | Dimension | **SCD Type 2** |
| **`dim_customers`** | Dimension | SCD Type 1 |
| **`dim_products`** | Dimension | SCD Type 1 |
| **`dim_promotions`** | Dimension: campaign, budget, discount, duration | — |
| **`bridge_promotion_products`** | Bridge: **1 product can be in many campaigns** | — |
| **`fact_sales`** | Fact: <!-- TODO: grain, e.g. 1 row per order line --> | — |
| **`fact_targets`** | Fact: **rep × month × version** | **Temporal** |
| **`fact_returns`** | Fact: returned goods | — |
| **`fact_distributor_orders`** | Fact: distributor orders, **delivered vs ordered**, delivery dates | — |
| **`mart_distributor_performance`** | Mart: orders, **fill rate**, **on-time rate** | — |
| **`mart_promotion_effectiveness`** | Mart: sales **before vs during** each campaign, **budget used** | — |

</details>

➡️ **Many-to-many solved with a bridge table:** one product can join **several promotions at once**, so `bridge_promotion_products` sits between `dim_products` and `dim_promotions`.

### 2️⃣ Fact Sales

<!-- TODO: add fact_sales description and SQL snippet -->

### ⚡ 3️⃣ SCD Type 2 — Reps Who Changed Region
**Problem:** `employee_master` has **only 1 row per rep** and **no history**, yet **5 reps moved region or team in July**.

➡️ **Solution:** rebuild the history **from the target versions** (the region in v1 vs v2). The old record is **closed** and a new one is **opened**. Each rep gets a **surrogate key** (`employee_sk`), and facts join **BY DATE**:

```sql
LEFT JOIN gold.dim_employees d
       ON d.employee_code = f.employee_id
      AND f.order_date BETWEEN d.effective_from AND d.effective_to
```

✔️ **Tested:** **1 current record per rep**, **no gaps or overlaps** between periods, and **every sale matches exactly 1 rep record**.

### 4️⃣ Temporal Query — "What was the target on that day?"
`fact_targets` can answer **as-of questions**. For example, the **August target** seen on **15 Jun** shows **v1**, and seen on **1 Aug** it shows **v2**:

```sql
SELECT plan_version, SUM(target_revenue)
FROM gold.fact_targets
WHERE year = 2024 AND month = 8
  AND valid_from <= DATE '2024-06-15'
  AND (valid_to IS NULL OR valid_to >= DATE '2024-06-15')
GROUP BY plan_version;
```

### 5️⃣ Fiscal Year
**Fiscal year = 1 Sep – 31 Aug.** September is **fiscal month 1** and August is **fiscal month 12**.
```sql
CASE WHEN m >= 9 THEN y ELSE y - 1 END   AS fiscal_year,
((m + 3) % 12) + 1                       AS fiscal_month
```

---

## 📊 Visualization & Analysis

### 1️⃣ Sales Performance Overview

<img width="1447" height="797" alt="image" src="https://github.com/user-attachments/assets/d6546ce3-7102-4b0a-a8ac-72950cadcec0" />

**KPIs:** **Net Revenue**, **Target** (plan version in effect), **Achievement %**, **Revenue MoM % (Dec vs Nov)**, **Forecast Achieve %**, **Returns**, **Active Customers**
- **Visuals:** Actual vs Target by month, **Actual vs Plan Version** (v1 / v2 by quarter), **Top 10 customers**, **Employee ranking**, **Product performance** (in vs outside promotion)
- **Filters:** Region, Team, Category, Sub Category, Employee, Plan Version

### 2️⃣ Distribution & Channel Performance

<img width="1448" height="799" alt="image" src="https://github.com/user-attachments/assets/eea12b06-a38b-4e53-8ad2-f685a3b3f683" />


- **KPIs:** **Total Orders**, **Order Value**, **Fill Rate (OTIF)**, **On-time Rate**, **Active Distributors**, **Inactive Distributors (no order in 30+ days)**, **Avg Lead Time**
- **Visuals:** Order value & orders trend, **Channel mix**, **Region × Tier**, **Distributor performance** (with **MoM %**), **Promotion before vs during**
- **Filters:** Month, Channel, Region, Tier

---

## 🔎 Insight & Recommendation

| # | 🔍 Insight | ➡️ Recommendation |
|---|---|---|
| 1 | **Achievement is only 49.5%**: targets were set at **about 2× actual sales** all year, yet a few reps **exceed 300%** (Ngô Minh An 339.9%, Phạm Thanh Bình 335.9%). | **Review how targets are set**: they look unrealistic. **Study the top reps** and share their approach. |
| 2 | **Fill rate (34.4%)** and **on-time rate (40.7%)** are **LOW**: about **2 in 3 orders** are late or short. | **Find the distributors and SKUs** behind late or short deliveries and fix stock or lead time first. |
| 3 | **Traditional Trade** makes up **42%** of order value, ahead of **E-commerce (31%)** and **Modern Trade (27%)**. | **Prioritize stock and delivery** for Traditional Trade distributors. |
| 4 | **Year-end peak:** revenue grew **+35.6%** in **Dec vs Nov**, and **January and December** are the strongest months. | **Plan inventory and staffing ahead** of the Dec–Jan peak. |
| 5 | **Store-opening promotions (CT_KHAI_TRUONG)** lift sales sharply, while some **seasonal campaigns** (CT_HE_2024_10, CT_XUAN_2024_06) sell **less during** than before. | **Keep store-opening campaigns**, and **review seasonal ones** with uplift % and ROI. |
