# Customer Churn Prediction

Predicting which bank customers are likely to leave, using demographics, account activity and product use. The full analysis is in `Customer Churn Prediction.ipynb`.

## Approach

- Explored 10,000 customer records, of which about 20% had left
- Engineered features such as age group, tenure group and product usage
- Split the data 80/20, then balanced the training set only, using SMOTE
- Trained and compared five models on the same test set of 2,000 customers

## Results

| Model | Accuracy | F1 score | ROC AUC |
|---|---|---|---|
| **Gradient Boosting** | **86.3%** | **0.63** | **0.86** |
| Random Forest | 85.1% | 0.58 | 0.84 |
| SVM | 81.4% | 0.46 | 0.77 |
| K-Nearest Neighbors | 80.2% | 0.48 | 0.74 |
| Logistic Regression | 80.0% | 0.47 | 0.77 |

Gradient Boosting performed best. When it predicts that a customer will leave, it is right 70% of the time, and it finds 57% of those who do.

## What the data shows

Churn is higher among older customers, inactive members, customers in Germany and those with fewer products.

## Limits

- The best model still misses about 4 in 10 customers who leave.
- About 80% of customers stay, so accuracy alone is misleading: always predicting "stays" would already score about 80%.

## Tools

Python, pandas, scikit-learn, imbalanced-learn, Matplotlib, Seaborn
