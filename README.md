# Bank Customer Churn Prediction

Predicts which bank customers are likely to leave, using the 10,000-customer Bank Churn dataset (about 20% churn).

## Results (held-out test set, 20%)
| Model | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|
| Stacking | 0.756 | 0.511 | 0.610 | 0.866 |
| Gradient Boosting | 0.776 | 0.484 | 0.596 | 0.865 |
| Random Forest | 0.571 | 0.671 | 0.617 | 0.861 |
| Logistic Regression | 0.388 | 0.703 | 0.500 | 0.777 |

With the decision threshold tuned by cross-validation on the training set only (0.27), the Stacking model reaches precision 0.60, recall 0.66 and F1 0.63 on the test set.

## Key findings
- Age, number of products and balance are the strongest churn drivers.
- Germany churns about twice as much as France and Spain; customers aged 41-60, single-product customers and inactive members churn more.

## Files
- `Bank_Churn_Prediction.ipynb`: full analysis (EDA, features, models, evaluation, recommendations)
- `Bank_Churn.csv`: dataset (put it next to the notebook)

## Run
Open the notebook in Google Colab, upload `Bank_Churn.csv`, and run all cells. XGBoost, LightGBM and CatBoost are used automatically when installed; otherwise scikit-learn equivalents are used.
