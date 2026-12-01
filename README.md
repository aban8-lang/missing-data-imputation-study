# Missing-Data Imputation and Machine-Learning Performance

A reproducible experimental study comparing mean, median, and KNN imputation on the scikit-learn Diabetes dataset using a Random Forest regressor.

## Research question
How do mean, median, and KNN imputation affect Random Forest prediction performance when 10%, 20%, and 30% of feature values are randomly made missing?

## Methods
- Dataset: `sklearn.datasets.load_diabetes`
- Missingness: random cell masking in feature columns (MCAR-style simulation)
- Imputers: mean, median, KNN (5 neighbours)
- Model: RandomForestRegressor (200 trees)
- Evaluation: MAE, RMSE, R²
- Repetitions: 10 train/test splits (random seeds 0–9)
- Leakage control: imputers are fitted on training data only through scikit-learn pipelines

## Files
- `experiment.ipynb`: complete runnable experiment
- `experiment_results.csv`: per-seed metrics
- `research_summary.csv`: means and standard deviations
- `rmse_comparison.png`: RMSE plot
- `mae_comparison.png`: MAE plot
- `research_report.pdf`: concise report of the experiment
- `references.md`: technical documentation and dataset reference

## Reproduce
Open `experiment.ipynb` in Google Colab or Jupyter and run all cells. Required packages: numpy, pandas, scikit-learn, matplotlib.

## Important limitations
This is a small educational research study, not evidence that one imputation method is universally best. It uses one dataset, one prediction model, and simulated random missingness. Conclusions should be limited to this setup. The work is not peer-reviewed.

## Dataset
The diabetes dataset is distributed through scikit-learn. See the dataset documentation in `references.md`.

## Author
**Muhammed Aban C.A.**  
SRM University

GitHub: https://github.com/aban8-lang

## Research status and disclosure
This is an AI-assisted, independently reproducible experimental project. The computational experiment and initial report were prepared with AI assistance. The named author should review the methodology, rerun the notebook, verify the outputs, and understand the analysis before submitting or representing the work academically. This repository is not peer-reviewed and is not a journal or conference publication.
