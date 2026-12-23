# 📊 Mutual Fund Flow Intelligence | AMFI Data Analytics

### Analysing India's Mutual Fund Industry | April 2024 – November 2026

[![Open In Collab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/manyavig09-byte/amfi-mutual-fund-flow-intelligence/blob/main/MF_Flow_AMFI_Capstone_Lifecycle.ipynb)

A Python-based financial analytics project that analyses India's mutual fund industry using monthly reports published by the Association of Mutual Funds in India (AMFI). The project examines investor inflows, redemptions, net fund flows and Assets Under Management (AUM) to understand the key drivers of mutual fund industry growth.

---

## 🎯 1. Project Objectives

The primary objective is to understand how investor capital movements and broader market-related changes influence the growth of India's mutual fund industry.

Key objectives:

- Analyse monthly mutual fund inflows, redemptions and net flows.
- Track AUM growth across different mutual fund categories.
- Identify leading and underperforming asset categories based on cumulative net flows.
- Standardise inconsistent mutual fund category names across reporting periods.
- Reconcile calculated financial figures against AMFI's officially reported industry totals.
- Separate investor-driven capital movements from other changes in AUM.
- Develop data-driven insights through financial analysis and visualisation.

---

## 📁 2. Data Used

**Primary Data Source:** Association of Mutual Funds in India (AMFI)

| Parameter | Details |
|---|---|
| Reporting Period | April 2024 – November 2026 |
| Data Frequency | Monthly |
| Data Coverage | 32 monthly reports |
| Scope | Open-ended mutual fund schemes |
| Currency | Indian Rupees (₹ crore) |
| File Format | Excel reports |

### Key Variables

| Variable | Description |
|---|---|
| Month | Monthly reporting period |
| Group | Broad mutual fund classification |
| Category | Individual mutual fund category |
| Inflow | Total investments received |
| Redemption | Total investor withdrawals |
| Net Flow | Inflow minus redemption |
| AUM | Assets Under Management |

### Mutual Fund Categories Analysed

- Equity
- Debt
- Hybrid
- Solution-oriented
- Life Cycle
- Index, ETF and Fund of Funds

---

## ⚙️ 3. Methodology

The project follows a structured financial data analytics workflow.

### Step 1: Data Collection

- Collected 32 monthly AMFI reports.
- Loaded Excel reports using Pandas.
- Extracted relevant open-ended scheme categories and financial figures.

### Step 2: Data Cleaning and Standardisation

- Standardised inconsistent mutual fund category names.
- Grouped duplicate categories caused by reporting-name changes.
- Converted financial variables into appropriate numerical formats.
- Created monthly date and financial-year columns.
- Preserved original extracted data separately from cleaned data.

### Step 3: Data Quality Assessment

- Checked missing values and duplicate records.
- Verified the relationship:

  **Net Flow = Inflow − Redemption**

- Reconciled calculated monthly totals against AMFI's officially published totals.
- Addressed an extraction exception involving the Credit Risk Fund entry in August 2025.

### Step 4: Exploratory Data Analysis (EDA)

Analysed:

- Cumulative inflows and redemptions.
- Net flows across mutual fund groups.
- Category-wise fund flow performance.
- Monthly AUM movements.
- Financial-year comparisons.
- Distribution and variability of fund flows.

### Step 5: AUM Bridge Analysis

One of the key components of this project is the AUM bridge.

The analysis separates the change in AUM into two components:

**AUM Change = Net Investor Flows + Other Changes**

Where:

- Net Investor Flows = Inflows − Redemptions.
- Other Changes = AUM Change − Net Investor Flows.

Other changes may include market movements, valuation changes, scheme reclassifications and other adjustments.

This helps distinguish actual investor capital movements from changes in the reported value of mutual fund assets.

### Step 6: Data Visualisation

Created visualisations using Matplotlib and Seaborn to communicate financial trends and patterns.

---

## 📈 4. Key Findings & Business Insights

The analysis focuses on identifying the following financial patterns:

1. **Industry Growth:** Examines the overall growth in mutual fund AUM throughout the reporting period.

2. **Investor Behaviour:** Evaluates monthly inflows, redemptions and net investment movements.

3. **Category Performance:** Identifies mutual fund categories attracting the highest and lowest cumulative net flows.

4. **Asset Allocation Trends:** Examines how the distribution of AUM changes across different mutual fund groups.

5. **AUM Growth Drivers:** Quantifies the contribution of net investor flows to overall AUM growth while isolating other changes.

6. **Financial-Year Comparison:** Evaluates category-wise net flows across financial years.

> Note: Specific numerical findings should be inserted from the executed notebook outputs rather than estimated.

---

## 📊 5. Dashboard & Visualisations

The project includes a consolidated financial dashboard presenting four important dimensions of the mutual fund industry.

### Mutual Fund Industry Dashboard

![Mutual Fund Financial Dashboard](finance_dashboard.png)

![Mutual Fund Financial Dashboard](portfolio_dashboard_seaborn.png)
### Dashboard Components

| Visualisation | Purpose |
|---|---|
| AUM Trend | Tracks monthly industry AUM growth |
| Net Flow by Group | Compares investor flows across asset groups |
| Top 5 Categories | Identifies leading categories by cumulative net flows |
| Latest AUM Share | Shows the distribution of AUM across asset groups |

### Additional Analysis

The notebook also includes:

- Monthly net flow trend analysis.
- Top 10 and bottom 5 category comparisons.
- Inflow vs Redemption analysis.
- AUM vs Net Flow scatter plots.
- Financial-year performance comparisons.
- AUM composition analysis.
- Correlation heatmap.
- Distribution and outlier analysis.

---

## 🛠️ 6. Tools & Technologies

| Tool | Application |
|---|---|
| Python | Core programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical calculations |
| Matplotlib | Financial data visualisation |
| Seaborn | Statistical visualisation |
| Google Colab | Cloud-based notebook environment |
| GitHub | Project documentation and version control |
| Excel | Original AMFI reporting data |

---

## ⚠️ 7. Project Limitations

- The analysis is restricted to open-ended mutual fund schemes covered in the collected AMFI reports.
- FY2027 contains only eight months of data (April–November 2026), making it an incomplete financial year.
- Category-name standardisation may involve grouping schemes with slightly different reporting labels.
- The AUM bridge does not independently isolate pure market returns. Other changes also include reclassifications and additional adjustments.
- Correlation between financial variables does not establish causation.
- The analysis is based on historical industry-level data and does not predict future mutual fund performance.
- The findings should not be interpreted as individual investment recommendations.

---

## 🚀 8. Future Scope

Potential improvements to the project include:

- Developing an interactive Power BI dashboard.
- Adding scheme-level performance comparisons.
- Analysing rolling monthly and quarterly fund flows.
- Incorporating benchmark and market-return data.
- Developing predictive models for fund flow trends.
- Comparing direct and regular plan investment patterns, where suitable data is available.

---

## 📂 9. Project Structure

```text
mutual-fund-flow-intelligence/
│
├── data/
│   ├── 2024/
│   ├── 2025/
│   └── 2026/
│
├── notebooks/
│   └── MF_Flow_AMFI_Capstone_Lifecycle.ipynb
│
├── outputs/
│   ├── amfi_original_extract.csv
│   ├── amfi_reviewed.csv
│   ├── amfi_clean.csv
│   └── finance_dashboard.png
│
└── README.md
