# EV Charging Session Energy Prediction Using Machine Learning

## 1. Project Overview

This project uses Machine Learning to predict the energy consumed by an individual Electric Vehicle (EV) charging session.

The model predicts `kWhDelivered` using information available when a charging session begins, such as requested energy, available charging time, charging station, parking space, and connection time.

The objective is to support better understanding and estimation of EV charging energy consumption.

**Problem Type:** Supervised Machine Learning – Regression

**Selected Model:** Random Forest Regressor

## 2. Problem Statement

Electric vehicle charging sessions have different energy requirements depending on user preferences, charging duration, and charging location.

Accurately estimating the energy required for an individual charging session can help charging infrastructure operators understand charging patterns and plan resources more effectively.

This project develops a regression model to estimate the energy delivered during an EV charging session.

## 3. Dataset

**Dataset:** ACN-Data – Caltech Charging Sessions

- Total records: 3,220
- Location: Caltech charging site
- Charging stations: 45
- Target variable: `kWhDelivered`

Source: https://ev.caltech.edu/dataset

The dataset contains charging session timestamps, station information, user-requested charging details, and actual energy delivered.

## 4. Data Preprocessing

The following preprocessing steps were performed:

1. Extracted relevant information from the nested `userInputs` column.
2. Converted connection timestamps into datetime format.
3. Extracted temporal features such as hour, day of the week, month, and day of the month.
4. Handled missing numerical values using median imputation.
5. Handled missing categorical values using most-frequent imputation.
6. Applied One-Hot Encoding to categorical features.
7. Used a chronological train-validation-test split to simulate predictions on future sessions.

Missing `doneChargingTime` values were retained because removing these records could discard valid high-energy charging sessions.

## 5. Selected Features

### Numerical Features
- `kWhRequested`
- `WhPerMile`
- `milesRequested`
- `minutesAvailable`
- `hour`
- `day_of_week`
- `month`
- `day_of_month`

### Categorical Features
- `stationID`
- `spaceID`

Total selected features: 10.

## 6. Model Selection

The following regression algorithms were evaluated:

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- Extra Trees Regressor
- Gradient Boosting Regressor

Random Forest performed best on the validation split among the evaluated models.

Feature ablation showed that removing `clusterID`, `paymentRequired`, and `is_weekend` had almost no effect on predictive performance.

### Final Model Configuration

- Algorithm: Random Forest Regressor
- Number of trees: 700
- Maximum features: 1.0
- Minimum samples per leaf: 3
- Random state: 42
- Sample weighting: Higher weights for sessions delivering 20–40 kWh and 40+ kWh.

Sample weights were used to improve predictions for higher-energy sessions.

## 7. Model Evaluation

The final compact model achieved the following results:

| Metric | Result |
|---|---:|
| MAE | 4.9905 kWh |
| RMSE | 8.5744 kWh |
| R² Score | 0.6031 |

### Interpretation

- MAE: The average absolute prediction error is approximately 4.99 kWh.
- RMSE: Larger prediction errors have a greater influence on this metric.
- R²: The model explains approximately 60.3% of the variance in the evaluated test data.

These results indicate that the model learns useful relationships between charging-session characteristics and energy consumption.

## 8. Key Findings

- Requested energy is an important predictor of delivered energy.
- Charging station and parking-space information contribute useful predictive information.
- Available charging time can influence delivered energy.
- Higher-energy sessions are more difficult to predict accurately.
- Removing three low-contribution features reduced model complexity without meaningful performance loss.

## 9. Limitations

- The dataset represents one charging site, so performance at other locations is not established.
- The model may perform less reliably for previously unseen stations or parking spaces.
- High-energy sessions still have relatively large prediction errors.
- Requested energy does not necessarily equal actual delivered energy.
- The test data was examined during model development; therefore, the reported test results are not an untouched independent final evaluation.
- The project predicts session-level energy in kWh, not real-time station power demand in kW.

## 10. Future Scope

- Evaluate the model on charging data from additional locations.
- Improve predictions for high-energy charging sessions.
- Explore gradient boosting algorithms such as XGBoost and LightGBM.
- Develop a user interface for entering charging-session details and obtaining predictions.
- Investigate real-time station-level power forecasting using continuous charging power data.

## 11. Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 12. Conclusion

This project demonstrates how machine learning can estimate energy consumption for individual EV charging sessions using historical charging data.

The Random Forest model achieved an MAE of approximately 4.99 kWh and an R² score of 0.6031. Feature selection reduced the model from 13 to 10 features while maintaining nearly identical performance.

The project provides a foundation for further research into EV charging behaviour and energy estimation.