# Student Dropout Prediction

Predicts whether a university student will graduate, drop out or stay enrolled, using 3,539 labelled records. University team project.

## What the notebook covers

- Data analysis, cleaning, encoding and 7 engineered features
- Feature selection with a genetic algorithm
- Tuning and comparing KNN, Decision Tree and a neural network (MLP)

## Results

| Model | Held-out test accuracy |
| --- | --- |
| KNN | 75.9% |
| MLP | 76.5% |
| Decision Tree (final model) | 77.0% |

The final model scored 74.5% on the Kaggle public leaderboard. Always answering "Graduate" would score 49.9%. A simple shallow tree on the raw data reaches 74.3% in cross-validation, against 75.0% for the full pipeline, so the extra steps add a small gain.

## Run

Put `train.csv` and `test.csv` next to the notebook, install the requirements and run all cells. The data files are not included.
