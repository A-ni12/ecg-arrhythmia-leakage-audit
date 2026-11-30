# ecg-arrhythmia-leakage-audit
Intra- vs inter-patient audit of XGBoost heartbeat classification on MIT-BIH
# Auditing Leakage and Missed Abnormal Beats in Tabular ECG Arrhythmia Classification

Code for the paper "Auditing Leakage and Missed Abnormal Beats in Tabular ECG
Arrhythmia Classification: An Intra- vs. Inter-Patient Study with XGBoost".

## What it does
Compares intra-patient (random beat-wise), inter-patient (de Chazal DS1/DS2) and
patient-wise cross-validation protocols, with and without the record identifier;
tests class weights, SMOTE and threshold tuning; runs an RR-interval ablation;
and compares XGBoost with Random Forest, LightGBM and an MLP.

## Data
MIT-BIH Arrhythmia Database beat-level feature table (44 records, 32 features per beat).
Not included. Original database: https://physionet.org/content/mitdb/
Place the file next to the notebook and set `CSV_PATH` in the configuration cell.

## Run
    pip install numpy pandas scikit-learn xgboost lightgbm imbalanced-learn matplotlib xlrd openpyxl
    python arrhythmia_experiments.py --csv mit-bih.xls --quick   # fast trial
    python arrhythmia_experiments.py --csv mit-bih.xls           # full run

Or open `arrhythmia_experiments.ipynb` (works in Jupyter and Google Colab).
Outputs go to `results/`.

## Author
Aniket Sharma, Ganga Institute of Technology and Management
