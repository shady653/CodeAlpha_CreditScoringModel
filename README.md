# CodeAlpha – Credit Scoring Model

## Project Overview
This project predicts creditworthiness using Machine Learning algorithms.

## Objective
To classify individuals into good and bad credit categories using financial information.

## Dataset
- German Credit Dataset
- Source: OpenML
- Total records: 1000

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Algorithms Used
1. Logistic Regression
2. Decision Tree
3. Random Forest

## Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix

## Project Files
- CodeAlpha_Task1_Credit_Scoring.ipynb
- credit_scoring_model.joblib
- credit_model_comparison.csv

## How to Run
1. Open Google Colab.
2. Upload the notebook.
3. Run all cells.

## Internship
CodeAlpha Machine Learning Internship

## Model Performance Results

We trained and evaluated three machine learning classification models for credit scoring.

### Performance Comparison

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Random Forest | 72.00% | 78.77% | 82.14% | 80.42% | 77.95% |
| Logistic Regression | 70.50% | 77.55% | 81.43% | 79.44% | 75.94% |
| Decision Tree | 68.50% | 72.51% | 88.57% | 79.74% | 67.99% |

### Best Performing Model

Random Forest achieved the best overall performance with:

- Accuracy: 72.00%
- Precision: 78.77%
- Recall: 82.14%
- F1-score: 80.42%
- ROC-AUC: 77.95%

The Decision Tree model achieved the highest recall of 88.57%.

### Conclusion

Among the three models, Random Forest performed best overall based on ROC-AUC and accuracy. This project demonstrates how machine learning classification algorithms can be used for credit scoring prediction.
