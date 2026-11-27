# 📱 Smartphone Usage & Addiction Analysis

> **Data Analytics project** exploring smartphone usage patterns, screen time, digital habits, stress, sleep, and addiction indicators through Python, SQL, Excel, and Power BI.

---

## 📌 Project Overview

This project analyzes smartphone-use behavior using a dataset of **1,000 records**. It combines exploratory data analysis (EDA), visual storytelling, SQL querying, spreadsheet analysis, and a Power BI report to explore usage patterns and possible relationships between smartphone habits and user well-being.

The analysis focuses on daily screen time, social media and gaming usage, stress, sleep, age groups, addiction levels, and academic/work impact.

## 🎯 Objectives

- Understand the distribution of daily smartphone screen time.
- Explore how screen time varies across addiction categories.
- Compare stress groups and their social media usage.
- Examine screen time in relation to sleep.
- Explore age-group differences in gaming time.
- Analyze numeric variables and correlation patterns.
- Practice SQL joins, aggregation, filtering, ranking, conditional grouping, and data synchronization (`MERGE`).

## 🧰 Tools & Technologies

| Tool | Purpose |
|---|---|
| **Python** | Data preparation, exploratory analysis, statistical summaries |
| **Pandas & NumPy** | Data cleaning and numerical analysis |
| **Matplotlib & Seaborn** | Data visualization |
| **Jupyter Notebook** | Interactive analysis and documentation |
| **SQL (Oracle-style syntax)** | Queries, aggregations, joins, ranking, `CASE`, CTE, `MERGE` |
| **Excel** | Spreadsheet-based analysis |
| **Power BI** | Interactive reporting/dashboard |

## 📂 Project Files

| File | Description |
|---|---|
| `smartphone_project_final.ipynb` | Python analysis notebook with 10 analysis sections and visualizations |
| `SQL-project.sql` | SQL schema definitions and 16 practice/analysis tasks |
| `Smartphone_Usage_And_Addiction_Analysis_1000_Rows.xlsx` | Main analysis dataset |
| `Excel project.xlsx` | Excel workbook used in the project |
| `Project.pbix` | Power BI report |

## 🧹 Data Preparation

The notebook loads the `TB_Smartphone_Usage` worksheet from the dataset workbook and reviews the data using:

- `df.info()` — data types and structure
- `df.describe()` — descriptive statistics
- `df.isnull().sum()` — missing-value check

Missing values in `addiction_level` are filled with the text label **`None`** for analysis and plotting.

## 📊 Analysis & Visualizations

The notebook contains the following analysis sections:

1. **Daily screen-time distribution** — histogram with mean and median markers.
2. **Addiction-level distribution** — category counts and percentages.
3. **Stress-level distribution** — proportions of Low, Medium, and High stress.
4. **Screen time by addiction level** — boxplot comparison.
5. **Screen time vs. sleep hours** — scatterplot, trend line, and correlation.
6. **Social media time by stress level** — boxplot and group statistics.
7. **Screen time, addiction, and academic/work impact** — grouped comparison.
8. **Correlation matrix** — Pearson correlation heatmap for numeric columns.
9. **Gaming hours by age group** — comparison across 18–24, 25–34, and 35+ groups.
10. **Analysis dashboard** — combined view of screen-time distribution, addiction categories, app opens, and numeric correlations.

## 🔎 Key Findings

The conclusions below are reported from the project notebook:

- Average daily screen time is approximately **7.45 hours**, with a median of about **7.38 hours**.
- Most users fall in the **5–10 hour/day** screen-time range.
- **Moderate** and **Severe** addiction categories together account for more than **65%** of users; the **None** category is **12.1%**.
- Stress categories are relatively evenly distributed: **High 35.7%**, **Medium 32.2%**, and **Low 32.1%**.
- Screen-time median rises from roughly **4.5 hours** in the None category to around **9 hours** in Moderate; Moderate and Severe distributions are broadly similar.
- The notebook reports no meaningful linear correlation between screen time and sleep hours.
- Social-media time is similar across stress groups, with group means/medians around **3.2–3.4 hours**.
- Weekend screen time and daily screen time have a strong positive correlation (**r ≈ 0.97**).
- Addiction indicator and screen-time measures show a positive association (reported **r ≈ 0.58**).
- Average gaming time is similar across age groups: **18–24 ≈ 2.08 hours**, **25–34 ≈ 1.98 hours**, and **35+ ≈ 1.99 hours**.

> These are descriptive findings from this dataset and do not establish causation or represent all smartphone users.

## 🗃️ SQL Coverage

The SQL script includes table creation for `TB_Customers` and `TB_Smartphone_Usage`, a foreign-key relationship, and examples covering:

- `GROUP BY`, `COUNT`, `AVG`, `MAX`, `ROUND`, `UPPER`
- `JOIN` operations
- Sorting and top-N queries (`ORDER BY`, `FETCH FIRST`)
- Conditional logic with `CASE`
- Counting conditional categories
- Duplicate-name detection
- Absolute differences between usage metrics
- Common Table Expressions (CTEs) and window functions (`DENSE_RANK`)
- `MERGE` for updating existing customer rows and inserting new ones

The script also includes a note explaining why one second-highest-screen-time query returns no rows for the current data: each user has only one usage record.

## ▶️ Getting Started

### Python notebook

1. Download or clone this repository.
2. Ensure Python 3 is installed.
3. Install the required packages:

   ```bash
   pip install pandas numpy matplotlib seaborn openpyxl jupyter
   ```

4. Open the notebook:

   ```bash
   jupyter notebook smartphone_project_final.ipynb
   ```

5. Place the Excel dataset file in the same directory as the notebook (or update the path in the notebook).

### SQL

Run `SQL-project.sql` in an Oracle-compatible SQL environment. The script uses Oracle-style syntax such as `VARCHAR2`, `FETCH FIRST`, and `MERGE`.

### Power BI

Open `Project.pbix` in Power BI Desktop. The report may require reconnecting or updating data-source paths depending on where the project files are stored.

## 📈 Potential Extensions

- Add statistical tests and confidence intervals.
- Create an interactive dashboard with filters for age, gender, stress, and addiction level.
- Investigate relationships using regression and stratified analysis.
- Improve data documentation with a data dictionary.
- Automate the analysis pipeline and export charts/reports.

## 👤 Author

**Nubar Mammadli**

---

*Made as a data analysis project for exploring smartphone usage behavior and practicing analytics workflows.*
