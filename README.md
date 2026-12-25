# Smart Employee Retention Advisor

Predicts which employees may leave, explains the risk and
suggests retention actions within a budget.

## Data
999 records from the IBM HR Analytics Attrition dataset (fictional).

## Steps
EDA, preprocessing, model comparison, threshold selection,
confusion matrix, risk scoring, explanation, recommendations,
budget optimization and fairness audit.

## Results
- Selected model: Random Forest (by validation Average Precision)
- Test ROC-AUC: 0.672
- Test Average Precision: 0.301
- Leaver precision: 0.32, recall: 0.52

## Limitations
The model misses about half of the leavers and gives many false alarms.
Costs and benefits are estimates based on assumptions.
