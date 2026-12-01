# Methods and provenance

- Dataset: scikit-learn's built-in Diabetes dataset.
- Experiment executed in the assistant's Python environment on 2 December 2026.
- Ten independent train/test splits, seeds 0–9.
- 20% test fraction.
- Randomly masked feature cells at 10%, 20%, and 30%.
- Mean, median, and KNN (5 neighbours) imputation.
- RandomForestRegressor with 200 trees.
- Metrics: MAE, RMSE, R².
- Imputers are fitted on training data only using scikit-learn pipelines.

This is an assistant-assisted draft research artifact. The user must review, understand, verify, and take responsibility for the work before representing it as their own research. It has not been peer-reviewed or accepted by a journal/conference.
