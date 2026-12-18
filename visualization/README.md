# Pharmacy Stock-outs & Expiry Wastage: Data Inspection & Cleaning Pipeline

**Author:** Gatluak Gatkuoth  
**Programme:** Data Science & Machine Learning Programme  
**Notebooks Covered:** `01_inspecting_data_and_understanding.ipynb` & `02_cleaning_data.ipynb`  
**Tools:** Python, pandas, Jupyter Notebook  

> **Synthetic Data Disclosure:** All datasets used in this project are synthetically generated with Python and AI assistance strictly for learning and portfolio purposes. They do not represent actual patient, hospital, or supplier records.

---

## 1. Overview

Before analyzing pharmacy stock-outs and expiry losses across a private hospital group in Kenya, raw operational records must be thoroughly audited and standardized. This documentation covers the first two stages of the data pipeline:

1. **Notebook 1 (`01_inspecting_data_and_understanding.ipynb`):** Read-only structural profiling, schema verification, and anomaly detection across all 8 relational CSV tables.
2. **Notebook 2 (`02_cleaning_data.ipynb`):** Systematic deduplication, mixed-date parsing, text standardization, relational imputation, anomaly flagging, and export of verified `*_clean.csv` files.

---

## 2. Dataset Inventory (8 Relational Tables)

| Raw Input File | Clean Output File | Role in Pipeline | Key Fields |
| :--- | :--- | :--- | :--- |
| `facilities.csv` | `facilities_clean.csv` | Master facility lookup | `facility_id`, `facility_name`, `facility_type`, `county`, `bed_capacity` |
| `products.csv` | `products_clean.csv` | Master drug catalog | `product_id`, `product_name`, `category`, `unit_cost_kes`, `unit_price_kes`, `shelf_life_months` |
| `suppliers.csv` | `suppliers_clean.csv` | Master distributor directory | `supplier_id`, `supplier_name`, `region`, `promised_lead_time_days` |
| `dispensing.csv` | `dispensing_clean.csv` | Patient dispensing transactions | `dispense_id`, `dispense_date`, `facility_id`, `product_id`, `quantity`, `unit_price_kes`, `total_amount_kes` |
| `purchase_orders.csv` | `purchase_orders_clean.csv` | Procurement & delivery records | `po_id`, `order_date`, `expected_delivery_date`, `delivery_date`, `supplier_id`, `product_id`, `quantity_ordered`, `quantity_received` |
| `stock_snapshots.csv` | `stock_snapshots_clean.csv` | Weekly inventory balances | `snapshot_id`, `snapshot_date`, `facility_id`, `product_id`, `stock_on_hand`, `nearest_expiry_date` |
| `write_offs.csv` | `write_offs_clean.csv` | Expired & damaged stock losses | `writeoff_id`, `writeoff_date`, `facility_id`, `product_id`, `quantity`, `unit_cost_kes`, `writeoff_value_kes`, `reason` |
| `unfulfilled_requests.csv` | `unfulfilled_requests_clean.csv` | Stock-out unmet demand logs | `request_id`, `request_date`, `facility_id`, `product_id`, `quantity_requested`, `quantity_unmet` |

---

## 3. Notebook 1: Data Inspection & Understanding (`01_inspecting_data_and_understanding.ipynb`)

Notebook 1 inspects all raw files without modifying them, establishing a baseline audit of data quality issues:

* **Table Dimensions & Schemas:** Checks row and column counts (`.shape`) and column data types (`.info()`).
* **Completeness & Uniqueness:** Counts missing values (`.isna().sum()`) and exact duplicate rows (`.duplicated().sum()`) across every table.
* **Categorical Consistency Audit:** Inspects `.unique()` values for `facility_name`, `patient_type`, `payment_type`, `supplier_id`, `category`, and write-off `reason` to spot inconsistent casing, abbreviations, and extra whitespace.
* **Numeric Range & Outlier Checks:** Uses `.describe()` and conditional filters to identify negative quantities (patient returns), `100x` quantity entry typos (`> 500`), zero unit prices, and negative `stock_on_hand` values.

---

## 4. Notebook 2: Data Cleaning & Preparation (`02_cleaning_data.ipynb`)

Notebook 2 resolves every anomaly uncovered in Notebook 1 on working copies and writes clean CSV outputs to disk:

### A. Master Tables (`facilities`, `suppliers`, `products`)
* Trims leading/trailing whitespace on names and fills missing supplier regions with `"Unknown"`.
* Standardizes product categories to Title Case (preserving `"IV"` formatting).
* Imputes missing `unit_price_kes` values in `products` using median selling prices from valid `dispensing` records and fills missing `shelf_life_months` with the median.

### B. Universal Date Standardization (`fix_dates()`)
* Parses mixed date formats (`YYYY-MM-DD`, `DD/MM/YYYY`, and `DD-Mon-YYYY`) across all transactional date columns without raising `ValueError`, converting every date into a uniform pandas `datetime64` column.

### C. Dispensing Cleaning (`dispensing_clean.csv`)
* Removes exact duplicate rows (`drop_duplicates()`).
* Maps authoritative `facility_name` values from `facilities` using `facility_id`.
* Recovers missing `product_id` values by normalizing product text strings and matching against `products`, then standardizes canonical `product_name` labels.
* Unifies `patient_type` variants (`op`, `out-patient` -> `Outpatient`; `ip`, `in-patient` -> `Inpatient`; `er`, `casualty` -> `Emergency`).
* Flags negative quantities in a new boolean column (`is_return`), converts quantities to positive values, corrects `100x` entry typos (`quantity >= 1000` divided by `100`), imputes missing/zero unit prices from `products`, recovers missing quantities, and recalculates `total_amount_kes`.

### D. Procurement, Stock, Write-offs & Unfulfilled Requests
* **Purchase Orders:** Strips/uppercases `supplier_id`, imputes missing suppliers and unit costs from `products`, and adds audit flags (`flag_invalid_delivery` where `delivery_date < order_date`, and `flag_over_receipt` where `quantity_received > quantity_ordered`).
* **Stock Snapshots:** Replaces negative `stock_on_hand` balances with `NaN` so corrupted stock counts do not distort inventory averages.
* **Write-offs:** Standardizes expiry reason variants (`expired`, `EXPIRED`, `Expiry` -> `Expired`), fills missing reasons with `"Unknown"`, recovers missing quantities, and recalculates `writeoff_value_kes`.
* **Unfulfilled Requests:** Deduplicates rows, standardizes `request_date`, and imputes missing `quantity_unmet` values using the median.

---

## 5. How to Run Notebooks 1 & 2

1. Place all 8 raw CSV files in your working directory alongside the notebooks.
2. Run **`01_inspecting_data_and_understanding.ipynb`** from top to bottom to review the raw data audit metrics.
3. Run **`02_cleaning_data.ipynb`** from top to bottom to execute all cleaning steps, verify zero unparsed dates, and export the 8 `*_clean.csv` files ready for downstream analysis.

---
*This is for informational purposes only. For medical advice or diagnosis, consult a professional. AI responses may include mistakes.*
