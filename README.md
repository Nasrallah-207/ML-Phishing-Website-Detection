# Machine Learning-Based Phishing Website Detection

## Project Overview

This project investigates the effectiveness of supervised
machine learning algorithms in detecting phishing websites
using extracted website security features.

## Dataset

- Source: UCI Machine Learning Repository
- Dataset: Phishing Websites
- Total records: 11,055
- Input features: 30
- Legitimate records: 6,157
- Phishing records: 4,898

Dataset link:
https://archive.ics.uci.edu/dataset/327/phishing+websites

## Methodology

1. Exploratory data analysis
2. Duplicate and conflicting label analysis
3. Group-aware train/test splitting
4. Machine learning model training
5. Group-aware cross-validation
6. Performance evaluation
7. Feature importance analysis
8. Model serialization and verification

## Data Leakage Prevention

The dataset contained 5,270 repeated feature rows
and 64 feature combinations with conflicting labels.

StratifiedGroupKFold was used to ensure that identical
feature combinations did not appear in both the training
and testing sets.

- Training samples: 8,841
- Testing samples: 2,214
- Overlapping feature groups: 0

## Experimental Results

| Model | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| Random Forest | 95.26% | 93.95% | 95.22% | 94.58% |
| Decision Tree | 93.54% | 91.41% | 93.97% | 92.67% |
| Logistic Regression | 91.60% | 91.19% | 89.29% | 90.23% |
| Dummy Classifier | 56.55% | 0.00% | 0.00% | 0.00% |

Random Forest achieved the highest mean cross-validation
F1-score of 94.61%, with a standard deviation of
0.37 percentage points across three folds.

## Model Comparison

![Model Comparison](model_comparison.png)

## Confusion Matrix

![Confusion Matrix](confusion_matrix.png)

## Feature Importance

![Feature Importance](feature_importance.png)

SSL final state and URL of anchor were the two most
important features according to the Random Forest's
built-in feature importance measure.

## Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Joblib
- Google Colab

## Reproducibility

Install the dependencies:

    pip install -r requirements.txt

Open the project notebook and execute the cells in order.

## Limitations

- The model requires pre-extracted website features.
- Direct classification of raw URLs is not implemented.
- Performance is specific to the selected dataset.
- Grouping identical features does not guarantee domain
  or temporal independence.
- Feature importance does not establish causation.

## Future Work

- Implement automatic URL feature extraction.
- Evaluate on more recent phishing datasets.
- Investigate model robustness and generalization.
- Explore additional model interpretation methods.

## Development

Independent undergraduate learning project developed
with AI-assisted coding and debugging.
