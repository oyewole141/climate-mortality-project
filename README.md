# Climate-Sensitive Mortality Prediction

A group project by DSA 2.0 learners (Digital SkillUp Africa, Data Science and ML).

## The problem
Each row is a death record from Uganda, with the person's age, gender, zone (Rural or Peri-urban), date of death, weather measurements (temperature, precipitation) and location.
The goal is to predict `is_climate_sensitive` (1 = the death is climate-sensitive, 0 = not).

This is a **binary classification** problem. We use **only `Train_1.csv`**. `Test.csv` is not used in this project.

## Important rules for this project
- **Use only `Train_1.csv`.** Do not use `Test.csv`.
- **One shared split for everyone:** hold out 20% of `Train_1.csv` with `train_test_split(test_size=0.20, stratify=y, random_state=42)`. Use the other 80% for cross-validation and tuning. Touch the 20% only once, for the final score.
- Report more than accuracy: confusion matrix, precision, recall, F1 and ROC-AUC. About 65% of rows are class 1, so "always predict 1" already gets about 65% accuracy.
- Decide how to use `location` (drop it, group it, or use coordinates) and write your choice in your notebook.
## Team
Maintained by the group lead. Questions go in the group chat or in the Issue you are working on.
