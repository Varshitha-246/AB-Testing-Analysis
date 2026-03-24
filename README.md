# A/B Testing Analysis — Website Conversion Rate

> **Data Analyst Portfolio Project**  
> Analyzing whether a new website version (Group B) converts users at a significantly higher rate than the existing version (Group A), using real marketing campaign data.

---

## Project Overview

This end-to-end A/B testing project demonstrates the full statistical analysis workflow a data analyst would perform before recommending a product change. The analysis is grounded in a **real Control Campaign dataset** (August 2019) and uses proper statistical inference on a simulated user-level dataset derived from the real conversion rates.

| | |
|---|---|
| **Null Hypothesis H₀** | Conversion rate of B = Conversion rate of A |
| **Alternative Hypothesis H₁** | Conversion rate of B > Conversion rate of A |
| **Test** | Two-Proportion Z-Test (one-tailed) |
| **Significance Level α** | 0.05 |
| **Dataset** | 10,000 user records (5,000 per group) |

---

## Key Results

| Metric | Value |
|---|---|
| Group A Conversion Rate | ~9.76% (derived from real campaign data) |
| Group B Conversion Rate | ~12.58% (simulated +3 pp uplift) |
| Z-Statistic | 4.4762 |
| P-Value | 0.000004 |
| 95% CI (B − A) | [+1.59%, +4.05%] |
| Relative Uplift | +28.89% |
| Cohen's h | 0.090 (Small effect) |
| **Decision** | ✅ Reject H₀ — **Recommend full rollout of Group B** |

---

## Project Structure

```
ab-testing-analysis/
│
├── AB_Testing_Analysis.ipynb   # Main notebook (10 sections, fully annotated)
├── testing dataset.csv         # Real Control Campaign data (Aug 2019)
├── ab_test_dashboard.png       # 3-panel visualization dashboard
├── campaign_daily_trend.png    # Real campaign daily trend charts
├── requirements.txt            # Python dependencies
├── .gitignore                  # Standard Python/Jupyter ignores
└── README.md                   # This file
```

---

## Notebook Sections

| # | Section | Description |
|---|---|---|
| 1 | Import Libraries | pandas, numpy, matplotlib, seaborn, statsmodels, scipy |
| 2 | Load Real Dataset | Reads `testing dataset.csv`, inspects raw campaign data |
| 3 | Data Cleaning | Detects & removes 1 missing row, renames columns, type casting |
| 4 | Derive Conversion Rates | Extracts Group A rate from real data (Purchases ÷ Clicks) |
| 5 | Simulate User Dataset | 10,000-row user-level dataset using real-derived rates |
| 6 | Dataset Validation | Missing values, duplicate IDs, column integrity checks |
| 7 | EDA | Descriptive stats, per-group conversion summary table |
| 8 | Hypothesis Testing | One-tailed Two-Proportion Z-Test via `statsmodels` |
| 9 | Confidence Interval | 95% CI for conversion rate difference (B − A) |
| 10 | Effect Size & Uplift | Cohen's h + relative uplift percentage |
| 11 | Decision Function | `decision()` function with professional business recommendation |
| 12 | Visualizations | 5 charts: bar chart, count plot, CI forest plot, daily trends |

---

## Visualizations

### A/B Test Dashboard
![A/B Test Dashboard](ab_test_dashboard.png)

### Real Campaign Daily Trends
![Campaign Daily Trends](campaign_daily_trend.png)

---

## Setup & Run

### 1. Clone the repository
```bash
git clone https://github.com/<your-username>/ab-testing-analysis.git
cd ab-testing-analysis
```

### 2. Create a virtual environment (recommended)
```bash
python -m venv venv
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Launch the notebook
```bash
jupyter notebook AB_Testing_Analysis.ipynb
```

Run all cells top-to-bottom — the notebook is fully self-contained.

---

## Dataset Description

The provided `testing dataset.csv` contains **30 daily aggregate rows** for a single Control Campaign (August 2019), with the following columns:

| Column | Description |
|---|---|
| Campaign Name | Name of the campaign (Control Campaign) |
| Date | Date in DD.MM.YYYY format |
| Spend [USD] | Daily ad spend |
| # of Impressions | Total ad impressions |
| Reach | Unique users reached |
| # of Website Clicks | Clicks to the website |
| # of Searches | Site searches performed |
| # of View Content | Product page views |
| # of Add to Cart | Add-to-cart events |
| # of Purchase | Completed purchases |

**Note:** 1 row (Aug 5) had missing values and was dropped during cleaning.

---

## Why Simulate User-Level Data?

The campaign CSV contains only **29 valid aggregate rows** — statistically insufficient for a proportion test. Industry-standard A/B testing requires individual user records. The simulation:
- Uses the **real conversion rate** from the campaign (Purchases ÷ Clicks) as Group A's true rate
- Sets Group B at **+3 percentage points** above Group A (a realistic test uplift)
- Uses `numpy.random.default_rng(seed=42)` for full reproducibility

---

## Technologies Used

- **Python 3.11**
- **pandas** — Data manipulation
- **numpy** — Numerical computing & random simulation
- **matplotlib / seaborn** — Visualizations
- **statsmodels** — Two-proportion Z-test
- **scipy** — Normal distribution (confidence intervals)

---

## License

This project is open source under the [MIT License](LICENSE).

---

*Portfolio project — A/B Testing with real marketing data.*
