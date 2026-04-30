<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0EA5E9,50:38BDF8,100:7DD3FC&height=220&section=header&text=Snowflake+ETL+Pipeline&fontSize=52&fontColor=fff&animation=twinkling&fontAlignY=38&desc=Bronze+%E2%80%A2+Silver+%E2%80%A2+Gold+Medallion+Architecture+%E2%80%A2+Full+Data+Governance&descAlignY=62&descSize=18" />

<br/>

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1000&color=38BDF8&center=true&vCenter=true&width=750&lines=Bronze+%E2%86%92+Silver+%E2%86%92+Gold+Medallion+Architecture;Schema+Validation+%2B+Business+Rule+Enforcement;Email+%2B+Age+%2B+Revenue+%2B+Stock+Quality+Checks;Production-Ready+Data+Governance+on+Snowflake)](https://github.com/yashxsainix)

<br/>

[![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=for-the-badge&logo=snowflake&logoColor=white)](https://snowflake.com)
[![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)

<br/>

<img src="https://img.shields.io/badge/Architecture-Medallion-0EA5E9?style=flat-square&labelColor=0D1117" />
<img src="https://img.shields.io/badge/Layers-Bronze_%2F_Silver_%2F_Gold-38BDF8?style=flat-square&labelColor=0D1117" />
<img src="https://img.shields.io/badge/Validation-Business_Rules-7DD3FC?style=flat-square&labelColor=0D1117" />
<img src="https://img.shields.io/badge/Tables-Customers_%2F_Orders_%2F_Products-0EA5E9?style=flat-square&labelColor=0D1117" />

</div>

---

## 🏔️ The Medallion Architecture

The medallion pattern — Bronze, Silver, Gold — is how modern data lakehouses organize data governance. Each layer adds quality and structure until the Gold layer is ready for analysts and BI tools to use.

This project implements that architecture on Snowflake for a Pacific Retail dataset, with explicit business rule enforcement at each transformation stage.

---

## 🏗️ Pipeline Architecture

```mermaid
graph TD
    A["📥 Raw CSV Files\ncustomers.csv\norders.csv\nproducts.csv"] -->|COPY INTO| B

    subgraph BRONZE["🥉 Bronze Layer — Raw Ingest"]
        B["PACIFIC_RETAIL_DB.BRONZE\n• No transformations\n• Exact copy of source\n• Audit timestamp added"]
    end

    B -->|CREATE TABLE AS SELECT| C

    subgraph SILVER["🥈 Silver Layer — Validated & Typed"]
        C["PACIFIC_RETAIL_DB.SILVER"]
        C --> C1["CUSTOMER\n• Email validation\n• Age: 18–120 enforced\n• Gender standardized\n• Customer type: Regular/Premium/Unknown"]
        C --> C2["ORDERS\n• Non-null transaction_id\n• Positive total amounts only"]
        C --> C3["PRODUCTS\n• Price must be positive\n• Stock must be non-negative\n• Rating: 0–5 range"]
    end

    C1 & C2 & C3 -->|Aggregate + Join| D

    subgraph GOLD["🥇 Gold Layer — Analytics Ready"]
        D["PACIFIC_RETAIL_DB.GOLD\n• Joined across tables\n• Business metrics computed\n• BI-ready schema"]
    end

    style BRONZE fill:#92400E,color:#fff,stroke:#92400E
    style SILVER fill:#6B7280,color:#fff,stroke:#6B7280
    style GOLD fill:#D97706,color:#fff,stroke:#D97706
```

---

## 🔍 Business Rules Enforced in Silver Layer

### Customer Table
```sql
-- Email validation: default invalid to placeholder
CASE WHEN email IS NULL THEN 'invalid@example.com' ELSE email END AS validated_email,

-- Customer type standardization
CASE WHEN LOWER(customer_type) IN ('regular', 'premium')
     THEN INITCAP(customer_type)
     ELSE 'Unknown' END AS standardized_customer_type,

-- Age guard: business requires 18-120
CASE WHEN age BETWEEN 18 AND 120 THEN age ELSE NULL END AS validated_age,

-- Gender normalization
CASE WHEN LOWER(gender) IN ('male', 'm') THEN 'Male'
     WHEN LOWER(gender) IN ('female', 'f') THEN 'Female'
     ELSE 'Other' END AS standardized_gender
```

### Orders Table
```sql
-- Transaction integrity
WHERE transaction_id IS NOT NULL
AND total_amount > 0  -- Returns handled separately
```

### Products Table
```sql
-- Price sanity
CASE WHEN price > 0 THEN price ELSE 0 END AS validated_price,

-- Rating range
CASE WHEN rating BETWEEN 0 AND 5 THEN rating ELSE NULL END AS validated_rating
```

---

## 💡 Why Medallion Architecture Matters

| Layer | Purpose | Who Uses It |
|-------|---------|-------------|
| 🥉 Bronze | Immutable raw copy — never touched after load | Data engineering audits |
| 🥈 Silver | Validated, typed, business rules applied | Analysts doing detailed work |
| 🥇 Gold | Aggregated, joined, metric-ready | BI tools, dashboards, reports |

The separation means that when a business rule changes, you only update the Silver transformation — not the raw data or the downstream Gold tables that have already been validated. This is how production data platforms stay maintainable.

---

## 🚀 How to Run

```sql
-- 1. Create the database and schemas
CREATE DATABASE PACIFIC_RETAIL_DB;
CREATE SCHEMA PACIFIC_RETAIL_DB.BRONZE;
CREATE SCHEMA PACIFIC_RETAIL_DB.SILVER;
CREATE SCHEMA PACIFIC_RETAIL_DB.GOLD;

-- 2. Create staging tables and load CSVs
-- (See /sql/bronze_load.sql)

-- 3. Apply Silver transformations
-- (See /sql/silver_transform.sql)

-- 4. Build Gold analytics layer
-- (See /sql/gold_aggregate.sql)
```

---

## 👤 Author

**Yashpal Saini** · [LinkedIn](https://linkedin.com/in/yash-saini-analyst) · [Portfolio](https://yashxsainix.github.io)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0EA5E9,50:38BDF8,100:7DD3FC&height=100&section=footer" />
