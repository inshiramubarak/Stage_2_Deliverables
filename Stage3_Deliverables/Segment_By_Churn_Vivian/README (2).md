# Stage 3 – Predictive Modelling Visualisations

## Project Overview

This stage of the Telecom Customer Segmentation and Churn Prediction project focuses on visualising ANN model performance, customer churn patterns across customer segments, and the key predictive factors associated with churn.

## Objectives

- Evaluate the performance of the ANN model.
- Identify customer segments with the highest churn rates.
- Compare actual and predicted churn across customer segments.
- Visualise the most important customer churn predictive factors.
- Support data-driven customer retention strategies.

## 1. ANN Training Performance

The training performance curves compare training and validation accuracy, loss and AUC across epochs.

The results show improving model performance during training, with decreasing loss and relatively stable validation performance in later epochs.

## 2. ANN Confusion Matrix

The confusion matrix evaluates the classification performance of the ANN model using 1,409 test records.

- True Negatives: 718
- False Positives: 317
- False Negatives: 88
- True Positives: 286

The model achieves approximately 71.3% accuracy and 76.5% churn recall. However, the number of false positives indicates that some customers who did not churn were incorrectly classified as churners.

## 3. ANN ROC Curve

The ROC curve evaluates the model's ability to distinguish between customers who churn and those who do not.

The model achieved a ROC-AUC score of 0.808, demonstrating good discriminatory performance compared with random classification.

## 4. Historical Customer Churn by Segment

| Customer Segment | Observed Churn Rate |
|---|---:|
| Cluster 2 | 48.6% |
| Cluster 0 | 24.5% |
| Cluster 1 | 15.8% |
| Cluster 3 | 4.7% |

Cluster 2 has the highest historical churn rate and should be prioritised for customer retention initiatives. Cluster 3 has the lowest observed churn rate.

## 5. Actual vs Predicted Customer Churn by Segment

| Segment | Actual Churn | Classified as Churn |
|---|---:|---:|
| Cluster 2 | 49.9% | 87.7% |
| Cluster 0 | 22.8% | 43.5% |
| Cluster 1 | 14.5% | 13.8% |
| Cluster 3 | 5.3% | 0.5% |

The ANN model identifies Cluster 2 as the highest-risk segment. However, it classifies substantially more customers as churners than actually churned in Clusters 2 and 0.

Cluster 1 shows relatively close agreement between actual and predicted churn rates, while Cluster 3 shows underprediction.

## 6. Customer Churn Predictive Factors

The five strongest predictive factors based on permutation importance are:

| Feature | Decrease in ROC-AUC |
|---|---:|
| Customer Tenure | 0.2062 |
| Monthly Charges | 0.1157 |
| Senior Citizen | 0.0072 |
| Phone Service | 0.0067 |
| Dependents | 0.0032 |

Customer tenure and monthly charges are the two strongest predictive factors, supporting the relevance of the features used during Stage 2 customer segmentation.

## Business Recommendations

- Prioritise Cluster 2 for targeted retention campaigns.
- Provide personalised retention offers to Cluster 0.
- Review pricing and service affordability.
- Strengthen customer onboarding and engagement.
- Maintain customer satisfaction across lower-risk segments.
- Review classification thresholds to reduce unnecessary retention interventions.

## Limitations

- Predicted churn classifications are not guaranteed future churn outcomes.
- Permutation importance measures predictive relevance rather than causation.
- Historical churn rates and test-set churn rates represent different evaluation populations.
- False positives and false negatives should be considered when developing retention strategies.
- The segment and feature importance visualisations use analytical results supplied by Vatsal.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab
- GitHub

## Collaboration and Acknowledgements

The ANN performance visualisations were developed using the team's predictive modelling outputs.

The customer segment comparisons and churn-factor visualisations were developed using Vatsal's Stage 3 analytical findings to maintain consistency across team deliverables.

## Prepared By

Vivian Sawe

Data Analyst – Stage 3 Visualisations
