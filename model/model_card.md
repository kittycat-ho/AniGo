# Model Card: AniGo Crowd Prediction Model

## 1. Model Overview

- **Model Name:** AniGo Survey-Based Crowd Prediction Model
- **Model Type:** Bayesian aggregation model based on hierarchical shrinkage estimation
- **Version:** 2026-12-06
- **Primary Task:** Estimate visitor congestion levels for individual zoo zones.
- **Deployment:** Integrated into the AniGo web application.

The model estimates expected crowd levels across seven zoo zones using visitor survey data and contextual factors. It is designed to support crowd-aware route recommendations by estimating congestion at different visiting times.

## 2. Intended Use

The model is intended to:

- Estimate crowd levels for seven zoo zones.
- Reflect differences in visitor patterns by day type, season, and time of day.
- Adjust predictions based on weather conditions, particularly extreme heat or cold.
- Support route recommendations by identifying zones that may be crowded at visitors' expected arrival times.

The model is designed for a prototype demonstration and should not be treated as a validated operational forecasting system for the actual zoo.

## 3. Training Data

- **Primary Dataset:** Second visitor survey.
- **Number of Respondents:** 155.
- **Survey Date:** December 6, 2026.
- **Data Source:** Anonymized visitor preference and congestion survey conducted by the project team.

The survey collected information about visiting frequency, companion type, preferred visiting days and seasons, expected arrival time, stay duration, preferred zoo zones, and responses to crowded conditions and unfavorable weather.

The first survey round, which collected 151 responses, was not used to develop the final model because it contained insufficient information about visiting conditions.

## 4. Input Features

The model uses the following contextual factors:

- **Day Type:** Regular weekdays, vacation weekdays, Saturdays, Sundays, and public holidays.
- **Season:** Spring, summer, autumn, and winter.
- **Time of Day:** Hourly visitor patterns.
- **Zoo Zone:** Zone-specific visitor preference and congestion factors.
- **Weather:** Adjustments for extremely hot or cold conditions.

The seven modeled zones are Predator Village, Marine Animal World, Tropical Animal House, Herbivore Village, Monkey Village, Little Animal Village, and Waterbird Aviary.

## 5. Prediction Method

The model combines day-type multipliers, seasonal multipliers, hourly patterns, and zone-specific factors to estimate expected congestion.

The resulting congestion index is converted into a normalized score ranging from 0 to 1.

The deployed system follows a three-level prediction priority:

1. Historical visitor records are used when sufficient data are available.
2. Survey-based predictions are used when historical records are unavailable.
3. A default mathematical formula is applied as a fallback.

As additional sensor records become available, the system can increasingly rely on observed visitor conditions rather than survey-based estimates.

## 6. Evaluation

The model was evaluated against a non-ML baseline using locked test sets.

| Evaluation Task | Bayesian Model | Non-ML Baseline |
|---|---:|---:|
| Visit-time Top-1 Accuracy (n = 13 respondents) | 0.171 | 0.171 |
| Preferred-zone Top-3 Hit Rate (n = 20 respondents) | 0.662 | 0.690 |

For the preferred-zone task, the difference between the model and baseline was -0.028, with a 95% confidence interval of -0.111 to 0.000.

The results did not demonstrate a statistically significant improvement over the non-ML baseline.

An additional comparison of 117 sensor measurements with survey-based crowd predictions produced:

- **Mean Absolute Error (MAE):** 0.2440
- **Root Mean Square Error (RMSE):** 0.2673
- **Crowd Classification Agreement:** 56.41%

This additional evaluation represents the survey-based prediction component and does not measure the complete sensor-integrated system.

## 7. Limitations

- The final survey-based model was developed using 155 respondents.
- The locked test sets were relatively small.
- Survey responses may not fully represent actual visitor behavior.
- Long-term sensor data across different seasons and visiting conditions were unavailable.
- The additional sensor-based evaluation showed limited performance in identifying medium and high congestion.
- The model has not been validated through long-term deployment with actual zoo visitors.

## 8. Ethical Considerations

The model uses anonymized survey information and zone-level sensor measurements. The prediction process does not require facial recognition or personal identification.

Predictions should be interpreted as estimates rather than guaranteed crowd conditions. The system should provide alternative routes without unnecessarily restricting visitors' choices.

## 9. Future Improvements

Future development should focus on:

- Collecting longer-term sensor data across different seasons and day types.
- Improving the accuracy of medium- and high-congestion predictions.
- Validating prediction thresholds using actual visitor counts.
- Evaluating the complete sensor-integrated system under real zoo conditions.
- Updating model parameters as additional reliable observations become available.

## 10. Files and Implementation

- **Prediction Implementation:** `anigo_crowd_prediction.js`
- **Model Parameters:** Built-in survey-derived parameters dated December 6, 2026.
- **Evaluation Results:** See Section 5 of the final group report.
