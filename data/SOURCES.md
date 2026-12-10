# Data sources

All inputs are public, aggregate statistics. No individual-level, patient, or
confidential organizational data is used.

## ocr_breach_categories.csv

Breach-cause category shares for large (500+ individual) U.S. healthcare data
breaches, as published on the HHS Office for Civil Rights (OCR) public breach
portal and summarized in public reporting for calendar year 2024.

- Hacking / IT incidents accounted for roughly 81% of large breaches in 2024,
  up from about 4% in 2010; the count of reported PHI breaches rose from 216
  (2010) to 566 (2024).
- Remaining categories (unauthorized access/disclosure, theft, improper
  disposal, loss) make up the balance.

Shares are rounded and used only to weight a category-to-axis mapping; they are
not re-published as individual records. Figures are drawn from the OCR breach
portal and public analyses of it (HHS OCR; peer-reviewed and trade analyses of
the portal). Confirm exact values against the OCR portal at submission time.

## Simulation parameters (notebook 01)

Capability is scored on a 1-5 maturity scale, consistent with established
maturity-model practice. The cohort mean (~2.4/5.0) is anchored to a reported
industry AI-governance maturity benchmark average; dispersion spans the scale.
These are population parameters for a synthetic cohort, not empirical records.
