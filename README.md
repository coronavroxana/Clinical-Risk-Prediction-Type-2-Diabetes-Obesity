# Chronic Disease Risk Prediction — Diabetes & Obesity

Comparative ML study: do behavioral patterns or clinical body measurements 
better predict Type 2 diabetes risk?

## Research Questions

**RQ1:** Which predicts diabetes risk more accurately: self-reported behavioral 
indicators (BRFSS 2015) or objectively measured anthropometrics (NHANES 2021-2022)?

**RQ2:** Can anthropometric measurements predict HbA1c levels with RMSE < 0.5%?

## Datasets

| Dataset | Source | N | Target | Year |
|---|---|---|---|---|
| BRFSS | CDC / UCI ML Repository | 253,680 | Self-reported diabetes | 2015 |
| NHANES | CDC National Health Survey | 6,715 | HbA1c ≥ 5.7% (lab-measured) | 2021-2022 |

## Novel Feature — WAR

Waist-to-Arm Circumference Ratio (BMXWAIST / BMXARMC) engineered as proxy 
for metabolic risk combining central adiposity and peripheral muscle mass.
Inspired by Jung et al. (2013) and Granzotto et al. (2024).

## Methodology

1. EDA and class distribution analysis on both datasets
2. Feature selection via correlation analysis (|r| > 0.10 with target)
3. Height-stratified median imputation for 912 missing anthropometric values
4. Mann-Whitney U hypothesis testing across 5 anthropometric ratios vs HbA1c
5. Classification: Logistic Regression, Random Forest, CatBoost on both datasets
6. Regression: Linear Regression, Random Forest for HbA1c continuous prediction
7. Cross-dataset comparison on AUC-ROC and Precision

## Results — Classification (RQ1)

| Dataset | Model | AUC-ROC | Precision |
|---|---|---|---|
| BRFSS (behavioral) | CatBoost | 0.80 | 0.29 |
| **NHANES (anthropometric)** | **CatBoost** | **0.81** | **0.57** |

Equivalent AUC-ROC with nearly double the precision — using 38x fewer observations.

## Results — Hypothesis Testing

| Metric | Δ Median HbA1c | p-value |
|---|---|---|
| WHR (Waist/Hip) | +0.40% | 1.32e-93 |
| WHeightR (Waist/Height) | +0.40% | 1.88e-86 |
| WAR (Waist/Arm) — novel | +0.30% | 1.28e-65 |
| BMI | +0.20% | 7.94e-40 |

## Results — Regression (RQ2)

| Model | R² | RMSE | MAE |
|---|---|---|---|
| Dummy (mean) | 0.00 | 1.03 | 0.59 |
| Linear Regression | 0.13 | 0.95 | 0.54 |
| Random Forest | 0.17 | 0.94 | 0.53 |

Target not achieved (RMSE 0.94 vs 0.50). Finding validates clinical practice: 
anthropometrics stratify population risk but cannot replace lab HbA1c for 
individual diagnosis.

## Key Takeaways
- WHR and WHeightR outperform BMI as diabetes risk indicators (2x effect size)
- Objective measurements achieve equivalent AUC-ROC to self-reported behavioral data
- Precision advantage of anthropometric model has real screening implications
- WAR warrants further investigation in larger clinical samples

## References
- Jung et al. (2013). Thigh circumference and diabetes. *Journal of Epidemiology*, 23(5).
- Granzotto et al. (2024). Waist-to-calf circumference ratio. *Scientific Reports*, 14.

## Stack
`Python` `CatBoost` `Scikit-learn` `Pandas` `NumPy` `Matplotlib` `Seaborn` 
`SciPy` `UCI ML Repository` `NHANES` `BRFSS`
