# Retail Sales Medallion ETL Pipeline

An end-to-end Data Engineering pipeline built on **Databricks** (PySpark, Spark SQL, Delta Lake) following the **Medallion Architecture (Bronze → Silver → Gold)** and managed via **Git / GitHub** version control.

---

## Architecture Overview
Raw CSV (/databricks-datasets/online_retail)
│
▼
[01_bronze_ingest.ipynb] ──► bronze_retail_sales (Delta Table)
│
▼
[02_silver_clean.ipynb]  ──► silver_retail_sales (Delta Table)
│
▼
[03_gold_aggregate.ipynb] ──► gold_country_revenue (Delta Table)


---

## Pipeline Layers

| Layer | Notebook | Target Delta Table | Key Logic & Transformations |
| :--- | :--- | :--- | :--- |
| **Bronze** | `01_bronze_ingest.ipynb` | `bronze_retail_sales` | Ingests raw online retail CSV data with schema inference and persists as a managed Delta table. |
| **Silver** | `02_silver_clean.ipynb` | `silver_retail_sales` | Filters out null `CustomerID` records and cancelled/negative orders (`Quantity <= 0`); derives `TotalAmount = round(Quantity * UnitPrice, 2)`. |
| **Gold** | `03_gold_aggregate.ipynb` | `gold_country_revenue` | Aggregates total distinct orders (`InvoiceNo`) and total revenue grouped by `Country`, ranked descending. |

---

## Tech Stack
* **Platform:** Databricks Free Edition (Serverless Compute, Unity Catalog)
* **Languages:** PySpark, Spark SQL
* **Storage:** Delta Lake (Managed Tables)
* **Version Control:** GitHub + Databricks Git Folders (Feature Branching & Pull Requests)

---

## How to Run
1. Clone this repository into **Databricks Workspace** using **Create > Git folder**.
2. Attach notebooks to **Serverless** compute and execute sequentially:
   1. `01_bronze_ingest`
   2. `02_silver_clean`
   3. `03_gold_aggregate`
3. Query the final KPI table in SQL or Unity Catalog:
   ```sql
   SELECT * FROM gold_country_revenue LIMIT 10;

---

### Step 3: Push, Merge, and Sync Back to `main`

1. **Commit & Push from Databricks:** Click the **`feature/update-readme`** branch pill, verify `README.md` shows under **Changes**, enter commit message `Document Medallion architecture and pipeline tables in README`, and click **Commit & Push**.
2. **Merge PR on GitHub:** Open your `retail-etl-pipeline` repository on GitHub, click **Compare & pull request** → **Create pull request** → **Merge pull request** → **Confirm merge**.
3. **Sync `main` in Databricks:** Switch your Databricks branch dropdown back to **`main`** and click **Pull**.

Once merged, your GitHub repository front page will display the formatted architecture diagram and pipeline table automatically. Would you like to automate these three notebooks into a sequential **Databricks Job** pointing to your `main` branch next?