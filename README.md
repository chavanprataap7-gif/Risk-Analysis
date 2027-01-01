# Loan Default Analysis

Exploratory analysis of 12-month loan default rates across 135,000 loans with application dates from 1 January 2022 to 31 December 2024.

## Files

| File | Description |
|---|---|
| `Loan_Analysis.ipynb` | Data load, checks, feature engineering, KPIs and dashboard |
| `origination_data-2.csv` | One row per loan at origination (135,000 rows, 19 columns) |

## How to run

Requires Python 3 with Jupyter, or Google Colab.

```bash
pip install numpy pandas matplotlib seaborn jupyter
jupyter notebook Loan_Analysis.ipynb
```

The notebook was written for Colab and reads `/content/origination_data-2.csv`. In Colab, upload the CSV to `/content/`. To run locally, keep the CSV next to the notebook and change the load line to:

```python
df = pd.read_csv("origination_data-2.csv")
```

Running the dashboard cell saves `dashboard.png`.

## Data dictionary

Descriptions are based on column names and values; confirm them with the data owner.

| Column | Description |
|---|---|
| `customer_id` | Unique customer ID |
| `application_date` | Loan application date |
| `age` | Applicant age (20 to 64) |
| `gender` | Male or Female |
| `employment_status` | Employed, Self-Employed or Unemployed |
| `annual_income`, `monthly_income` | Applicant income |
| `loan_amount` | Loan amount |
| `interest_rate` | Interest rate (%) |
| `loan_term` | Term in months (36, 48, 60, 72, 84) |
| `emi` | Monthly instalment |
| `dti` | Debt-to-income ratio, as a fraction |
| `credit_score_origination` | Credit score at origination |
| `revolving_utilization_origination` | Revolving credit utilisation, as a fraction |
| `credit_inquiries_12m` | Credit inquiries in 12 months |
| `deterioration_pattern` | stable, gradual_decline, sudden_shock or credit_seeking |
| `default_12m` | 1 if the loan defaulted within 12 months, otherwise 0 |
| `vintage_year`, `vintage_month` | Origination cohort |

The CSV has no missing values, duplicate rows or duplicate customer IDs.

## Derived features

| Feature | Definition |
|---|---|
| `Credit_Band` | Up to 579, 580-669, 670-739, 740-799, 800 and above |
| `DTI_Band` | Up to 20%, over 20 to 30%, over 30 to 40%, over 40 to 50%, over 50% |
| `Age Group` | Up to 25, 26-35, 36-45, 46-55, over 55 |
| `Big_Loan` | "Yes" if `loan_amount` is above 50,000 |

## Key results

- **Overall:** 10,369 defaults, a 7.68% default rate. Average credit score is 690.
- **Credit score:** the lowest band defaults at 14.59% (1,858 loans). The other bands range from 6.77% to 7.74%.
- **DTI:** above 50% the default rate is 15.16% (5,186 loans). The other bands range from 7.17% to 7.53%.
- **Deterioration pattern:** gradual_decline (11.70%) and sudden_shock (11.68%) are higher than stable (6.51%) and credit_seeking (6.09%).
- **Year:** 7.59% (2022), 7.88% (2023), 7.57% (2024).
- **Term and employment status:** differences are under 0.4 percentage points.

These are single-variable comparisons. They do not control for other factors or show cause.

## Caveats

- About 84% of loans are exactly 50,000, which is also the minimum. Check whether amounts were floored or defaulted before relying on `loan_amount` or `Big_Loan`.
- `deterioration_pattern` may describe behaviour after origination. Confirm this before using it as a predictor, to avoid target leakage.
- Some notebook labels are wrong: "Excellent 880+" should be "Excellent 800+", and the age labels "<25%" and "55%+" should not contain "%".
