# Predictive_Modeling – ANN Customer Churn Model (Stage 3)

## Model
- Feed-forward ANN, architecture **D: 64-32-16** chosen by 5-fold CV ROC-AUC (0.8218 ± 0.0146)
- Input: 16 features | Output: 1 sigmoid unit (churn probability) | 4,161 parameters
- Adam optimiser, binary cross-entropy, class weights, early stopping (best epoch 30), learning-rate reduction
- Decision threshold 0.469 (F1-optimal on the validation set)

| Role | Layer | Units | Activation | Regularisation | Parameters |
|---|---|---|---|---|---|
| Input | customer_features | 16 | – | – | 0 |
| Hidden | hidden_1 | 64 | relu | L2 = 0.0001 | 1,088 |
| Hidden (regularisation) | batch_norm_1 | – | – | – | 256 |
| Hidden (regularisation) | dropout_1 | – | – | rate = 0.4 | 0 |
| Hidden | hidden_2 | 32 | relu | L2 = 0.0001 | 2,080 |
| Hidden (regularisation) | batch_norm_2 | – | – | – | 128 |
| Hidden (regularisation) | dropout_2 | – | – | rate = 0.4 | 0 |
| Hidden | hidden_3 | 16 | relu | L2 = 0.0001 | 528 |
| Hidden (regularisation) | batch_norm_3 | – | – | – | 64 |
| Hidden (regularisation) | dropout_3 | – | – | rate = 0.4 | 0 |
| Output | churn_probability | 1 | sigmoid | – | 17 |

## Test-set performance (1,409 unseen customers)
| Metric | Value | 95% CI |
|---|---|---|
| ROC-AUC | 0.8082 | 0.7825 – 0.8331 |
| F1 | 0.5855 | 0.5493 – 0.6206 |
| Recall | 0.7647 | 0.7225 – 0.8079 |
| Precision | 0.4743 | 0.4348 – 0.5117 |
| Accuracy | 0.7126 | 0.6891 – 0.7353 |
| PR-AUC | 0.6040 | – |

## Using the model
```python
import joblib, numpy as np, pandas as pd
from tensorflow import keras
model = keras.models.load_model("churn_ann_model.keras")
encoder = joblib.load("encoder.pkl"); scaler = joblib.load("predictive_scaler.pkl")
new = pd.read_csv("new_customers.csv")   # same 9 columns as Dataset_ATS_v2.csv (no Churn)
X = np.column_stack([encoder.transform(new[['gender', 'Dependents', 'PhoneService', 'MultipleLines', 'InternetService', 'Contract']]),
                     scaler.transform(new[['tenure', 'MonthlyCharges']]), new[["SeniorCitizen"]]]).astype("float32")
prob = model.predict(X).ravel(); churn_flag = prob >= 0.469
```

## Files
- `churn_ann_model.keras` – trained model; `encoder.pkl`, `predictive_scaler.pkl` – preprocessing
- `ann_architecture.csv/.json` – architecture specification; `model_config_and_metrics.json` – settings and metrics
- `test_predictions.csv`, `customer_risk_scores.csv` – predictions and risk tiers
- `churn_factors.csv`, `segment_profiles.csv`, `segment_risk_profile.csv`, `lift_table.csv`
- `retention_recommendations.csv`, `limitations_and_solutions.csv`, `key_findings.txt`
- `figures/` – all charts used in the report and video
