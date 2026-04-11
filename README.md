# 1. Project Overview

This project implements and evaluates the ensemble learning framework proposed in Samerei et al. (2024). The objective is to predict the injury severity of pile-up crashes by analyzing real-time traffic, environmental, and human factors. While the original study focused on an Iranian freeway corridor, this implementation adapts the methodology to the US Midwest (NHTSA Region 4) using the 2019 CRSS dataset.

---

# 2. Code Structure

The script is organized into five main phases:

| Phase | Line Numbers | Description |
|---|---|---|
| Setup | 1–51 | Imports libraries, configures environment (local/Colab), validates data path |
| Utility Functions | 54–77 | Finds CSV files, saves plots, defines which columns to load from each data table |
| Data Cleaning | 79–108 | Reads raw CRSS files, removes placeholder codes (99, 98, etc.), saves cleaned versions |
| Feature Engineering | 110–170 | Merges all five tables, creates TV/C ratio, heavy vehicle percentage, interaction features, and severity target |
| Model Training | 171–End | Splits data, applies SMOTE/oversampling, trains six models (CatBoost, XGBoost, etc.), prints results, optionally generates plots |

---

# 3. Dependencies & Setup

The project requires Python 3.8+ and the following libraries:

- **pandas, numpy** → data processing
- **scikit-learn** → ML models and metrics
- **imbalanced-learn** → SMOTE, oversampling
- **xgboost, lightgbm, catboost** → gradient boosting models
- **matplotlib** → plotting
- **shap** → model explainability

---

# 4. Dataset — Download Instructions

The dataset used is the **NHTSA Crash Report Sampling System (CRSS) 2019**. It is a publicly available government dataset and can be downloaded for free.

> **Why automatic download is not implemented:** The NHTSA file server does not provide a stable direct-download URL that works with `wget` or `requests` — the download page uses a JavaScript redirect that cannot be scripted reliably. For this reason, manual download is required.

## 4.1 Manual Download Steps

1. Go to: <https://www.nhtsa.gov/file-downloads?p=nhtsa/downloads/CRSS/2019/>
2. Click **CRSS2019CSV.zip** to download the archive
3. Unzip the archive — you will get a folder named `CRSS2019CSV`
4. Place the `CRSS2019CSV` folder anywhere on your machine and note its full path

---

# 5. How to Run the Code

## Option A: On Your Own Computer

1. Edit lines 27–28 in the script to set the path to your `CRSS2019CSV` folder.
2. Run the script:
   ```bash
   python PileUpCrashSeverity_RegionalAnalysis.py
   ```

## Option B: On Google Colab

1. Upload the script to your Google Drive.
2. Upload the `CRSS2019CSV` folder to your Drive as well.
3. Edit the configuration at the top of the script to point to your Drive path.
4. Run the script in a Colab cell.

---

# 6. What You'll See When You Run It

**Terminal Output ** You'll get a table showing how each model performed, Bar Chart, SHAP Balues and ROC curves:

| Model | Accuracy | Recall | Precision | F1 Score | ROC-AUC |
|---|---|---|---|---|---|
| CART | xx | xx | xx | xx | xx |
| Random Forest | xx | xx | xx | xx | xx |
| XGBoost | xx | xx | xx | xx | xx |
| LightGBM | xx | xx | xx | xx | xx |
| AdaBoost | xx | xx | xx | xx | xx |
| CatBoost | xx | xx | xx | xx | xx |

---

# 7. Code Attribution and Implementation Breakdown

The original paper provided the conceptual framework, feature definitions, and modeling strategy. The source code was not published. The tables below briefly summarize the implementation.

## 7.1 Adapted from Paper Methodology

| Code Section | Line Numbers | Description | Source from Paper |
|---|---|---|---|
| Multi-vehicle crash definition | 116 | Filters crashes with ≥3 vehicle forms | Section 2 (vehicle count condition) |
| Use of traffic + environmental variables | 70–76, 156–158 | Merges crash, vehicle, environment tables | Section 2 (multi-source data integration) |
| TV/C ratio feature, Heavy vehicle ratio (HVV/TV) | 143–145 | TOTAL_VEH / CAPACITY_PROXY; HEAVY_COUNT / TOTAL_VEH | Section 2.1 (TV/C as congestion indicator, HVV/TV definition) |
| Target severity classification | 162 | MAX_SEV ≥ 4 as binary severe | Section 2 (F&IN vs PDO) |
| Multiple ML models | 222–228 | Six ensemble models compared | Section 3 (ML model framework) |
| CatBoost as best model | 213–215, 236–246 | CatBoost with oversampling | Abstract + Section 3 (CatBoost superior) |
| Model evaluation metrics | 228–233, 240–245 | Accuracy, Recall, F1, ROC-AUC | Section 3.4 (Equations 6–10) |
| SHAP interpretation | 276–279 | TreeExplainer, summary plot | Section 3.5 (SHAP method) |

## 7.2 Original Contributions

| Code Section | Line Numbers | Description |
|---|---|---|
| CSV File Handling | 53–60 | Case-insensitive file finder (.CSV or .csv) |
| Plotting Utilities | 62–68, 269–284 | Custom visualization for model comparison and results (commented) |
| Data Cleaning Pipeline | 78–107 | Handling of CRSS-specific sentinel codes (99, 98, 7–9, etc.) |
| Pile-Up Filtering | 116 | Restricts analysis to crashes with 3+ vehicles |
| Capacity Proxy | 144 | LANES × 2000 as approximation (paper used actual loop detector data) |
| Distraction & Factor Counts | 148–154 | Additional features not present in the original study |
| Interaction Features | 164–166 | SP×TVC, SP×VSEV, and HEAVY×SPEED to capture non-linear effects |

## 7.3 Standard Library Usage

| Library | Components Used |
|---|---|
| scikit-learn | train_test_split, SimpleImputer, DecisionTreeClassifier, RandomForestClassifier, AdaBoostClassifier, evaluation metrics |
| imbalanced-learn | SMOTE, RandomOverSampler |
| catboost | CatBoostClassifier |
| xgboost | XGBClassifier |
| lightgbm | LGBMClassifier |
| shap | TreeExplainer, summary_plot |
| matplotlib | Plot generation and saving |
