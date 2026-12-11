# Student Depression Detection

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white) ![SHAP](https://img.shields.io/badge/SHAP-FF0051?style=flat-square) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white) ![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)

An interpretable classifier that flags students at risk of depression from academic, lifestyle and demographic survey answers. It uses **elastic-net logistic regression** for sparse feature selection and **SHAP** to explain predictions.

> Educational project only. This is not a medical or diagnostic tool.

## Pipeline
1. Load and audit the data (CSV/Excel consistency check)
2. Handle missing values and outliers
3. Pearson correlation analysis
4. Encode categoricals, standardize, and select sparse features
5. Train elastic-net logistic regression
6. Evaluate on a held-out test set against a majority-class baseline
7. Explain the model with linear SHAP

## Results (held-out test set)

| Metric | Elastic-net LR | Majority baseline |
|---|---|---|
| ROC AUC | 0.992 | 0.500 |
| Average precision | 0.988 | 0.269 |
| Balanced accuracy | 0.965 | 0.500 |
| F1 (depressed) | 0.957 | 0.000 |

## How to run
```bash
pip install -r requirements.txt
jupyter notebook notebooks/Lab09_Student_Depression.ipynb
```

## Tech stack
Python · pandas · scikit-learn · SHAP-style linear attribution · Matplotlib

## Author

**Youssef Tamer Faisal** — AI & Data Science, AASTMT
[LinkedIn](https://www.linkedin.com/in/youssef-tamer-812b162b5/) · [GitHub](https://github.com/Yousseftamer215)

## License

Released under the [MIT License](LICENSE).
