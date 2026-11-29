# Week 3 – Python & Data Wrangling

Welcome to **Week 3** of my data analytics portfolio (`rs-dot369/data-analytics-portfolio`). This week focuses on cleaning a messy fitness/workout dataset (`data.csv`), filtering rows, merging lookup data, writing reusable Python functions, creating derived columns, and building visualizations with **Matplotlib** and **Seaborn**.

---

## 📋 Overview & Tasks Completed

### 1. Data Inspection & Audit (`week3_data_wrangling.ipynb`)
* Loaded `data.csv` (32 initial rows across 5 columns: `Duration`, `Date`, `Pulse`, `Maxpulse`, `Calories`) and inspected `.info()`, `.describe(include="all")`, missing values, and duplicate rows.
* Identified real-world data issues: 1 exact duplicate row (`2020/12/12`), 1 missing `Date` entry, 2 missing `Calories` values, inconsistent date formatting (`'2020/12/01'` vs. `20201226`), and an extreme `Duration` entry (`450`).

### 2. Data Cleaning & Feature Engineering
* **Deduplication & Date Parsing:** Removed the duplicate record, stripped stray quotes, parsed mixed date formats with `pd.to_datetime(..., format="mixed", errors="coerce")`, and dropped the missing-date row (resulting in 30 clean rows).
* **Outlier & Missing Value Handling:** Corrected the anomalous `Duration` value (`450` $\rightarrow$ `45`) and imputed missing `Calories` values with the column median.
* **Derived Columns:** Created `Calories_Per_Min` (rounded to 2 decimal places) and a boolean `High_Pulse_Flag` (`Pulse >= 110`).

### 3. Filtering, Merging, Functions & Visualization
* **Filtering & Merging:** Filtered high-intensity/duration sessions and merged workout records with target calorie benchmarks by `Duration` using `pd.merge()`.
* **Functions & Data Structures:** Encapsulated summary metrics into reusable Python functions returning structured dictionaries.
* **Data Visualization:** Built a two-panel visualization with **Matplotlib** and **Seaborn** showing `Calories` vs. `Duration` (colored by `Pulse`) alongside the `Calories` distribution with a KDE curve.

---

## 🛠️ Tools & Technologies Used
* **Python:** `pandas`, `matplotlib`, `seaborn`, `io`
* **JupyterLab / Anaconda:** Interactive data cleaning, wrangling, and plotting
* **Git & GitHub:** Version control and portfolio documentation
