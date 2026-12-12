# cvd-assessment

**Paper:** [Cvd assessment.pdf](Cvd%20assessment.pdf) (manuscript, 2026; not yet submitted)

*Continuous Cardiovascular Risk Estimation via Interpretable Regression with Clinically Derived Features*

**Authors:** Shakib Taher Joy, Arijeet Barua, Dr. Mohammad Monirujjaman Khan
(Electrical and Computer Engineering, North South University, Dhaka, Bangladesh)

**Summary.** We frame cardiovascular-disease (CVD) risk estimation as **regression** on a
continuous risk score rather than binary classification. Using 1,529 patient records from
Jamalpur Medical College Hospital, Bangladesh (CAIR-CVD-2025), we add four clinically derived
features (TC/HDL ratio, non-HDL cholesterol, pulse pressure, mean arterial pressure), compare
six regression models, and interpret the final model with coefficients and SHAP.

**Key finding.** Regularized linear models matched or beat tree ensembles (Ridge test
R² = 0.971 vs. 0.944–0.961), suggesting the target follows a structured clinical scoring rule.
SHAP showed that BMI, diabetes status, systolic blood pressure, and total cholesterol dominated
the predictions, while the engineered features contributed little. See the paper for details.

## Contributions
- **Shakib Taher Joy:** conceived the project and proposed the regression framing; built the initial pipeline, from data processing to the regression models; clinically derived feature engineering; model development and tuning; SHAP and coefficient analysis; literature review; and the feature-engineering and modeling sections of the paper.
- **Arijeet Barua:** proposed and contributed the residual and predicted-versus-true diagnostic analyses; reviewed modeling choices.
- **Dr. Mohammad Monirujjaman Khan:** supervision.

## Dataset
CAIR-CVD-2025 (Nirob et al., 2025), Mendeley Data:
https://data.mendeley.com/datasets/d9scg7j8fp/1. Download it there; the data are not
redistributed in this repository.

## Repository contents
- `CVD.ipynb`: full pipeline, including preprocessing, feature engineering, the six
  regression models, the correlation heatmap, predicted-vs-true and residual plots, and SHAP plots
- `Cvd assessment.pdf`: the manuscript

## Reproducing
1. Download the CAIR-CVD-2025 dataset from the Mendeley link above.
2. Open `CVD.ipynb`, set the path to the downloaded file, and run all cells.

## License
Code: GPL-3.0 (see `LICENSE`). The dataset remains under its original terms on Mendeley Data.
