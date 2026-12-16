# Non-ML Baseline: Rule and Evaluation

## 1. Purpose

The non-ML baseline provides a simple rule-based reference for evaluating AniGo's Bayesian prediction model. It does not use Bayesian estimation or learned preference probabilities. Its purpose is to establish a comparison point and determine whether the more complex model provides an improvement.

## 2. Baseline Rule

### 2.1 Shadow Baseline: Route Decision Rule

The Shadow Baseline uses the visitor's selected zones and priorities as its primary route order.

- Preserve the visitor's selected zone order as the default route.
- Use current sensor readings to identify zones with high congestion.
- Move currently crowded zones later in the recommended route.
- Consider the visitor's available visiting time, walking time, and estimated visiting time.
- Do not use Bayesian preference predictions or survey-based crowd predictions.

This rule provides a simpler alternative to AniGo's model-assisted route recommendation.

### 2.2 Baseline Used for Model Evaluation

For the quantitative comparison in Section 5, the report describes the following simple prediction rules:

- **Visit-time prediction:** Always predict 11:00 a.m. as the visitor's preferred arrival time.
- **Preferred-zone prediction:** Always select the three most popular zones as the predicted preferred zones.

These fixed predictions serve as the non-ML reference for the reported Top-1 and Top-3 evaluation metrics.

**Implementation note:** The route-based Shadow Baseline and the fixed prediction rules above are described separately because the available report does not establish that they are the same implementation. The final repository should identify which implementation produced the reported evaluation results.

## 3. Evaluation Protocol

The Bayesian model and the non-ML baseline were evaluated using the same locked test sets and the same evaluation metrics.

- **Visit-time evaluation:** Top-1 accuracy, measured against the preferred arrival time.
- **Preferred-zone evaluation:** Top-3 hit rate, measuring whether the visitor's preferred zones appeared among the three predicted zones.
- **Test-set size:** 13 respondents for visit-time evaluation and 20 respondents for preferred-zone evaluation.
- **Statistical analysis:** Respondent-level bootstrap with 10,000 resamples.
- **Confidence level:** 95%.

## 4. Evaluation Results

| Evaluation metric | Bayesian model | Non-ML baseline | Test size |
|---|---:|---:|---:|
| Visit-time Top-1 accuracy | 0.171 | 0.171 | 13 respondents |
| Preferred-zone Top-3 hit rate | 0.662 | 0.690 | 20 respondents |

### 4.1 Visit-Time Prediction

Both the Bayesian model and the non-ML baseline achieved a Top-1 accuracy of 0.171.

There was no observed improvement over the fixed 11:00 a.m. prediction rule.

### 4.2 Preferred-Zone Prediction

The Bayesian model achieved a Top-3 hit rate of 0.662, while the non-ML baseline achieved 0.690.

The model's performance was 0.028 lower than the baseline. The 95% confidence interval for the difference (Bayesian model minus baseline) was [-0.111, 0.000].

The results do not demonstrate that the Bayesian model outperformed the non-ML baseline.

## 5. Interpretation and Limitations

The evaluation indicates that the Bayesian model did not improve prediction accuracy over the simple non-ML baseline in the current test sets.

Several limitations should be considered:

- The test sets were small, containing 13 respondents for visit-time evaluation and 20 respondents for preferred-zone evaluation.
- The survey data represents stated visitor preferences rather than actual visitor behavior or measured visitor counts.
- The fixed baseline rules are simple and may perform reasonably well when popular zones or common arrival times dominate the survey responses.
- The results do not establish the performance of the complete live route recommendation system.

Therefore, the Bayesian model should not be described as more accurate than the non-ML baseline based on the current evaluation.

## 6. Future Improvements

Future evaluation should use a larger test set and additional real-world visitor and sensor observations. The team should also evaluate the complete route recommendation process, including visitor preferences, current congestion, animal activity, and walking distance, rather than relying only on isolated prediction metrics.

