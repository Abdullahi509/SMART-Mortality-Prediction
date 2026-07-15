# SMART Survey Mortality Prediction Pipeline

A professional, end-to-end data engineering and machine learning pipeline to process ENA for SMART survey files, aggregate population data, and predict household-level mortality.

---

## 1. Project Overview

The purpose of this project is to build a structured, reliable data pipeline that processes raw ENA (Emergency Nutrition Assessment) SMART survey `.as` files from Somalia. The pipeline extracts mortality records, aggregates person-level rosters to household-level summaries, computes person-time metrics, cleans district/date features, and trains machine learning models to predict household-level mortality risk.

---

## 2. System Architecture

```mermaid
flowchart TD
    A[Raw SMART .as Files] --> B[Survey Extraction & Deduplication]
    B --> C[Clean Mortality CSVs]
    C --> D[Household Aggregation]
    D --> E[Person-Time Calculation]
    E --> F[Dataset Cleaning & Merging]
    F --> G[Feature Engineering]
    G --> H[Machine Learning Models]
    H --> I[Model Evaluation]
    I --> J[Final Academic Report]
```

---

## 3. Dataset Summary

The dataset consists of anthropometric and mortality surveys conducted in Somalia across various administrative divisions and livelihood zones.

| Metric / Attribute | Value / Details |
| :--- | :--- |
| **Total Files** | 100 |
| **Duplicate Files** | 20 (exact copies skipped during content-hash deduplication) |
| **Unique Files** | 80 |
| **Individual Surveys** | 65 (Admin2: 53, LHZ: 12 — contains individual rosters for P1 to P20) |
| **Aggregate Surveys** | 14 (all Admin2 — standard household-level summary tables) |
| **Issue Surveys** | 1 (`dhuusamarreeb_idp` has header but no data records) |
| **Survey Years** | 2013 - 2023 |
| **File Format** | ASCII plain text with tab-delimited blocks |

---

## 4. Current Data Processing Challenges

| Problem / Challenge | Impact | Proposed Solution |
| :--- | :--- | :--- |
| **Aggregate Survey Header Bug** | In aggregate surveys, the first row of actual data is treated as the column header. This loses the first household record and results in column names being numeric values (e.g. `22`, `22`, `1`, `1`, `0`, `0`, `0`, `2`, `0`, `0`, `0`). | Intercept aggregate blocks and inject standardized column headers before writing to CSV. |
| **Dirty CSV Extraction** | Output CSVs contain non-mortality blocks (Anthro, Planning, Training), making it impossible to read directly via `pandas.read_csv()`. | Isolate the mortality blocks and export *only* the clean tabular rows to the CSV files. |
| **Varying Recall Periods** | The recall period is not constant (varies between 90, 93, 96, 98, 101, 102, 104, 109, and 125 days). Assuming a static 90-day period distorts person-time calculations. | Parse the recall period dynamically from the line 10 rows below `?Planning:` in each `.as` file. |
| **Hardcoded Paths** | Workspace directories were configured to local absolute paths, preventing run portability across systems. | ✅ **Fixed** — Paths now resolve dynamically relative to the script's root directory using `Path(__file__).parent`. |

---

## 5. Pipeline Components

### `organize_surveys.py`
*   **Purpose**: Runs the initial survey sorting. Reads raw `.as` files, removes duplicates, checks structure to classify them (individual, aggregate, or issue), and extracts the raw mortality table.
*   **Fixes**: Solves the aggregate survey header bug and ensures extracted CSVs contain only clean mortality tables.

### `process_households.py`
*   **Purpose**: Aggregates individual member rosters to household summaries (counting total members, births, deaths, joined, left, and under-5 metrics) and merges them with aggregate survey files (which are already at household level).
*   **Calculations**: Calculates person-time denominators for both overall households and under-5 age groups using the dynamic recall period.

### `clean_and_merge.py`
*   **Purpose**: Cleans district names, normalizes date values, and merges all 80 processed surveys into a single analysis-ready CSV dataset.

### `train_ml.py`
*   **Purpose**: Handles feature engineering and trains the classification models (Logistic Regression, Decision Tree, Random Forest, SVM, Naive Bayes, KNN, and XGBoost) to predict household-level mortality.

---

## 6. Machine Learning Approach

### Prediction Target
*   `death_occurred` (`1` if household deaths $> 0$ during the recall period, `0` otherwise).

### Model Features
*   **Demographics**: Household size, proportion of members under 5 years old.
*   **Migration Indicators**: Joined members (in-migration), left members (out-migration).
*   **Temporal/Spatial**: Location (District/Place), survey date, and season (month).

### Evaluation Metrics
*   Accuracy
*   Precision
*   Recall (critical for identifying high-mortality clusters)
*   F1-Score
*   AUC-ROC
*   Confusion Matrix

---

## 7. Development Roadmap

| Stage | Task | Status |
| :---: | :--- | :---: |
| **1** | Fix extraction pipeline & isolate mortality CSVs | **In Progress** |
| **2** | Implement household aggregation & person-time calculations | Pending |
| **3** | Clean place/date names & merge surveys | Pending |
| **4** | Build machine learning pipeline | Pending |
| **5** | Generate model evaluation metrics & plots | Pending |
| **6** | Write the academic report | Pending |

---

## 8. Repository Structure

```text
SMART-Mortality-Prediction/
│
├── README.md
├── docs/
│   └── implementation_plan.md
│
├── src/
│   ├── organize_surveys.py
│   ├── process_households.py
│   ├── clean_and_merge.py
│   └── train_ml.py
│
├── data/
│   ├── raw/
│   ├── intermediate/
│   └── final_mortality_analysis.csv
│
└── reports/
    ├── figures/
    └── Final_Project_Report.pdf
```

---

## 9. Validation Plan

*   **Extraction Verification**: Verify that the output CSV row counts match the source `.as` mortality rows exactly, and no rows are lost during the header fix.
*   **Data Integrity**: Ensure the merged dataset can be loaded cleanly using `pandas.read_csv()` without throwing parsing errors.
*   **Mathematical Accuracy**: Spot-check 3 individual and 3 aggregate surveys by manually calculating person-days and comparing them to the output of `process_households.py`.
