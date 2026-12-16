# Task 4: Classification with Logistic Regression

Binary classifier for breast tumours (malignant or benign).

## Steps
1. Loaded the Breast Cancer Wisconsin data (569 rows, 30 features).
2. Stratified 80/20 split and standardization.
3. Fitted logistic regression.
4. Evaluated with confusion matrix, precision, recall and ROC-AUC.
5. Tuned the threshold with cross-validation on the training data and plotted the sigmoid curve.

## Results (test set)
ROC-AUC 0.996.

| Threshold | Precision | Recall |
|---|---|---|
| 0.50 | 0.975 | 0.929 |
| 0.20 (tuned) | 0.911 | 0.976 |

## Files
- `Task4_Logistic_Regression.ipynb`: code and outputs
- `Breast-Cancer-Wisconsin.csv`: data (from scikit-learn's `load_breast_cancer`)

## Run
`pip install pandas numpy matplotlib scikit-learn jupyter`, then open the notebook and run all cells.
