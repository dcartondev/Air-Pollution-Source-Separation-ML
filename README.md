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
- Test R²: ~0.79
- Strong performance for low concentration periods
- Underprediction observed for high pollution events

## Tools
Python, pandas, scikit-learn, matplotlib, XGBoost

## Acknowledgements
Methodology informed by:
Lei et al. (2025), ACS ES&T Air  
https://doi.org/10.1021/acsestair.4c00331  

All code implemented independently.

## Notes
Due to data confidentiality, raw datasets are not included. This repository contains code and representative figures only.
