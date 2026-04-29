# Machine Learning for Urban Air Pollution Source Analysis

## Overview
This project applies machine learning to estimate local and regional contributions to sulphate concentrations in urban air pollution data.

The model is trained on filtered local pollution events using chemical and meteorological predictors.

## Key Features
- Feature engineering, including wind direction transformation (sin/cos)
- Filtering of local pollution events based on atmospheric conditions
- Support Vector Regression (SVR) model
- Hyperparameter optimisation using GridSearchCV
- Comparison with XGBoost model
- Validation on unseen pollution events

## Results

The model demonstrates strong predictive performance in estimating sulphate concentrations from chemical and meteorological variables.

### Predicted vs Measured Sulphate
![Predicted vs Measured](results/predicted_vs_measured.png)

- Test R²: ~0.79  
- Strong agreement with observed values, particularly at low to moderate concentrations  
- Regression slope < 1 indicates underprediction at higher concentrations  

---

### Time Series Comparison
![Time Series](results/time_series.png)

- Model captures overall temporal trends and background variation  
- Performs well during typical conditions  
- Underpredicts peak pollution events, suggesting limitations in capturing extreme or regional contributions  

---

### Key Insight

The model is effective at identifying **locally driven sulphate behaviour**, but larger pollution events are likely influenced by **regional transport and secondary formation processes**, which are more difficult to capture using local predictors alone.

## Tools
Python, pandas, scikit-learn, matplotlib, XGBoost

## Acknowledgements
Methodology informed by:
Lei et al. (2025), ACS ES&T Air  
https://doi.org/10.1021/acsestair.4c00331  

All code implemented independently.

## Notes
Due to data confidentiality, raw datasets are not included. This repository contains code and representative figures only.
