# Two-Axis Governance Maturity for Sensitive Healthcare Data

Reproducibility repository for the empirical analysis in:

> **A Two-Axis Governance Maturity Framework for Sensitive Healthcare Data: Decoupling Data Scope from Organizational Capability**
> Young Hwan Lee, Seongyul Kim, Heuiju Chun, Munil Yang (corresponding author).
> Submitted to *BMC Health Services Research*.

This repository contains the code, inputs, and generated outputs for the two
empirical components that accompany the framework: a Monte Carlo simulation of a
synthetic organization cohort, and a back-test against public healthcare
data-breach statistics. All data used here are public and aggregate; no
individual-level, patient, or confidential organizational data is used.

## Authors

- **Young Hwan Lee** — Research Professor, Institute of Convergence Science, Korea University, Seoul, Republic of Korea. ORCID: 0009-0005-9190-8878
- **Seongyul Kim** — Researcher, Institute of Convergence Science, Korea University, Seoul, Republic of Korea. ORCID: 0009-0002-9297-4912
- **Heuiju Chun** — Professor, Department of Statistics and Information Science, Dongduk Women's University, Seoul, Republic of Korea. ORCID: 0000-0001-7884-7875
- **Munil Yang** (corresponding author) — Research Professor, Institute for Industrial Policy Studies (IPS), Seoul, Republic of Korea. ORCID: 0009-0004-1493-6691

## Repository structure

```
.
├── data/                     # public, aggregate inputs
│   ├── ocr_breach_categories.csv   # OCR 2024 breach-category shares, mapped to control axes
│   └── SOURCES.md                  # provenance of all inputs
├── notebooks/
│   ├── 01_monte_carlo_simulation.ipynb   # synthetic cohort simulation (component A)
│   ├── 02_breach_backtesting.ipynb       # public breach back-test (component B)
│   ├── 03_sensitivity_analysis.ipynb     # robustness to correlation and cutoff
│   ├── 04_predictive_validity.ipynb      # does the two-axis rule decide better?
│   └── 05_contrastive_breach_models.ipynb # weakest-link vs mean-based, with CIs
└── results/
    ├── figures/              # generated figures (600 dpi PNG + PDF)
    └── tables/               # generated tables (CSV)
```

## What the analysis shows

**Component A — Monte Carlo simulation (`01_monte_carlo_simulation.ipynb`).**
A synthetic cohort of organizations is drawn from literature-anchored
distributions: capability is scored 1–5 on each of the six control axes (cohort
mean anchored to a reported industry AI-governance benchmark of about 2.4/5.0),
and a data-scope stage is assigned independently of capability. The stage-gate
logic is then applied to the whole cohort. The simulation reports:

- the association between scope and capability (near zero, confirming the two
  axes are not redundant);
- gate pass rates by scope stage;
- the share of organizations a single-scale (average) rule would clear but the
  two-axis gate blocks, i.e. the discriminating power of separating the axes;
- the bottleneck axes that most often block each scope expansion.

**Component B — Breach back-test (`02_breach_backtesting.ipynb`).**
Public category statistics for large (500+ individual) U.S. healthcare data
breaches from the HHS Office for Civil Rights (OCR) breach portal (2024) are
mapped to the control axis each failure implicates, then checked against the
stage-gate mandatory sets. This tests whether the axes track where governance
actually fails and whether the gates require the controls whose absence real
breaches reveal.

**Robustness (`03_sensitivity_analysis.ipynb`).**
Tests whether the discriminating-power result depends on two parameter choices:
the scope–capability correlation imposed at cohort generation (swept over 0.0,
0.2, 0.4) and the single-scale comparison cutoff (swept by ±0.5 levels). The
masking effect persists across both, so the result is not an artifact of a
single parameter setting.

**Predictive validity (`04_predictive_validity.ipynb`).**
Tests whether the two-axis gate makes a *better* scope-expansion decision, not
just a different one. A synthetic binary breach outcome is attached to the
cohort using a weakest-link hazard model (breach driven by the weakest
breach-relevant axis), with axis weights anchored to the OCR 2024 distribution.
The model's structure and slope are fixed a priori; only the intercept is
calibrated to a realistic overall breach rate (~15%). The notebook compares a
single-scale admission rule against the two-axis gate on ROC/AUC and on the
breach rate among admitted organizations, and the finding is checked across
breach-rate targets from 10% to 25%. The breach outcome is synthetic; this is a
conditional result under a stated model, not a prospective validation.

**Contrastive breach models (`05_contrastive_breach_models.ipynb`).**
Checks whether the predictive-validity advantage depends on the weakest-link
assumption by re-running the comparison under a contrasting mean-based breach
model, reporting the relative risk reduction of the two-axis gate under each
with 95% bootstrap confidence intervals. The advantage is largest under the
weakest-link model and smaller, but still present, under the mean-based model.

## Reproducing the results

Requirements: Python 3.10+, with `numpy`, `pandas`, `scipy`, `scikit-learn`,
`matplotlib`, `seaborn`, and `jupyter`.

```bash
pip install numpy pandas scipy scikit-learn matplotlib seaborn jupyter
```

Run both notebooks from the `notebooks/` directory:

```bash
cd notebooks
jupyter nbconvert --to notebook --execute --inplace 01_monte_carlo_simulation.ipynb
jupyter nbconvert --to notebook --execute --inplace 02_breach_backtesting.ipynb
jupyter nbconvert --to notebook --execute --inplace 03_sensitivity_analysis.ipynb
jupyter nbconvert --to notebook --execute --inplace 04_predictive_validity.ipynb
jupyter nbconvert --to notebook --execute --inplace 05_contrastive_breach_models.ipynb
```

Outputs are written to `results/figures/` (600 dpi PNG and PDF) and
`results/tables/` (CSV). The simulation uses a fixed random seed (`20261210`),
so results are deterministic across runs.

## Notes on data and reproducibility

- Each notebook has a single code cell with English comments, and begins with a
  header comment naming the notebook.
- All parameters are declared in-notebook with their rationale; see
  `data/SOURCES.md` for the provenance of external figures.
- Public breach shares are rounded aggregates used only to weight a
  category-to-axis mapping; they are not re-published as individual records.
  Confirm exact values against the OCR breach portal before final submission.

## License

Code is released for review and reproducibility. A license
(e.g. MIT for code, CC BY 4.0 for documentation) will be finalized on
acceptance.
