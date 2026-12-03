# Comparative Evaluation of Single-Omics and Integrated Multi-Omics Features for Breast Cancer Subtype Classification

**A machine learning study using TCGA-BRCA mRNA expression and DNA methylation data**

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![Data](https://img.shields.io/badge/Data-TCGA--BRCA-orange.svg)](https://github.com/pykale/data)

---

## Overview

Breast cancer is a heterogeneous disease with distinct molecular subtypes that differ in biology and clinical outcome. This project investigates whether integrating **mRNA gene expression** and **DNA methylation** improves subtype classification compared with using either omics layer alone.

We systematically compare:
- Single-omics models (mRNA only / methylation only)
- Integrated multi-omics models (mRNA + methylation)
- Two classifiers: **Logistic Regression** and **Random Forest**

**Research question**  
Does integrating mRNA expression and DNA methylation features improve breast cancer subtype classification compared with using either omics dataset independently?

---

## Key Results

| Evaluation Metric              | Best-Performing Model              | Score   |
|--------------------------------|------------------------------------|---------|
| Test Accuracy                  | Logistic Regression – mRNA         | 79.09%  |
| Test Macro-F1                  | Logistic Regression – Integrated   | 72.29%  |
| Test Balanced Accuracy         | Logistic Regression – Integrated   | 72.24%  |
| Cross-validation Accuracy      | Random Forest – mRNA               | 73.21%  |

**Main takeaways**
- mRNA expression alone achieved the highest test accuracy (79.09%).
- Integrated features achieved the best class-balanced performance (macro-F1 and balanced accuracy) with Logistic Regression.
- DNA methylation alone underperformed relative to mRNA with both classifiers.
- Multi-omics integration improved some metrics but did **not** consistently outperform the best single-omics model across all settings.

---

## Dataset

Preprocessed TCGA-BRCA multi-omics data from the [pykale](https://github.com/pykale/data) repository.

| Parameter                  | Value                  |
|----------------------------|------------------------|
| Dataset                    | TCGA-BRCA              |
| Disease                    | Breast Invasive Carcinoma |
| Total samples              | 875                    |
| Training samples           | 612                    |
| Test samples               | 263                    |
| mRNA features              | 1,000                  |
| DNA methylation features   | 1,000                  |
| Classes (PAM50 subtypes)   | 5                      |

**PAM50 subtype encoding**

| Encoded Label | Subtype          |
|---------------|------------------|
| 0             | Normal-like      |
| 1             | Basal-like       |
| 2             | HER2-enriched    |
| 3             | Luminal A        |
| 4             | Luminal B        |

**Note on class imbalance**: Luminal A is the majority class; HER2-enriched is the smallest group (only 14 samples in the test set).

---

## Methods

### Analysis Pipeline
1. Data loading and integrity checks (label consistency across omics layers)
2. Exploratory data analysis (class distribution, feature statistics, missing values)
3. Single-omics modeling (mRNA and methylation independently)
4. Feature-level multi-omics integration (concatenation → 2,000 features)
5. Model training: Logistic Regression and Random Forest
6. Evaluation: Accuracy, Macro-F1, Balanced Accuracy, Confusion Matrices
7. Stratified 5-fold cross-validation
8. Feature importance analysis (Random Forest impurity importance)
9. Comparative analysis and result export

### Models
- **Logistic Regression** (`sklearn.linear_model.LogisticRegression`)
- **Random Forest** (`sklearn.ensemble.RandomForestClassifier`)

Both models were evaluated under identical train/test splits and cross-validation folds.

---

## Repository Structure

```
├── BRCA_Multiomics_Classification.ipynb   # Full analysis notebook
├── outputs/
│   ├── tables/
│   │   ├── final_model_comparison.csv
│   │   ├── cross_validation_summary.csv
│   │   ├── test_set_results.csv
│   │   ├── test_set_predictions.csv
│   │   ├── integrated_feature_importance.csv
│   │   ├── top20_mrna_features.csv
│   │   └── top20_methylation_features.csv
│   └── figures/
│       ├── model_performance_comparison.png
│       ├── six_model_confusion_matrices.png
│       ├── cross_validation_comparison.png
│       ├── omics_importance_comparison.png
│       └── top40_integrated_feature_importance.png
├── requirements.txt
└── README.md
```

---

## How to Reproduce

### 1. Clone the repository
```bash
git clone https://github.com/<your-username>/TCGA-BRCA-MultiOmics-Classification.git
cd TCGA-BRCA-MultiOmics-Classification
```

### 2. Create environment
```bash
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Run the notebook
Open `BRCA_Multiomics_Classification.ipynb` in Jupyter / VS Code / Google Colab.

The notebook automatically downloads the public dataset from:
```
https://github.com/pykale/data/raw/main/multiomics/TCGA_BRCA.zip
```

All results (tables + figures) are saved to the `outputs/` directory.

---

## Results Summary

### Test-set Performance

| Model                        | Accuracy | Macro-F1 | Balanced Accuracy |
|------------------------------|----------|----------|-------------------|
| Logistic Regression – mRNA   | 0.7909   | 0.7123   | 0.7108            |
| Logistic Regression – Meth   | 0.6996   | 0.6242   | 0.6138            |
| Logistic Regression – Integrated | 0.7833 | **0.7229** | **0.7224**     |
| Random Forest – mRNA         | 0.7567   | 0.6882   | 0.6628            |
| Random Forest – Meth         | 0.6236   | 0.4167   | 0.4217            |
| Random Forest – Integrated   | 0.7681   | 0.6997   | 0.6765            |

### Cross-validation (Stratified 5-fold)

| Model                        | Accuracy (mean ± SD) | Macro-F1 (mean ± SD) | Balanced Acc (mean ± SD) |
|------------------------------|----------------------|----------------------|--------------------------|
| Logistic Regression – mRNA   | 0.696 ± 0.029        | 0.631 ± 0.041        | 0.628 ± 0.045            |
| Logistic Regression – Meth   | 0.611 ± 0.043        | 0.556 ± 0.050        | 0.558 ± 0.053            |
| Logistic Regression – Integrated | 0.680 ± 0.037    | 0.623 ± 0.047        | 0.621 ± 0.046            |
| Random Forest – mRNA         | **0.732 ± 0.039**    | **0.654 ± 0.047**    | **0.634 ± 0.053**        |
| Random Forest – Meth         | 0.619 ± 0.028        | 0.465 ± 0.023        | 0.460 ± 0.031            |
| Random Forest – Integrated   | 0.722 ± 0.019        | 0.635 ± 0.028        | 0.613 ± 0.039            |

---

## Key Insights

1. **mRNA expression is highly informative** for PAM50 subtype classification in this dataset.
2. **Integration helps class balance** — Logistic Regression on the combined feature set achieved the best macro-F1 and balanced accuracy.
3. **Methylation alone is weaker** under the current feature selection and model settings.
4. **No free lunch** — multi-omics integration does not automatically improve every metric or every classifier.
5. Performance is sensitive to class imbalance (particularly the small HER2-enriched group).

---

## Limitations

- Analysis uses preprocessed benchmark data (1,000 selected features per omics layer) rather than raw sequencing / methylation arrays.
- No hyperparameter tuning beyond model defaults.
- Feature importance is based on Random Forest impurity; this reflects predictive contribution, not biological causality.
- No external validation cohort.
- Clinical covariates (stage, grade, treatment, survival) were not included.
- Encoded labels (0–4) follow the original MOGONET / pykale mapping; independent verification against clinical PAM50 calls is recommended for biological interpretation.

---

## Future Work

- Hyperparameter optimization (Optuna / RandomizedSearchCV)
- Additional models (XGBoost, LightGBM, simple neural networks)
- Permutation importance or SHAP values for more reliable feature ranking
- Class-weight balancing / resampling strategies
- Integration of clinical variables or survival endpoints
- External validation on an independent BRCA cohort

---

## Requirements

```
pandas
numpy
scikit-learn
matplotlib
seaborn
```

See `requirements.txt` for minimum versions.

---

## Citation / Data Source

Dataset: [pykale/data – TCGA_BRCA](https://github.com/pykale/data)

Original multi-omics benchmark associated with the MOGONET paper and related TCGA-BRCA studies.

---

## Author

Riya



