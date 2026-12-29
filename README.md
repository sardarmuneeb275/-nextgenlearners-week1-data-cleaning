# Week 1 — Cleaning & Exploring the Applicant Dataset

**Intern:** Muhammad Muneeb ul Hassan

## Files
- `Week1_Data_Cleaning_Muneeb.ipynb` — fully documented notebook (markdown explanations for every cleaning decision)
- `applicants.csv` — raw, messy applicant dataset (83 rows, 7 columns)
- `applicants_cleaned.csv` — final cleaned dataset (71 rows, 7 columns)

## What was done
- Explored the data first (shape, types, missing values, duplicates)
- Handled missing values column by column with justification
- Removed 3 exact duplicates and 2 near-duplicates (matched by Email)
- Standardized text fields; Domain Applied mapped to exactly 5 clean categories
- Converted Application Date to datetime and cleaned phone number formatting
- Verified: no missing values, no duplicates, consistent formatting

## How to run
Open the notebook in Google Colab or Jupyter, keep `applicants.csv` in the same folder, and Run All.
