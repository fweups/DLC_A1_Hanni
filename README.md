# DLC Assignment 1: Leakage-Free Data Preparation and MLP-Based Intrusion Detection

Yerkenaz Bazarbayeva
CS-2428

## Dataset
- Source: CIC-IDS2017 `MachineLearningCSV.zip` from the official CIC-IDS2017 page
- Files used: 8 CSV capture files

## Hardware
- Google Colab CPU (no GPU)
- RAM: ~12 GB

## Seeds
- NumPy / PyTorch / scikit-learn: `SEED = 42` (MLP seeds tested: 42, 43, 44)

## Run order
1. Open notebook in Google Colab
2. Mount Google Drive
3. Run Task 1 (Audit) cells
4. Run Task 2 (Cleaning + splits) cells - verify overlap 0/0/0
5. Run Task 3 (Logistic Regression + HistGradientBoosting)
6. Run Task 4 (MLP PyTorch, 3 seeds)
7. Run Task 5 (Test evaluation + error analysis)
8. Run Task 6 (Naive leakage experiment)

## Expected run time
- Full pipeline ~40–60 minutes on Colab CPU

## Files
- `DLC_A1_Notebook.ipynb`
- `report.pdf`
- `split_manifest.csv` (in outputs folder)
- `task1_audit_table.csv`, `task5_comparison_table.csv`, `task6_naive_vs_clean.csv`, plots

## Reproduction notes
- Random seed fixed to 42; MLP seeds 42, 43, 44.
- Split manifest saved at `/content/dlc_a1/outputs/split_manifest.csv`.
