# Sleep Disorder Prediction (DWM Mini Project)

Predicts **No Disorder / Insomnia / Sleep Apnea** from lifestyle and health data using the
[Sleep Health and Lifestyle Dataset](https://www.kaggle.com/datasets/uom190346a/sleep-health-and-lifestyle-dataset) (Kaggle, 374 rows, 12 features).

Features include gender, age, occupation, sleep duration, sleep quality, physical activity,
stress level, BMI category, blood pressure, heart rate and daily steps.

## Models

| Notebook | Model | Notes |
|---|---|---|
| `naive_bayes.ipynb` | Naive Bayes | Written from scratch, with Laplace smoothing |
| `knn.ipynb` | K-Nearest Neighbors (k=5) | Written from scratch, standardized features |
| `random_forest.ipynb` | Random Forest | scikit-learn, 100 trees, used as a benchmark |

Each notebook also has an interactive cell where you enter your own details and get a prediction.

## Results

All models use the same shuffled 80/20 split (299 train / 75 test rows, `random_state=42`).
Precision, recall and F1 are macro-averaged.

| Model | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| Naive Bayes | 89.33% | 88.50% | 90.24% | 89.12% |
| KNN | 89.33% | 88.46% | 89.32% | 88.58% |
| Random Forest | 90.67% | 90.48% | 90.15% | 89.88% |

All three models are within about 1-2% of each other. With only 75 test rows, that is
one or two predictions, so no model is clearly better.

## How to run

1. Install Python 3 and the libraries: `pip install pandas numpy scikit-learn jupyter`
2. Keep `Sleep_transformed.csv` in the same folder as the notebooks.
3. Open a notebook in Jupyter and choose **Run All**.
4. In the last cell, enter values when prompted:
   - Blood pressure as `120/80`
   - Physical activity in minutes per day
   - Height in meters (e.g. `1.70`)

## Lessons learned

- The "None" label in `Sleep Disorder` is read by pandas as a missing value by default.
  This silently dropped every "No Disorder" row and inflated an early KNN score to 93.55%.
  The fix is `pd.read_csv(..., keep_default_na=False)`.
- Feature scaling improved KNN accuracy from about 81% to 89%.
- User input must be encoded exactly like the training data, or predictions become meaningless.

## Limitations

This is a small dataset and an educational project. It is **not a medical tool** and should
not be used for diagnosis or health decisions.

## Team

NMIMS MPSTME, Mumbai: Pratit Dedhia, Gaurangi Maheshwari, Swayam Shah
