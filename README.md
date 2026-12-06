# Clinical Risk Model Auditor

Train a clinical risk model at a simulated "Hospital A", then audit it on shifted hospitals. Everything runs in the browser on **synthetic data** (no patients, no clinical advice).

## What it audits
- **Discrimination:** AUROC.
- **Calibration:** Brier score, ECE, calibration slope and calibration-in-the-large, reliability diagrams.
- **Dataset shift:** B = older patients (covariate shift), C = glucose assay offset (measurement shift), D = prevalence change (prior shift).
- **Decision value:** decision-curve net benefit vs treat-all / treat-none.
- **Fairness lens:** subgroup AUROC / ECE by sex and age band.
- **Repair:** intercept-only recalibration on a 500-patient local sample.

## Method
Known data-generating process with an age x glucose interaction the model cannot express; L2 logistic regression by gradient descent on Hospital A only; seeded RNG for reproducibility.

## Limitations
Synthetic, low-dimensional; real shifts are messier; small subgroups give noisy estimates.

MIT licensed.
