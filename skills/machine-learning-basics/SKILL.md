---
name: machine-learning-basics
description: Build and evaluate a first machine learning model with clean data splits and honest metrics.
---

# Machine Learning Basics

## When to use

- Framing a prediction problem (classification or regression) for the first time.
- Preparing features and splitting data without leakage.
- Training a baseline model with scikit-learn.
- Choosing metrics that match the real cost of errors.
- Deciding whether a model is good enough to ship or iterate on.

## Workflow

1. Define the prediction target, the moment of prediction, and what data is legitimately available at that moment.
2. Start with a dumb baseline (majority class, mean value, last value) and record its score — your model must beat it clearly.
3. Split data into train/test before any fitting; use time-based splits for time-ordered data and stratify for imbalanced classes.
4. Build preprocessing inside a `Pipeline` (imputation, scaling, one-hot encoding) so it is fitted only on training data.
5. Train a simple, interpretable model first (logistic regression, decision tree, random forest) before reaching for complex ones.
6. Evaluate with metrics matching the problem: precision/recall or ROC-AUC for classification, MAE/RMSE for regression — not accuracy alone on imbalanced data.
7. Inspect errors: look at actual misclassified examples and feature importances to find data bugs and leakage.
8. Tune hyperparameters with cross-validation on the training set only; keep the test set for one final honest check.
9. Check performance across important subgroups to catch models that work overall but fail a segment badly.
10. Document data source, features, metrics, and limitations; save the pipeline with `joblib` and version it with the code.

```python
import pandas as pd
from sklearn.compose import ColumnTransformer
from sklearn.ensemble import RandomForestClassifier
from sklearn.impute import SimpleImputer
from sklearn.metrics import classification_report
from sklearn.model_selection import train_test_split
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import OneHotEncoder, StandardScaler

df = pd.read_csv("data/customers.csv")
X = df.drop(columns=["churned"])
y = df["churned"]

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42, stratify=y,
)

numeric = X.select_dtypes(include="number").columns
categorical = X.select_dtypes(exclude="number").columns

preprocess = ColumnTransformer([
    ("num", Pipeline([("impute", SimpleImputer(strategy="median")),
                      ("scale", StandardScaler())]), numeric),
    ("cat", Pipeline([("impute", SimpleImputer(strategy="most_frequent")),
                      ("onehot", OneHotEncoder(handle_unknown="ignore"))]),
     categorical),
])

model = Pipeline([
    ("prep", preprocess),
    ("clf", RandomForestClassifier(n_estimators=300, random_state=42)),
])
model.fit(X_train, y_train)
print(classification_report(y_test, model.predict(X_test)))
```

## Quality checks

- [ ] Test set was never used for fitting, preprocessing, or tuning.
- [ ] Model beats a simple baseline by a meaningful margin.
- [ ] Metrics match the cost of false positives vs false negatives.
- [ ] No feature leaks future or target information.
- [ ] Errors were inspected manually, not just aggregated.
- [ ] Data, code, and model version are recorded together.

## Pitfalls

- Data leakage: features that would not exist at prediction time inflating scores.
- Fitting scalers or imputers on the full dataset before splitting.
- Reporting accuracy on a 99/1 imbalanced problem.
- Tuning on the test set until it stops being an honest estimate.
- Jumping to deep learning when a simple model and better features would win.
- Shipping without monitoring; real data drifts and models decay.
