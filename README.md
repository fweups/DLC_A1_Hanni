# DLC Assignment 1 — Leakage-Free Data Preparation & MLP Intrusion Detection

Yerkenaz Bazarbayeva
CS-2428

## Dataset
- CIC-IDS2017 `MachineLearningCSV.zip` (8 CSV files, 2,830,743 rows, 80 columns)
- Official source link: https://www.unb.ca/cic/datasets/ids-2017.html
- Dataset is **not** uploaded to this repository.

## Hardware
- Google Colab CPU (no GPU), ~12 GB RAM

## Seeds
- Global seed: 42
- MLP seeds tested: 42, 43, 44

## Run order
1. Task 1 — Data Audit
2. Task 2 — Cleaning + Leakage-Free Split (verify hash overlap 0/0/0)
3. Task 3 — Logistic Regression + HistGradientBoosting baselines
4. Task 4 — PyTorch MLP (3 seeds, early stopping on val PR-AUC)
5. Task 5 — Test evaluation (threshold from val), confusion matrix, per-attack recall, error analysis
6. Task 6 — Naive leakage experiment (no dedup, fit on all data)

## Repository structure
- `DLC_A1_Notebook.ipynb` — executed notebook with all outputs
- `Task_1_Data_Audit/` — audit table CSV + screenshots
- `Task_2_Cleaning_Splits/` — split manifest (.csv.gz) + screenshots
- `Task_3_Baselines/` — LR & HGB tuning tables + screenshots
- `Task_4_MLP/` — MLP seed results, learning curves + screenshots
- `Task_5_Evaluation/` — comparison table, per-attack recall, confusion matrix + screenshots
- `Task_6_Leakage_Experiment/` — naive vs clean comparison + screenshots
- `outputs_log.txt` — plain text summary of key numbers

## Expected runtime
Full pipeline ~40–60 min on Colab CPU.
