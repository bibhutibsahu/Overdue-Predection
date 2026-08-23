# B2B BFSI Overdue Early-Warning Prediction — Production-Grade Pipeline

Predicts, at **FORACID** (facility account) × month grain, whether a B2B
credit facility will cross into **SMA-1 (>30 Days Past Due)** *next*
month — an early-warning classification problem, mirroring the Reserve
Bank of India's Special Mention Account (SMA) framework used by Indian
banks.

## What's in this folder

| File | Purpose |
|---|---|
| `Overdue_Prediction_Production.ipynb` | The pipeline, already executed — open it to see all outputs/plots. |
| `pipeline.py` | Same pipeline as a flat `# %%`-cell script (opens directly in VS Code's Jupyter-cell mode). Source of truth; the notebook is generated from it. |
| `data/BFSI_Overdue_Prediction_Dataset.xlsx` | Synthetic dataset, 5 sheets + README sheet — see below. |
| `generate_clean_data.py` / `messify_data.py` / `build_workbook.py` | The three scripts used to generate the dataset, in order, if you want to regenerate or modify it. |
| `outputs/overdue_risk_scoresheet.csv` | Every currently-active facility scored for next-month risk (the deployment-style deliverable). |
| `outputs/model_comparison.csv` | Precision/recall/F1/ROC-AUC/PR-AUC for all 3 models. |
| `outputs/capacity_threshold_analysis.csv` | Precision/recall at several collections-capacity thresholds (5%/10%/15%/20%/30%). |

## Dataset schema (FORACID grain)

| Sheet | Grain | Key columns |
|---|---|---|
| `Customer_Master` | 1 row per company | industry, segment, external_credit_rating, annual_turnover_cr |
| `Facility_Master` | 1 row per **FORACID** | facility_type, sanctioned_limit, tenure, collateral |
| `Repayment_Schedule` | 1 row per installment | due_date/amount, paid_date/amount, dpd |
| `Utilization_Data` | 1 row per FORACID per month | limit_utilized_pct, avg_monthly_balance, cheque_bounce_count |
| `Bureau_Data` | 1 row per company | bureau_score, external_overdue_accounts_count |

The dataset is deliberately messy — mixed ID casing, 5 different date
formats mixed within the same column, duplicate rows, orphan records, a
`-9999` DPD placeholder, and a couple of negative/outlier values — see
the `README` sheet inside the workbook for the full list.

## A real bug worth knowing about before you touch this data yourself

While building this, `pd.to_datetime(col, dayfirst=True, errors="coerce")`
on these mixed-format date columns **silently returned NaT for the
majority of rows** — pandas infers a single format from the first few
values and fails everything that doesn't match it, with no warning in
some cases. Adding `format="mixed"` fixes that, but introduces a second,
subtler bug: `dayfirst=True` + `format="mixed"` was verified to
**incorrectly swap month and day even on unambiguous ISO strings**
(`"2024-07-01"` parsed as 7-Jan instead of 1-Jul). The pipeline's
`parse_mixed_dates()` helper (Section 2 of the notebook) works around
both issues. If you write your own date-cleaning code elsewhere, this is
worth testing for directly rather than assuming `dayfirst=True` alone is
safe.

## Pipeline structure

1. Load & validate the 5 sheets
2. Clean each table (ID standardization, dedup, orphan removal, the
   `-9999` DPD fix, robust mixed-date parsing)
3. Build the facility × month panel (no synthetic zero-fill grid needed
   here — unlike the revenue-forecasting project, a facility simply has
   no row for months outside its active window)
4. Define the early-warning **TARGET**: next month's overdue state,
   shifted within each facility
5. EDA (class balance, DPD/utilization vs. outcome, correlation matrix)
6. Leakage-safe feature engineering (lag/rolling DPD, utilization,
   bounce counts — everything `.shift(1)`'d before any window)
7. Time-based train/test split
8. Three models: Logistic Regression (credit-risk industry standard),
   Decision Tree, Random Forest — all `class_weight="balanced"`
9. Evaluation: precision/recall/F1/ROC-AUC/PR-AUC + a capacity-based
   threshold analysis ("top 15% riskiest facilities" style, not just the
   arbitrary 0.5 default)
10. Score the live (current) set and export a risk scoresheet

## Run it locally

```bash
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl
jupyter notebook Overdue_Prediction_Production.ipynb
```

Or run the flat script directly:

```bash
python pipeline.py
```

## Headline results (from the last executed run)

| Model | Recall | Precision | F1 | ROC-AUC | PR-AUC |
|---|---|---|---|---|---|
| Logistic Regression | 0.873 | 0.480 | 0.619 | 0.911 | 0.642 |
| Decision Tree | 0.873 | 0.432 | 0.578 | 0.870 | 0.600 |
| **Random Forest** | 0.855 | 0.644 | **0.734** | **0.927** | **0.698** |

Random Forest is the deployed model (highest PR-AUC, the most
appropriate ranking metric given ~12.5% positive-class imbalance).

**127 currently-active facilities** were scored in the live risk
scoresheet — see `outputs/overdue_risk_scoresheet.csv` for the ranked
list with risk buckets (Low/Medium/High/Critical).
