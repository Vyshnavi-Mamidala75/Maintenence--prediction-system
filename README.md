# AI-Based Predictive Maintenance System for Industrial Machines

Predicts machine failures from sensor readings and shows the results in a Power BI dashboard.

## Tools
- KNIME Analytics Platform: preprocessing and Random Forest model
- Power BI: dashboard (Overview, Alerts, Causes)

## Dataset
AI4I 2020 Predictive Maintenance Dataset, UCI Machine Learning Repository (CC BY 4.0).
It is synthetic data with 10,000 records.
https://doi.org/10.24432/C5HS5C

## Workflow
CSV Reader → Missing Value → Column Filter → Number to String → Table Partitioner → Random Forest Learner → Random Forest Predictor → Scorer and CSV Writer

## Results (2,000 test records, 68 failures)
| Metric | Value |
|---|---|
| Accuracy | 98.6% |
| Recall (failures) | 67.6% |
| Precision (failures) | 88.5% |

The model misses about 1 in 3 failures.

## Risk levels
Based on predicted failure probability: High (0.7 or more), Medium (0.3 or more), Low (below 0.3).
