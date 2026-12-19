# Thalassemia Quality of Life (SF-36) – Excel Analysis & Dashboard

An interactive Excel report analysing the quality of life (QoL) of 356 patients with thalassemia, measured with the SF-36 questionnaire. The workbook contains an executive dashboard, a KPI and commentary summary, and the formula-driven tables behind every chart.

---

## 1. Project files

| File | Description |
|---|---|
| `Thalassemia_QOL.csv` | Original dataset (356 patients, 30 usable columns) |
| `Thalassemia_QOL_Dashboard.xlsx` | Final workbook (Dashboard, Summary, Analysis, Data) |
| `README.md` | This document |

## 2. Workbook structure

| Sheet | Purpose |
|---|---|
| **Dashboard** | 16 KPI cards, 6 charts and 4 dropdown filters (Gender, Area, Income, Transfusion). Everything updates when a filter changes. |
| **Summary** | Full-dataset KPIs, SF-36 domain statistics, segment comparison table, written commentary and a data-quality log. |
| **Analysis** | Formula tables that feed the dashboard charts, plus extra breakdowns (splenectomy, chelation compliance, education, family type, marital status). |
| **Data** | Cleaned source data with one calculated helper column (`Age_Group`). Filters are enabled. |

All numbers are live formulas (`COUNTIFS`, `AVERAGEIFS`, `CORREL`, `MEDIAN`, etc.), so the workbook recalculates if the data changes.

### How to use the dashboard
1. Open the **Dashboard** sheet.
2. Pick a value in any yellow cell (choose `All` for no filter).
3. KPI cards and charts update automatically. Check the `n=` shown in chart labels, because small groups are unreliable.

> Native Excel slicers and pivot charts were not used. The dropdown filters give the same interactivity and work in any Excel version. To add slicers, convert the Data sheet to a Table and use *Insert > Slicer*.

## 3. Dataset description

- **Rows:** 356 patients, aged 11–53 (mean ≈ 19.7, median 17).
- **Demographics:** gender, marital status, family type, education, occupation, area of residence, economic class.
- **Clinical:** diagnosis, transfusion status and frequency, splenectomy, comorbidities, iron-chelation compliance, medical expense.
- **SF-36 outcomes (0–100, higher is better):** eight domains (General Health, Physical Functioning, Role Physical, Bodily Pain, Vitality, Mental Health, Role Emotional, Social Functioning), a Physical Health Summary, a Mental Health Summary and a Total SF-36 score.
- **Derived status:** `Mental_Health_Status` is "Poor" when the Mental Health Summary is below 50.

## 4. Key findings

| Metric | Result |
|---|---|
| Average total SF-36 score | **61.2 / 100** |
| Physical vs mental summary | 64.5 vs 57.9 (mental lags by ≈ 6.6 points) |
| Patients with poor mental health | **31.2%** (111 of 356) |
| Lowest domains | Social Functioning (44.2), General Health (48.2), Role Physical (51.1) |
| Highest domains | Physical Functioning (72.5), Bodily Pain (71.5) |

**Patterns in the data**
- **Age:** QoL declines with age, from ≈ 63.5 (ages 11–14) to ≈ 56.5 (30 and over). The share with poor mental health rises from about 22% to about 43%.
- **Comorbidity:** patients with no comorbidity average 63.4, against 55.1 with Hepatitis B/C. Diabetes is lowest (41.7) but has only 6 patients.
- **Gender:** women score lower than men (59.9 vs 62.4). 38% of women are in the poor mental health group, against 25% of men.
- **Family and marital status:** joint-family patients (58.2) and married patients (57.1) score lower than nuclear-family (63.6) and single patients (62.0). Marital status is likely confounded with age.
- **Treatment:** transfusion-dependent patients score about 5 points lower than independent ones (60.8 vs 65.9, with only 33 independent patients). Splenectomised patients score about 3 points lower.
- **Spending and location:** medical expense has almost no link to QoL (correlation ≈ -0.07). Urban and rural scores are nearly identical (61.4 vs 61.0).

> These are associations in cross-sectional data and do not show cause and effect.

## 5. Data quality notes

| Issue | Detail |
|---|---|
| Missing values | 18 blank `Frequency_of_Blood_Transfusion` entries. 14 are transfusion-independent patients and 4 are transfusion-dependent patients with genuinely missing data. |
| Inconsistent transfusion data | 19 of the 33 transfusion-independent patients still have a transfusion frequency recorded. |
| Duplicate status columns | `Physical_Health_Status` is identical to `Mental_Health_Status` in all 356 rows. 20 patients are labelled "Good" physical health despite a Physical Summary below 50. Only the mental status is used. |
| Probable scoring error | One record has Total, Physical and Mental summaries equal to 0 despite non-zero domain scores. |
| Medical expense | Currency and period are undocumented. 9 values are below 5,000 and the maximum is 420,000. |
| Sparse categories | High income (3), Broken family (3), Hemoglobin H (3), Civil servant (1). Averages for these groups are unreliable. |
| Ambiguous variable | `Severity` (Yes/No) has no definition, so it is not used for conclusions. |
| Empty column | The CSV had an empty trailing column, which was removed. |
| Column name typo | `Previous_3Months_Transfution` is kept as in the source. |

No fully duplicated rows were found, and all SF-36 scores are within 0–100.

## 6. Limitations
- Cross-sectional design, so results are associations only.
- Small subgroups limit conclusions for rare diagnoses, comorbidities and income classes.
- The commentary text on the Summary sheet is written from the current data and will not update automatically if the data changes. The numbers will.
- No sample-size, sampling or ethics information is available in the file itself. Refer to the original source below.

## 7. Requirements
Microsoft Excel 2010 or later (or LibreOffice Calc). No macros or add-ins are needed.

---

## 8. Data source / reference

[Data Source](https://data.mendeley.com/datasets/7c2zd56mzd/2)


