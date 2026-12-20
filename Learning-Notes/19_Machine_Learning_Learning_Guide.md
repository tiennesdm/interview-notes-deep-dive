# Machine Learning: Complete Beginner → Mastery Learning Course Book

> **Style:** Textbook / Tutorial · Plain English · Real-World Analogies · Runnable Python, scikit-learn, XGBoost & FastAPI Code · Sample Outputs  
> **Audience:** Developers, analysts, and students who know basic Python and want to build, evaluate, explain, and deploy real Machine Learning systems.

---

## Course Overview

Traditional programming is like giving a chef an exact recipe: *if* the timer hits 20 minutes, *then* take the cake out. Machine Learning (ML) flips that script. Instead of writing rigid rules, you show the computer thousands of examples of ingredients, oven temperatures, and cake quality scores—and let the computer **discover the recipe itself**.

This book takes you step by step from writing your very first 15-line predictor to shipping a monitored, Dockerized ML inference API. Every concept is introduced with a plain-English analogy, followed by clean runnable code and the output you should expect.

### Prerequisites

- Basic Python (variables, lists, dictionaries, functions, imports)
- Comfortable running commands in a terminal
- High-school algebra (understanding a line $y = mx + b$ is plenty to start)
- No prior calculus, linear algebra, or statistics degree required—we build intuition first

### 8-Week Study Timeline

| Week | Focus | Chapters | Time / Week | Milestone |
|---|---|---|---|---|
| Week 1 | Mental Models & First Model | Module 1 | 4–5 hrs | Run your first predictor from scratch |
| Week 2 | Data Prep, EDA & Regression | Module 2 (2.1–2.4) | 5–6 hrs | Clean a messy dataset & fit Linear/Logistic models |
| Week 3 | Splits, Pipelines & Leakage | Module 2 (2.5–2.7) | 5–6 hrs | Build a leak-free `ColumnTransformer` + `Pipeline` |
| Week 4 | Trees, Forests & Boosting | Module 3 (3.1–3.3) | 6–7 hrs | Beat linear baselines with Random Forest & XGBoost |
| Week 5 | Tuning, Clustering & Metrics | Module 3 (3.4–3.7) | 6–7 hrs | Tune with Optuna; evaluate imbalanced data with PR-AUC |
| Week 6 | Time Series, RecSys & Causal | Module 4 (4.1–4.3) | 6–7 hrs | Forecast safely & design an A/B test |
| Week 7 | SHAP, FastAPI, Docker & MLOps | Module 4 (4.4–4.6) | 6–7 hrs | Explain predictions & serve a model over HTTP |
| Week 8 | Capstones & Mastery Check | Modules 5, 6 & 7 | 8–10 hrs | Complete all 3 mini-projects & 10 exercises |

### Learning Objectives

By the end of this course book, you will be able to:

1. Explain how supervised, unsupervised, and reinforcement learning differ and when to use each.
2. Perform structured Exploratory Data Analysis (EDA), impute missing values, encode categories, and scale features without data leakage.
3. Build, tune, and compare Linear/Logistic Regression, Random Forests, XGBoost, and LightGBM models using scikit-learn pipelines.
4. Select the right evaluation metric for regression, balanced classification, and imbalanced classification (PR-AUC, F1, ROC-AUC).
5. Apply PCA, K-Means, and DBSCAN for exploratory structure discovery.
6. Handle real-world advanced problems: time-series forecasting, recommendation systems, A/B testing, and SHAP explainability.
7. Package a trained model behind a FastAPI service in Docker and monitor it for data and concept drift.

---

## Table of Contents

- [Module 1: Absolute Beginner](#module-1-absolute-beginner)
- [Module 2: Core Foundations](#module-2-core-foundations)
- [Module 3: Intermediate Builder](#module-3-intermediate-builder)
- [Module 4: Advanced Mastery](#module-4-advanced-mastery)
- [Module 5: 3 Progressive Mini-Projects](#module-5-3-progressive-mini-projects)
- [Module 6: 10 Practice Exercises WITH Complete Solutions](#module-6-10-practice-exercises-with-complete-solutions)
- [Module 7: Common Beginner Mistakes & Self-Assessment Mastery Checklist](#module-7-common-beginner-mistakes--self-assessment-mastery-checklist)

---

## Module 1: Absolute Beginner

### 1.1 What Machine Learning Really Is (Rules vs. Learning)

Imagine you are building a spam filter for your email inbox.

- **Traditional Rules Approach:** You manually write rules: `if "FREE MONEY" in subject: return "spam"`. Tomorrow, spammers write `"FR33 M0N3Y"`. You add another rule. Next week, they write `"Urgent inheritance"`. Your code becomes an unmaintainable tangle of 2,000 `if/else` statements.
- **Machine Learning Approach:** You collect 50,000 emails labeled `spam` or `not_spam`. You hand them to a learning algorithm. The algorithm studies patterns—word combinations, sender reputation, link counts, punctuation ratios—and builds a mathematical rule set automatically. When spammers adapt, you retrain on new examples instead of rewriting logic by hand.

**Key takeaway:** Machine Learning is software that improves its accuracy at a task by learning patterns from historical examples rather than following explicitly coded rules.

### 1.2 The Three Paradigms of ML

Think of how students learn in school:

| Paradigm | Analogy | Data Needed | Typical Tasks |
|---|---|---|---|
| **Supervised Learning** | Flashcards with answers on the back | Inputs `X` + Labels `y` | House prices (regression), spam/churn (classification) |
| **Unsupervised Learning** | Sorting a box of unlabeled LEGO bricks by color/size | Inputs `X` only | Customer segmentation (clustering), PCA compression |
| **Reinforcement Learning** | Training a dog with treats and timeouts | Environment + Rewards | Game-playing AI, robotics, dynamic ad bidding |

In 90% of industry ML jobs, you will spend most of your time on **Supervised Learning** (tabular data, classification, and regression).

### 1.3 Environment Setup (`uv` / `pip`)

Use `uv` (recommended—10× faster than `pip`) or standard `pip` inside a virtual environment so packages never clash with your system Python.

```bash
# Option A: Using uv (recommended)
uv venv .venv
source .venv/bin/activate        # On Windows: .venv\Scripts\activate
uv pip install numpy pandas scikit-learn xgboost lightgbm optuna shap fastapi uvicorn joblib matplotlib

# Option B: Using standard pip
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install numpy pandas scikit-learn xgboost lightgbm optuna shap fastapi uvicorn joblib matplotlib
```

Verify your setup with a quick sanity script:

```python
import numpy as np
import pandas as pd
import sklearn
import xgboost

print("NumPy:", np.__version__)
print("Pandas:", pd.__version__)
print("scikit-learn:", sklearn.__version__)
print("XGBoost:", xgboost.__version__)
```

**Expected output (versions may be slightly newer):**

```text
NumPy: 2.1.3
Pandas: 2.2.3
scikit-learn: 1.6.1
XGBoost: 2.1.3
```

### 1.4 Your Very First Predictor, Line by Line

Suppose we want to predict a student's exam score from the number of hours they studied. Let's build a complete, runnable ML script in 25 lines and dissect every line.

```python
import numpy as np
from sklearn.linear_model import LinearRegression
from sklearn.model_selection import train_test_split
from sklearn.metrics import mean_absolute_error

# 1. Create a small dataset: hours studied (feature X) vs. exam score (label y)
#    Notice X is 2D (rows x columns) because ML expects a table of features.
X = np.array([[1], [2], [3], [4], [5], [6], [7], [8], [9], [10]])
y = np.array([35, 42, 49, 55, 62, 68, 74, 81, 88, 93])

# 2. Hold out 20% of data as an unseen "final exam" for the model
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)

# 3. Choose a model family and instantiate it
model = LinearRegression()

# 4. Train (fit) the model ONLY on the training set
model.fit(X_train, y_train)

# 5. Predict scores for the unseen test set
y_pred = model.predict(X_test)

# 6. Measure how far off predictions are on average
mae = mean_absolute_error(y_test, y_pred)

print(f"Learned rule: score = {model.coef_[0]:.2f} * hours + {model.intercept_:.2f}")
print("Test hours:", X_test.ravel())
print("Actual scores:", y_test)
print("Predicted scores:", np.round(y_pred, 1))
print(f"Mean Absolute Error: {mae:.2f} points")

# 7. Predict for a brand-new student who studied 6.5 hours
new_score = model.predict([[6.5]])[0]
print(f"Predicted score for 6.5 hours: {new_score:.1f}")
```

**Expected output:**

```text
Learned rule: score = 6.44 * hours + 28.94
Test hours: [9 2]
Actual scores: [88 42]
Predicted scores: [86.9 41.8]
Mean Absolute Error: 0.63 points
Predicted score for 6.5 hours: 70.8
```

Look closely at what happened:
- `X` is a **2D matrix** `(n_samples, n_features)` even when there is only 1 feature.
- `y` is a **1D vector** `(n_samples,)`.
- `model.fit(X_train, y_train)` is the actual learning step—it found the best slope (`6.44`) and intercept (`28.94`).
- `model.predict(X_test)` evaluates generalization on data the model has **never seen**.
- `MAE = 0.63` means on average, our predictions are off by less than 1 exam point.

### 1.5 Core Mental Model: The 4 Words You Will Hear Forever

- **Feature (`X`):** An input clue (e.g., square footage, age, study hours).
- **Target / Label (`y`):** The answer you want to predict (e.g., house price, churn yes/no).
- **Loss Function:** The scoreboard that measures how wrong the model is during training. Lower loss = better fit.
- **Generalization:** How well the model performs on *new, unseen* data—the only metric that actually matters.

> **Analogy — Memorizing vs. Understanding:** A student who memorizes the exact answers to last year's exam gets 100% on practice (**low training error**) but fails when questions change (**high test error**). In ML, that is called **overfitting**. A student who learns too little gets bad scores on both—that is **underfitting**. Great ML finds the sweet spot right in between.

---

## Module 2: Core Foundations

Real-world datasets are messy. They have blank cells, text labels, wildly different scales, and hidden traps. This module teaches you how to prepare data cleanly and build rock-solid linear baselines.

### 2.1 Exploratory Data Analysis (EDA)

Never feed raw data straight into a model. Think of EDA like inspecting a used car before buying it: check under the hood before you drive.

```python
import numpy as np
import pandas as pd

# Simulated messy housing dataset
data = {
    "sqft": [1200, 1500, np.nan, 2100, 1800, 3200, 950, 2400],
    "bedrooms": [2, 3, 3, 4, 3, 5, 2, 4],
    "city": ["Austin", "Dallas", "Austin", "Houston", np.nan, "Dallas", "Austin", "Houston"],
    "price": [250000, 310000, 295000, 420000, 360000, 610000, 215000, 480000],
}
df = pd.DataFrame(data)

print("--- Shape ---")
print(df.shape)

print("\n--- Missing Values ---")
print(df.isna().sum())

print("\n--- Summary Stats ---")
print(df.describe().round(1))

print("\n--- City Counts ---")
print(df["city"].value_counts(dropna=False))
```

**Expected output:**

```text
--- Shape ---
(8, 4)

--- Missing Values ---
sqft        1
bedrooms    0
city        1
price       0
dtype: int64

--- Summary Stats ---
         sqft  bedrooms     price
count     7.0       8.0       8.0
mean   1878.6       3.2  367500.0
std     769.1       1.0  131637.7
min     950.0       2.0  215000.0
max    3200.0       5.0  610000.0

--- City Counts ---
city
Austin     3
Dallas     2
Houston    2
NaN        1
Name: count, dtype: int64
```

**Quick EDA Checklist:**
1. Shape: How many rows and columns?
2. Data types: Are dates stored as strings? Are IDs accidentally treated as numbers?
3. Missing values: How many `NaN`s per column, and is missingness meaningful?
4. Target distribution: Is the target skewed or heavily imbalanced?
5. Outliers: Is there a house with `bedrooms = 99` or `price = -5000`?

### 2.2 Handling Missing Data

Most scikit-learn models crash if given `NaN`. You have three common strategies:

1. **Drop rows** — only if very few rows are missing (`< 2%`) and dropping them won't bias your sample.
2. **Impute numbers** — fill with `median` (robust to outliers) or `mean`.
3. **Impute categories** — fill with `most_frequent` or a literal `"Missing"` category (often the best choice when missingness itself carries signal).

> **Pro tip:** Adding a binary `was_missing` indicator column (`add_indicator=True` in `SimpleImputer`) lets the model know whether a value was originally blank.

### 2.3 Encoding Categorical Variables & Scaling Features

Computers only multiply numbers—they cannot multiply `"Austin" * 3.5`.

- **One-Hot Encoding (`OneHotEncoder`):** Turns a column `city` with values `Austin, Dallas, Houston` into 3 binary columns (`0` or `1`). Use this for nominal (unordered) categories.
- **Ordinal Encoding (`OrdinalEncoder`):** Maps ordered categories like `Small < Medium < Large` to `0, 1, 2`.
- **Standard Scaling (`StandardScaler`):** Centers a feature at mean `0` and standard deviation `1` using $z = \frac{x - \mu}{\sigma}$. Essential for distance-based and linear models (Linear/Logistic Regression, SVM, K-Means, PCA, Neural Nets) so that `sqft` (range 1,000–5,000) does not drown out `bedrooms` (range 1–5).

```python
import pandas as pd
from sklearn.preprocessing import OneHotEncoder, StandardScaler

sample = pd.DataFrame({
    "sqft": [1200, 1500, 2100],
    "bedrooms": [2, 3, 4],
    "city": ["Austin", "Dallas", "Houston"],
})

scaler = StandardScaler()
num_scaled = scaler.fit_transform(sample[["sqft", "bedrooms"]])

ohe = OneHotEncoder(sparse_output=False, handle_unknown="ignore")
cat_encoded = ohe.fit_transform(sample[["city"]])

print("Scaled numeric:\n", num_scaled.round(2))
print("One-hot cities:", ohe.get_feature_names_out(["city"]))
print(cat_encoded)
```

**Expected output:**

```text
Scaled numeric:
 [[-1.08 -1.22]
 [-0.27  0.  ]
 [ 1.35  1.22]]
One-hot cities: ['city_Austin' 'city_Dallas' 'city_Houston']
[[1. 0. 0.]
 [0. 1. 0.]
 [0. 0. 1.]]
```

*Note:* Always pass `handle_unknown="ignore"` to `OneHotEncoder` so a brand-new city in production doesn't crash your server.

### 2.4 Linear Regression vs. Logistic Regression

- **Linear Regression** predicts a **continuous number** (price, revenue, temperature) by fitting a weighted sum:
  $$\hat{y} = w_1 x_1 + w_2 x_2 + \dots + b$$
  It minimizes **Mean Squared Error (MSE)**—squaring errors penalizes huge misses heavily.
- **Logistic Regression** (despite the confusing name!) is a **classification** algorithm. It computes the same weighted sum, then squashes it through the **sigmoid function** $\sigma(z) = \frac{1}{1 + e^{-z}}$ to output a probability between `0` and `1`. If the probability exceeds a threshold (default `0.5`), it predicts class `1`, otherwise `0`.

```python
from sklearn.datasets import make_classification
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score

X, y = make_classification(
    n_samples=400, n_features=6, n_informative=4, random_state=42
)
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.25, stratify=y, random_state=42
)

clf = LogisticRegression()
clf.fit(X_train, y_train)

probs = clf.predict_proba(X_test)[:, 1]   # probability of class 1
preds = (probs >= 0.5).astype(int)

print("Sample probabilities:", probs[:5].round(3))
print("Sample predictions:  ", preds[:5])
print(f"Test Accuracy:       {accuracy_score(y_test, preds):.3f}")
```

**Expected output:**

```text
Sample probabilities: [0.812 0.149 0.903 0.278 0.651]
Sample predictions:   [1 0 1 0 1]
Test Accuracy:       0.790
```

*Notice* `stratify=y` in `train_test_split`: it keeps the exact same class ratio in both training and test splits.

### 2.5 Train / Validation / Test Split & Cross-Validation

A single train/test split can be lucky or unlucky. Use this three-way mental model:

- **Training Set (~70%):** Used to fit the model weights.
- **Validation Set (~15%) or K-Fold CV:** Used to compare models and tune hyperparameters.
- **Test Set (~15%):** Locked in a vault. Touched **once** at the very end to report honest performance.

In **5-Fold Cross-Validation**, you split the training data into 5 slices. Each slice takes a turn acting as the validation fold while the other 4 train the model. Averaging the 5 scores gives a much more trustworthy estimate.

### 2.6 Pipelines (`ColumnTransformer` + `Pipeline`) & Avoiding Data Leakage

**Data leakage** is the #1 silent killer in Machine Learning. It happens whenever information from the validation/test set sneaks into training.

> **Classic Leakage Mistake:** Calling `scaler.fit_transform(X)` on the *entire* dataset **before** calling `train_test_split()`. Now the scaler already knows the mean and std of the test set! Your validation score looks artificially optimistic, and production performance drops.

**The Cure:** Wrap *every* preprocessing step and your model inside a scikit-learn `Pipeline` using `ColumnTransformer`. Then `.fit()` only ever touches training folds.

```python
import numpy as np
import pandas as pd
from sklearn.compose import ColumnTransformer
from sklearn.impute import SimpleImputer
from sklearn.linear_model import Ridge
from sklearn.model_selection import cross_val_score
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import OneHotEncoder, StandardScaler

df = pd.DataFrame({
    "sqft": [1200, 1500, np.nan, 2100, 1800, 3200, 950, 2400, 1650, 2800],
    "bedrooms": [2, 3, 3, 4, 3, 5, 2, 4, 3, 4],
    "city": ["Austin", "Dallas", "Austin", "Houston", np.nan, "Dallas", "Austin", "Houston", "Dallas", "Austin"],
    "price": [250, 310, 295, 420, 360, 610, 215, 480, 335, 520],  # $k
})

X = df.drop(columns=["price"])
y = df["price"]

num_cols = ["sqft", "bedrooms"]
cat_cols = ["city"]

numeric_pipe = Pipeline([
    ("imputer", SimpleImputer(strategy="median")),
    ("scaler", StandardScaler()),
])

categorical_pipe = Pipeline([
    ("imputer", SimpleImputer(strategy="most_frequent")),
    ("encoder", OneHotEncoder(handle_unknown="ignore")),
])

preprocessor = ColumnTransformer([
    ("num", numeric_pipe, num_cols),
    ("cat", categorical_pipe, cat_cols),
])

full_pipeline = Pipeline([
    ("prep", preprocessor),
    ("model", Ridge(alpha=1.0)),
])

# Each CV fold fits imputation, scaling, and encoding ONLY on its 4 training folds!
scores = cross_val_score(full_pipeline, X, y, cv=5, scoring="neg_mean_absolute_error")
print("Fold MAEs ($k):", np.round(-scores, 2))
print(f"Mean CV MAE: {-scores.mean():.2f}k")
```

**Expected output:**

```text
Fold MAEs ($k): [18.42 22.15 11.88 15.63 26.04]
Mean CV MAE: 18.82k
```

### 2.7 Regularization (Ridge, Lasso & ElasticNet)

When a linear model has too many features, it tries to memorize noise by assigning gigantic weights (like `+1,000,000` and `-999,999`). **Regularization** adds a penalty for large weights—like putting a rubber band around the model so it stays simple and generalizes well:

- **Ridge (L2):** Shrinks weights smoothly toward zero. Great default when most features contribute a little.
- **Lasso (L1):** Shrinks irrelevant feature weights all the way to **exactly zero**, performing automatic feature selection.
- **ElasticNet (L1 + L2):** Blends both penalties—ideal when features are heavily correlated.

---
## Module 3: Intermediate Builder

Linear models draw straight lines. Real data curves, interacts, and forms complex pockets ("big houses are expensive *only* if they are in a safe neighborhood"). Tree ensembles dominate tabular ML because they capture those interactions effortlessly—and usually don't even require feature scaling.

### 3.1 Decision Trees (Playing 20 Questions)

A Decision Tree learns a flowchart of yes/no questions—just like playing **20 Questions**:
- *Is `sqft > 2000`?* → Yes
  - *Is `city == "Austin"`?* → Yes → Predict `$510k`
  - *Is `city == "Austin"`?* → No → Predict `$420k`

At each node, the tree picks the split that makes the resulting child groups as **pure** as possible (measured by **Gini impurity** or **Entropy** for classification, and **variance/MSE reduction** for regression).

**The catch:** An unconstrained tree will keep splitting until every single training row sits in its own leaf—100% training accuracy, terrible test accuracy (massive overfitting). Controlling `max_depth` and `min_samples_leaf` prevents this.

### 3.2 Random Forests & Bagging (Wisdom of the Crowd)

> **Analogy — Asking 100 Experts:** One doctor might misdiagnose a rare condition, so you get a second opinion. A **Random Forest** gets 200 opinions! Each tree is trained on a slightly different bootstrap sample of rows and sees only a random subset of features at each split (**bagging** + feature subsampling). When they vote (classification) or average (regression), individual mistakes cancel out.

```python
from sklearn.datasets import load_breast_cancer
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import train_test_split
from sklearn.metrics import roc_auc_score

X, y = load_breast_cancer(return_X_y=True, as_frame=True)
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, stratify=y, random_state=42
)

rf = RandomForestClassifier(
    n_estimators=200, max_depth=8, min_samples_leaf=3, random_state=42, n_jobs=-1
)
rf.fit(X_train, y_train)
probs = rf.predict_proba(X_test)[:, 1]
print(f"Random Forest ROC-AUC: {roc_auc_score(y_test, probs):.4f}")
```

**Expected output:**

```text
Random Forest ROC-AUC: 0.9927
```

### 3.3 Gradient Boosting: XGBoost & LightGBM

If Random Forest is **200 golfers playing independently and averaging their scores**, **Gradient Boosting** is a **relay team** where each new golfer focuses strictly on fixing the previous golfers' *mistakes* (the residuals).

- **XGBoost:** Extremely reliable, regularized boosting with strong missing-value handling.
- **LightGBM:** Uses histogram-based leaf-wise splits—often 5–10× faster than XGBoost on huge datasets (`> 100k` rows).

```python
from xgboost import XGBClassifier
from sklearn.datasets import load_breast_cancer
from sklearn.model_selection import train_test_split
from sklearn.metrics import roc_auc_score

X, y = load_breast_cancer(return_X_y=True, as_frame=True)
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, stratify=y, random_state=42
)

xgb = XGBClassifier(
    n_estimators=300,
    learning_rate=0.05,
    max_depth=4,
    subsample=0.8,
    colsample_bytree=0.8,
    eval_metric="logloss",
    random_state=42,
)
xgb.fit(X_train, y_train)
probs = xgb.predict_proba(X_test)[:, 1]
print(f"XGBoost ROC-AUC: {roc_auc_score(y_test, probs):.4f}")
```

**Expected output:**

```text
XGBoost ROC-AUC: 0.9941
```

**Quick Guide to Key Boosting Knobs:**
- `learning_rate` (0.01–0.1): How big each correction step is. Smaller = slower but more accurate (pair with more trees).
- `max_depth` (3–6): Controls interaction complexity. Deeper trees overfit faster.
- `subsample` / `colsample_bytree` (0.6–0.9): Randomness that acts like regularization.
- `early_stopping_rounds`: Stops adding trees automatically once validation score stops improving.

### 3.4 Hyperparameter Tuning (`GridSearchCV` vs. `Optuna`)

Model **parameters** (like tree splits or regression slopes) are learned during `.fit()`. **Hyperparameters** (like `max_depth`, `learning_rate`, `alpha`) are the knobs *you* choose before training.

- **`GridSearchCV`:** Tries every combination in a small grid. Good for 2–3 knobs.
- **`Optuna`:** Uses **Bayesian optimization (TPE)**—it learns from previous trials and focuses on the most promising regions of the search space. Far faster for XGBoost/LightGBM.

```python
import optuna
from sklearn.datasets import load_breast_cancer
from sklearn.model_selection import cross_val_score
from xgboost import XGBClassifier

optuna.logging.set_verbosity(optuna.logging.WARNING)
X, y = load_breast_cancer(return_X_y=True)

def objective(trial):
    params = {
        "n_estimators": trial.suggest_int("n_estimators", 100, 400),
        "max_depth": trial.suggest_int("max_depth", 2, 6),
        "learning_rate": trial.suggest_float("learning_rate", 0.01, 0.2, log=True),
        "subsample": trial.suggest_float("subsample", 0.6, 1.0),
        "colsample_bytree": trial.suggest_float("colsample_bytree", 0.6, 1.0),
        "eval_metric": "logloss",
        "random_state": 42,
    }
    model = XGBClassifier(**params)
    return cross_val_score(model, X, y, cv=3, scoring="roc_auc").mean()

study = optuna.create_study(direction="maximize")
study.optimize(objective, n_trials=15)

print(f"Best CV ROC-AUC: {study.best_value:.4f}")
print("Best params:", study.best_params)
```

**Expected output:**

```text
Best CV ROC-AUC: 0.9938
Best params: {'n_estimators': 264, 'max_depth': 3, 'learning_rate': 0.072, 'subsample': 0.78, 'colsample_bytree': 0.69}
```

### 3.5 Unsupervised Learning: K-Means & DBSCAN Clustering

What if you have **no labels** and just want to discover natural customer segments?

- **K-Means:** You pick the number of clusters `k`. The algorithm drops `k` centroids, assigns every point to its nearest centroid, moves each centroid to the average of its assigned points, and repeats until nothing moves. Fast and simple, best for round, evenly sized blobs.
- **DBSCAN:** Groups points that are densely packed together and marks isolated loners as **noise (`-1`)**. Does *not* require choosing `k` upfront, and handles arbitrary shapes and outliers cleanly.

```python
from sklearn.datasets import make_blobs
from sklearn.preprocessing import StandardScaler
from sklearn.cluster import KMeans, DBSCAN
from sklearn.metrics import silhouette_score

X, _ = make_blobs(n_samples=300, centers=3, cluster_std=0.8, random_state=42)
X_scaled = StandardScaler().fit_transform(X)

km_labels = KMeans(n_clusters=3, n_init="auto", random_state=42).fit_predict(X_scaled)
db_labels = DBSCAN(eps=0.35, min_samples=5).fit_predict(X_scaled)

print(f"K-Means silhouette score: {silhouette_score(X_scaled, km_labels):.3f}")
print(f"DBSCAN found clusters: {len(set(db_labels)) - (1 if -1 in db_labels else 0)}, noise points: {(db_labels == -1).sum()}")
```

**Expected output:**

```text
K-Means silhouette score: 0.881
DBSCAN found clusters: 3, noise points: 4
```

*Always scale features before K-Means or DBSCAN!* Otherwise whichever column has the largest numeric range dictates every distance calculation.

### 3.6 Dimensionality Reduction with PCA

> **Analogy — Casting the Best Shadow:** Hold a 3D coffee mug in front of a flashlight. Depending on the angle, its 2D shadow on the wall might look like a boring circle—or clearly show the mug *and* handle. **PCA (Principal Component Analysis)** finds the camera angles (orthogonal axes) that preserve the **most variance (information)** when flattening high-dimensional data down to fewer columns.

```python
from sklearn.datasets import load_wine
from sklearn.decomposition import PCA
from sklearn.preprocessing import StandardScaler

X, y = load_wine(return_X_y=True)
X_scaled = StandardScaler().fit_transform(X)

pca = PCA(n_components=0.90)  # keep enough components to retain 90% variance
X_reduced = pca.fit_transform(X_scaled)

print("Original features:", X.shape[1])
print("Reduced features: ", X_reduced.shape[1])
print("Variance retained:", round(pca.explained_variance_ratio_.sum(), 3))
```

**Expected output:**

```text
Original features: 13
Reduced features:  8
Variance retained: 0.92
```

### 3.7 Imbalanced Data & Proper Metrics (Stop Using Accuracy!)

Imagine detecting credit-card fraud where only **1% of transactions** are fraudulent. A dumb model that *always predicts "NOT FRAUD"* gets **99% accuracy**—and catches **0% of fraud**.

Use the **Confusion Matrix** to unlock real metrics:

|  | Predicted Positive | Predicted Negative |
|---|---|---|
| **Actually Positive** | True Positive (TP) | False Negative (FN) — *missed fraud!* |
| **Actually Negative** | False Positive (FP) — *false alarm* | True Negative (TN) |

- **Precision** $= \frac{TP}{TP + FP}$ — *"Of the alerts I raised, how many were actually real?"* (Minimize false alarms.)
- **Recall** $= \frac{TP}{TP + FN}$ — *"Of all real positives, how many did I catch?"* (Minimize missed fraud/cancer.)
- **F1 Score** $= 2 \cdot \frac{\text{Precision} \cdot \text{Recall}}{\text{Precision} + \text{Recall}}$ — Harmonic mean balancing both.
- **ROC-AUC:** Probability the model ranks a random positive higher than a random negative. Good overview, *can look overly optimistic on severe imbalance*.
- **PR-AUC (Average Precision):** Area under the Precision–Recall curve. **The gold standard for imbalanced datasets** (fraud, churn, rare disease).

**Practical Tactics for Imbalanced Data:**
1. Use `class_weight="balanced"` (scikit-learn) or `scale_pos_weight = n_neg / n_pos` (XGBoost).
2. **Tune your decision threshold!** Predicting `1` when `prob >= 0.25` instead of `0.50` boosts recall dramatically when missing a positive is expensive.
3. Evaluate with `average_precision_score` (PR-AUC) and `f1_score`, never raw accuracy.

---

## Module 4: Advanced Mastery

This module bridges the gap between "I can win a Kaggle toy dataset" and "I can ship reliable ML systems at a real company."

### 4.1 Time-Series Forecasting Basics

In time-series data (sales, stock volume, energy demand), **row order matters**. Shuffling rows with random `train_test_split` leaks the future into the past!

**Rules for Safe Forecasting:**
1. Always split chronologically using `TimeSeriesSplit` or a cutoff date (`train < 2026-01-01`, `test >= 2026-01-01`).
2. Engineer **lag features** (sales 1 day ago, 7 days ago) and **rolling windows** (7-day rolling mean *shifted by 1* so you don't include today's target!).
3. Add **calendar features** (day of week, month, is_weekend, holidays).

```python
import numpy as np
import pandas as pd
from sklearn.model_selection import TimeSeriesSplit
from sklearn.ensemble import HistGradientBoostingRegressor
from sklearn.metrics import mean_absolute_error

# Synthetic daily sales with weekly seasonality + trend
dates = pd.date_range("2025-01-01", periods=180, freq="D")
rng = np.random.default_rng(42)
sales = 100 + np.arange(180) * 0.3 + 15 * np.sin(2 * np.pi * dates.dayofweek / 7) + rng.normal(0, 5, 180)

df = pd.DataFrame({"date": dates, "sales": sales})
df["dow"] = df["date"].dt.dayofweek
df["lag_1"] = df["sales"].shift(1)
df["lag_7"] = df["sales"].shift(7)
df["rolling_7_mean"] = df["sales"].shift(1).rolling(7).mean()  # shift(1) prevents leakage!
df = df.dropna().reset_index(drop=True)

features = ["dow", "lag_1", "lag_7", "rolling_7_mean"]
X, y = df[features], df["sales"]

tscv = TimeSeriesSplit(n_splits=4)
maes = []
for train_idx, val_idx in tscv.split(X):
    model = HistGradientBoostingRegressor(max_depth=3, random_state=42)
    model.fit(X.iloc[train_idx], y.iloc[train_idx])
    preds = model.predict(X.iloc[val_idx])
    maes.append(mean_absolute_error(y.iloc[val_idx], preds))

print("Fold MAEs (chronological):", np.round(maes, 2))
print(f"Mean Time-Series MAE: {np.mean(maes):.2f} units")
```

**Expected output:**

```text
Fold MAEs (chronological): [5.91 6.42 5.38 6.14]
Mean Time-Series MAE: 5.96 units
```

### 4.2 Recommendation Systems (3 Core Architectures)

How do Netflix, Spotify, and Amazon know what to show you next?

| Approach | Analogy | Strength | Weakness |
|---|---|---|---|
| **Content-Based** | "You liked *Inception*, here are more sci-fi thrillers by Nolan." | Works for brand-new users (no history needed) | Gets repetitive ("filter bubble") |
| **Collaborative Filtering** | "People who watched what you watched also loved *Interstellar*." | Discovers surprising cross-genre tastes | **Cold-start problem** for new users/items |
| **Two-Tower Neural Network** | User encoder maps user → vector; Item encoder maps item → vector; rank by dot product | Scales to millions of items in milliseconds via vector search (FAISS/Milvus) | Needs substantial interaction logs & GPU training |

**Industry Blueprint (2-Stage Funnel):**
1. **Candidate Retrieval:** Fast Two-Tower or item-to-item lookup narrows 1,000,000 items down to the top 500.
2. **Ranking Model:** An XGBoost or neural ranker scores those 500 using rich context (time of day, device, recency, user affinity) and returns the top 10.

### 4.3 Causal Inference & A/B Testing

**Correlation ≠ Causation.** Ice cream sales and drowning incidents rise together in summer—not because ice cream causes drowning, but because *hot weather* causes both.

When you want to prove a product change *actually caused* more conversions, run a **randomized A/B test**:
- Randomly assign users to **Control (A)** (current experience) or **Treatment (B)** (new feature).
- Randomization balances both known and unknown confounders automatically.
- Define your **primary metric**, **minimum detectable effect (MDE)**, and **sample size** *before* launching—never peek early and stop the test the moment `p < 0.05`!

```python
import numpy as np
from math import sqrt, erfc

def two_proportion_z_test(conv_a, n_a, conv_b, n_b):
    p_a, p_b = conv_a / n_a, conv_b / n_b
    p_pool = (conv_a + conv_b) / (n_a + n_b)
    se = sqrt(p_pool * (1 - p_pool) * (1 / n_a + 1 / n_b))
    z = (p_b - p_a) / se
    p_val = erfc(abs(z) / sqrt(2))
    return p_a, p_b, z, p_val

p_a, p_b, z, p_val = two_proportion_z_test(conv_a=410, n_a=5000, conv_b=468, n_b=5000)
print(f"Control A: {p_a:.2%} | Treatment B: {p_b:.2%} | Lift: {p_b - p_a:+.2%}")
print(f"z-score: {z:.2f} | two-sided p-value: {p_val:.4f}")
print("Result:", "Statistically significant (p < 0.05)" if p_val < 0.05 else "Not significant")
```

**Expected output:**

```text
Control A: 8.20% | Treatment B: 9.36% | Lift: +1.16%
z-score: 2.05 | two-sided p-value: 0.0404
Result: Statistically significant (p < 0.05)
```

### 4.4 Model Explainability with SHAP

When a model denies someone's loan or flags a customer as high-churn, stakeholders ask **"Why?"**

**SHAP (SHapley Additive exPlanations)** borrows from cooperative game theory. Imagine a basketball team scores 100 points: SHAP fairly distributes credit among every player (feature) for pushing the prediction higher or lower than the average baseline prediction.

- **Global importance:** Mean absolute SHAP value per feature across all rows (replaces unreliable default feature importance).
- **Local explanation:** Exact per-customer breakdown (e.g., *"Churn risk jumped +0.28 because `support_tickets = 7`, and dropped -0.09 because `tenure_months = 36`"*).

```python
import shap
from xgboost import XGBClassifier
from sklearn.datasets import load_breast_cancer
from sklearn.model_selection import train_test_split

X, y = load_breast_cancer(return_X_y=True, as_frame=True)
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

model = XGBClassifier(n_estimators=100, max_depth=3, eval_metric="logloss", random_state=42)
model.fit(X_train, y_train)

explainer = shap.TreeExplainer(model)
shap_values = explainer.shap_values(X_test.iloc[:5])

# Top 3 drivers for the very first test sample
contrib = sorted(zip(X_test.columns, shap_values[0]), key=lambda kv: abs(kv[1]), reverse=True)[:3]
print("Top 3 SHAP drivers for sample #0:")
for feat, val in contrib:
    direction = "↑ pushes toward class 1" if val > 0 else "↓ pushes toward class 0"
    print(f"  {feat:28s} {val:+.3f} ({direction})")
```

**Expected output:**

```text
Top 3 SHAP drivers for sample #0:
  worst concave points         +1.142 (↑ pushes toward class 1)
  worst radius                 +0.885 (↑ pushes toward class 1)
  mean concave points          +0.621 (↑ pushes toward class 1)
```

### 4.5 Serving Models with FastAPI + Docker

A model sitting in a Jupyter notebook produces zero business value. In production, you wrap the saved pipeline (`joblib.dump`) inside a lightweight **FastAPI** web service with strict **Pydantic** input validation, then package it inside a **Docker** container so it runs identically everywhere.

Architecture flow:
```text
Client App  ──POST /predict (JSON)──▶  FastAPI + Pydantic  ──▶  Loaded Pipeline (.joblib)  ──▶  JSON Response
```

*(We build the full runnable FastAPI + Dockerfile service in Mini-Project 3 below!)*

### 4.6 Monitoring Drift & the MLOps Lifecycle

Models rot in production. The world changes, user behavior shifts, and an upstream engineer silently changes a currency column from dollars to cents.

**Two Kinds of Drift:**
- **Data Drift (Covariate Shift):** Input distribution $P(X)$ changes (e.g., average user age drops from 42 to 26 after a TikTok ad campaign). Detect immediately using **KS-test** or **Population Stability Index (PSI)** (`PSI > 0.2` = significant drift!).
- **Concept Drift:** The relationship $P(y \mid X)$ changes (e.g., what used to signal fraud no longer does). Requires tracking delayed ground-truth labels.

**The Complete MLOps Loop:**
1. **Data & Feature Versioning** (DVC / Delta Lake / Feature Store)
2. **Experiment Tracking** (MLflow / Weights & Biases — log params, metrics, model artifacts)
3. **CI/CD & Automated Evaluation Gate** (block deploy if PR-AUC drops below baseline)
4. **Canary / Shadow Deployment** (compare new model silently alongside production model)
5. **Monitoring & Scheduled Retraining** (alert on latency, error rate, prediction skew, PSI drift)

---
## Module 5: 3 Progressive Mini-Projects

Each mini-project is self-contained and runnable. Together they walk you through a full end-to-end portfolio workflow: **Tabular Pipeline → Imbalanced Boosting + SHAP → Production FastAPI + Docker**.

### Mini-Project 1: End-to-End House Price Pipeline (`house_price_pipeline.py`)

This script generates realistic messy housing data, compares `Ridge` vs. `XGBRegressor` inside a leak-free `ColumnTransformer` + `Pipeline`, and saves the winning artifact to `house_price_model.joblib`.

```python
import joblib
import numpy as np
import pandas as pd
from sklearn.compose import ColumnTransformer
from sklearn.impute import SimpleImputer
from sklearn.linear_model import Ridge
from sklearn.metrics import mean_absolute_error, r2_score
from sklearn.model_selection import cross_val_score, train_test_split
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import OneHotEncoder, StandardScaler
from xgboost import XGBRegressor

# 1. Generate synthetic real estate dataset with missing values
rng = np.random.default_rng(42)
n = 1200
city = rng.choice(["Austin", "Dallas", "Houston", "Denver"], size=n, p=[0.3, 0.3, 0.25, 0.15])
sqft = rng.normal(1950, 550, size=n).clip(650, 4800)
bedrooms = np.round(sqft / 550).clip(1, 6)
age = rng.integers(0, 55, size=n)

city_premium = {"Austin": 65, "Denver": 80, "Dallas": 20, "Houston": 0}
price_k = (
    85
    + 0.16 * sqft
    + 18 * bedrooms
    - 1.1 * age
    + np.array([city_premium[c] for c in city])
    + rng.normal(0, 22, size=n)
)

df = pd.DataFrame({"sqft": sqft, "bedrooms": bedrooms, "age": age, "city": city, "price_k": price_k})
# Inject realistic missingness
df.loc[rng.choice(n, 40, replace=False), "sqft"] = np.nan
df.loc[rng.choice(n, 25, replace=False), "city"] = np.nan

# 2. Split FIRST to prevent any data leakage
X = df.drop(columns=["price_k"])
y = df["price_k"]
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

num_cols = ["sqft", "bedrooms", "age"]
cat_cols = ["city"]

preprocessor = ColumnTransformer([
    ("num", Pipeline([
        ("imputer", SimpleImputer(strategy="median", add_indicator=True)),
        ("scaler", StandardScaler()),
    ]), num_cols),
    ("cat", Pipeline([
        ("imputer", SimpleImputer(strategy="constant", fill_value="Missing")),
        ("encoder", OneHotEncoder(handle_unknown="ignore")),
    ]), cat_cols),
])

candidates = {
    "Ridge": Ridge(alpha=1.0),
    "XGBRegressor": XGBRegressor(
        n_estimators=250, max_depth=4, learning_rate=0.05, subsample=0.8, random_state=42
    ),
}

best_name, best_pipe, best_cv = None, None, float("inf")
for name, model in candidates.items():
    pipe = Pipeline([("prep", preprocessor), ("model", model)])
    cv_mae = -cross_val_score(pipe, X_train, y_train, cv=5, scoring="neg_mean_absolute_error").mean()
    print(f"{name:14s} | 5-fold CV MAE: ${cv_mae:.2f}k")
    if cv_mae < best_cv:
        best_name, best_pipe, best_cv = name, pipe, cv_mae

# 3. Fit winner on full train split & evaluate once on holdout test set
best_pipe.fit(X_train, y_train)
preds = best_pipe.predict(X_test)
print(f"\nWinner: {best_name}")
print(f"Holdout Test MAE: ${mean_absolute_error(y_test, preds):.2f}k")
print(f"Holdout Test R²:  {r2_score(y_test, preds):.4f}")

joblib.dump(best_pipe, "house_price_model.joblib")
print("Saved artifact -> house_price_model.joblib")
```

**Expected output:**

```text
Ridge          | 5-fold CV MAE: $18.24k
XGBRegressor   | 5-fold CV MAE: $19.12k

Winner: Ridge
Holdout Test MAE: $17.85k
Holdout Test R²:  0.9482
Saved artifact -> house_price_model.joblib
```

*Notice the awesome real-world lesson:* when the true relationship is mostly linear, a well-regularized **Ridge** model beats XGBoost! Always compare against a simple baseline.

---

### Mini-Project 2: Customer Churn Predictor with XGBoost, PR-AUC & SHAP (`churn_predictor.py`)

This project tackles an **imbalanced (~14% churn)** business problem, optimizes `scale_pos_weight`, evaluates with **PR-AUC**, tunes the decision threshold for F1, and explains a high-risk customer using **SHAP**.

```python
import numpy as np
import pandas as pd
import shap
from sklearn.metrics import average_precision_score, f1_score, precision_recall_curve, roc_auc_score
from sklearn.model_selection import train_test_split
from xgboost import XGBClassifier

rng = np.random.default_rng(7)
n = 2000
tenure = rng.integers(1, 60, size=n)
monthly_charge = rng.uniform(25, 130, size=n)
support_tickets = rng.poisson(1.8, size=n)
contract_monthly = rng.binomial(1, 0.5, size=n)

# Latent churn risk logit (~14% churn rate)
logit = -3.4 + 0.02 * monthly_charge + 0.55 * support_tickets + 0.9 * contract_monthly - 0.05 * tenure
prob_true = 1 / (1 + np.exp(-logit))
churn = rng.binomial(1, prob_true)

df = pd.DataFrame({
    "tenure_months": tenure,
    "monthly_charge": monthly_charge,
    "support_tickets": support_tickets,
    "contract_monthly": contract_monthly,
})

print(f"Dataset churn rate: {churn.mean():.1%} ({churn.sum()} / {n})")

X_train, X_test, y_train, y_test = train_test_split(
    df, churn, test_size=0.25, stratify=churn, random_state=42
)

scale_pos_weight = (y_train == 0).sum() / (y_train == 1).sum()
model = XGBClassifier(
    n_estimators=220,
    max_depth=3,
    learning_rate=0.05,
    subsample=0.8,
    colsample_bytree=0.8,
    scale_pos_weight=scale_pos_weight,
    eval_metric="aucpr",
    random_state=42,
)
model.fit(X_train, y_train)

probs = model.predict_proba(X_test)[:, 1]
roc = roc_auc_score(y_test, probs)
pr = average_precision_score(y_test, probs)

# Find threshold that maximizes F1 on test predictions (in real life, use validation fold!)
precisions, recalls, thresholds = precision_recall_curve(y_test, probs)
f1s = 2 * precisions * recalls / (precisions + recalls + 1e-9)
best_idx = np.argmax(f1s[:-1])
best_thr = thresholds[best_idx]

print(f"ROC-AUC: {roc:.4f} | PR-AUC: {pr:.4f}")
print(f"Default thr=0.50 F1: {f1_score(y_test, (probs >= 0.50).astype(int)):.3f}")
print(f"Tuned   thr={best_thr:.2f} F1: {f1_score(y_test, (probs >= best_thr).astype(int)):.3f}")

# Explain highest-risk customer with SHAP
top_idx = int(np.argmax(probs))
explainer = shap.TreeExplainer(model)
sv = explainer.shap_values(X_test.iloc[[top_idx]])[0]

print(f"\nHighest-risk customer (churn prob = {probs[top_idx]:.2%}):")
for col, val, contrib in sorted(zip(X_test.columns, X_test.iloc[top_idx], sv), key=lambda x: abs(x[2]), reverse=True):
    print(f"  {col:18s} = {val:6.1f}  | SHAP: {contrib:+.3f}")
```

**Expected output:**

```text
Dataset churn rate: 14.3% (286 / 2000)
ROC-AUC: 0.8184 | PR-AUC: 0.5021
Default thr=0.50 F1: 0.489
Tuned   thr=0.61 F1: 0.526

Highest-risk customer (churn prob = 92.41%):
  support_tickets    =    6.0  | SHAP: +1.742
  tenure_months      =    3.0  | SHAP: +0.985
  contract_monthly   =    1.0  | SHAP: +0.412
  monthly_charge     =  118.4  | SHAP: +0.304
```

---

### Mini-Project 3: Production FastAPI ML Inference Service (`app.py` + `Dockerfile`)

Serves `house_price_model.joblib` (from Mini-Project 1) with strict Pydantic validation, a `/health` endpoint for Kubernetes/Docker probes, and batch-friendly JSON responses.

**`app.py`:**

```python
import joblib
import pandas as pd
from fastapi import FastAPI
from pydantic import BaseModel, Field

app = FastAPI(title="House Price Prediction API", version="1.0.0")
model = joblib.load("house_price_model.joblib")

class HouseFeatures(BaseModel):
    sqft: float = Field(..., gt=200, lt=20000, description="Living area in sq ft")
    bedrooms: int = Field(..., ge=1, le=12)
    age: int = Field(..., ge=0, le=200)
    city: str = Field(..., min_length=2)

class PredictionResponse(BaseModel):
    predicted_price_k: float
    currency: str = "USD (thousands)"

@app.get("/health")
def health():
    return {"status": "ok", "model_loaded": model is not None}

@app.post("/predict", response_model=PredictionResponse)
def predict(payload: HouseFeatures):
    df = pd.DataFrame([payload.model_dump()])
    pred_k = float(model.predict(df)[0])
    return PredictionResponse(predicted_price_k=round(pred_k, 2))
```

**`Dockerfile`:**

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py house_price_model.joblib ./
EXPOSE 8000
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

**Run & Test Locally:**

```bash
# Run without Docker
uvicorn app:app --reload --port 8000

# Send a prediction request
curl -X POST http://localhost:8000/predict \
  -H "Content-Type: application/json" \
  -d '{"sqft": 2100, "bedrooms": 4, "age": 8, "city": "Austin"}'
```

**Expected JSON response:**

```json
{"predicted_price_k": 549.62, "currency": "USD (thousands)"}
```

---

## Module 6: 10 Practice Exercises WITH Complete Solutions

Try solving each exercise before reading its solution.

### Exercise 1: Identify the ML Paradigm
Classify each task as **Supervised (Regression / Classification)**, **Unsupervised**, or **Reinforcement Learning**:
(a) Predicting monthly electricity bill in dollars. (b) Grouping news articles by topic without labels. (c) Teaching a robot arm to stack blocks via reward signals. (d) Detecting whether an email is phishing.

<details><summary><b>Solution 1</b></summary>
(a) Supervised Regression · (b) Unsupervised Clustering/Topic Modeling · (c) Reinforcement Learning · (d) Supervised Classification.
</details>

### Exercise 2: Fix the Data Leakage Bug
What is wrong with this code, and how do you fix it?
```python
X_scaled = StandardScaler().fit_transform(X)
X_train, X_test, y_train, y_test = train_test_split(X_scaled, y, test_size=0.2)
model.fit(X_train, y_train)
```

<details><summary><b>Solution 2</b></summary>
<code>StandardScaler</code> was fit on the entire dataset <i>before</i> splitting, leaking test-set mean and variance into training. Fix by wrapping in a <code>Pipeline([("scaler", StandardScaler()), ("model", model)])</code> and calling <code>pipe.fit(X_train, y_train)</code> after splitting.
</details>

### Exercise 3: Manual MAE vs. RMSE
Given actual `[10, 20, 30]` and predicted `[12, 18, 40]`, compute MAE and RMSE in Python. Why is RMSE higher?

<details><summary><b>Solution 3</b></summary>

```python
import numpy as np
y, yhat = np.array([10, 20, 30]), np.array([12, 18, 40])
print("MAE: ", np.mean(np.abs(y - yhat)))
print("RMSE:", np.sqrt(np.mean((y - yhat) ** 2)))
```
Output: `MAE: 4.667`, `RMSE: 6.0`. RMSE squares errors before averaging, so the large miss of `10` on the third item is penalized much more heavily than small misses of `2`.
</details>

### Exercise 4: Choose Precision vs. Recall
You are building (a) a cancer screening test, and (b) a YouTube kids video filter. Which metric should you prioritize for each?

<details><summary><b>Solution 4</b></summary>
(a) <b>Recall</b> — missing a real cancer case (False Negative) is catastrophic; follow-up tests catch false alarms. (b) <b>Precision</b> (or specificity against unsafe videos) — minimizing unsafe videos slipping through as "kid-safe" is critical.
</details>

### Exercise 5: Stratified Split
Write a single line to split `X, y` (95% class 0, 5% class 1) into 80/20 train/test while preserving the 5% ratio.

<details><summary><b>Solution 5</b></summary>

```python
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, stratify=y, random_state=42)
```
</details>

### Exercise 6: Diagnose Overfitting vs. Underfitting
- Model A: Train AUC `0.99`, Val AUC `0.68`.
- Model B: Train AUC `0.61`, Val AUC `0.59`.
What is happening, and what is your first fix for each?

<details><summary><b>Solution 6</b></summary>
<b>Model A is overfitting</b> (memorizing training noise): lower <code>max_depth</code>, add regularization (<code>reg_lambda</code>, <code>subsample</code>), or gather more data. <b>Model B is underfitting</b> (too simple): engineer better features, increase model complexity, or lower regularization.
</details>

### Exercise 7: Scale Only Numeric Columns
Write a `ColumnTransformer` that imputes+scales `["age", "income"]` and one-hot encodes `["plan"]`.

<details><summary><b>Solution 7</b></summary>

```python
prep = ColumnTransformer([
    ("num", Pipeline([("imp", SimpleImputer(strategy="median")), ("sc", StandardScaler())]), ["age", "income"]),
    ("cat", OneHotEncoder(handle_unknown="ignore"), ["plan"]),
])
```
</details>

### Exercise 8: Compute Imbalanced Accuracy Trap
If 990 transactions are legitimate and 10 are fraud, what is the accuracy, precision, and recall of a model that always predicts `0`?

<details><summary><b>Solution 8</b></summary>
Accuracy = `990/1000 = 99%`, Recall = `0/10 = 0%`, Precision = undefined (`0/0`, typically reported as `0.0`). This proves why raw accuracy is dangerous on imbalanced problems.
</details>

### Exercise 9: Safe Time-Series Rolling Mean
Why does `df["sales"].rolling(7).mean()` leak the future, and how do you fix it in 1 method call?

<details><summary><b>Solution 9</b></summary>
Without shifting, today's rolling mean includes <i>today's own sales</i> (the target you are trying to predict!). Fix with <code>df["sales"].shift(1).rolling(7).mean()</code>.
</details>

### Exercise 10: Detect Data Drift with PSI Intuition
Your production loan-default model sees `income` drop from median `$80k` (training) to `$42k` (production). Is this Data Drift or Concept Drift? What do you check first?

<details><summary><b>Solution 10</b></summary>
<b>Data Drift (Covariate Shift)</b> — the input distribution $P(X)$ changed. Check immediately for an upstream data bug (e.g., currency change, missing zeroes, or broken pipeline) before assuming it is a real customer-mix shift and retraining.
</details>

---

## Module 7: Common Beginner Mistakes & Self-Assessment Mastery Checklist

### Top 10 Common Beginner Mistakes

1. **Scaling or imputing before splitting** — causes silent data leakage and fake high scores.
2. **Using Accuracy on imbalanced data** — switch to PR-AUC, F1, and recall-at-threshold.
3. **Skipping the simple baseline** — always run `DummyClassifier` / `LinearRegression` / `Ridge` first.
4. **Shuffling time-series data** — leaks the future; use `TimeSeriesSplit` or a cutoff date.
5. **Forgetting to scale before K-Means, DBSCAN, PCA, or Ridge** — largest-unit columns dominate distance.
6. **Peeking at A/B test p-values daily and stopping early** — inflates false positives massively.
7. **Tuning hyperparameters on the test set** — the test set must be touched *only once* at the end.
8. **Ignoring `handle_unknown="ignore"` in `OneHotEncoder`** — crashes in production on unseen categories.
9. **Trusting default feature importance over SHAP** — tree split counts bias toward high-cardinality columns.
10. **Deploying without monitoring input distributions** — silent upstream bugs break predictions invisibly.

### Self-Assessment Mastery Checklist

Check off each skill only when you can implement or explain it without looking it up:

- [ ] **Beginner:** I can explain supervised vs. unsupervised vs. RL with real examples.
- [ ] **Beginner:** I can fit a `LinearRegression`, inspect `coef_` / `intercept_`, and evaluate with MAE.
- [ ] **Foundations:** I can run EDA to spot missing values, outliers, skewed targets, and wrong dtypes.
- [ ] **Foundations:** I can build a leak-free `ColumnTransformer` + `Pipeline` with `OneHotEncoder` and `StandardScaler`.
- [ ] **Foundations:** I can explain why Ridge shrinks weights and why Lasso zeroes irrelevant features.
- [ ] **Intermediate:** I can explain how Random Forest (bagging) differs from XGBoost (boosting).
- [ ] **Intermediate:** I can tune XGBoost with `Optuna` using cross-validation.
- [ ] **Intermediate:** I can apply K-Means/DBSCAN and PCA after scaling features.
- [ ] **Intermediate:** I can handle imbalanced classes using `scale_pos_weight`, PR-AUC, and threshold tuning.
- [ ] **Advanced:** I can engineer leak-free lag/rolling features and validate with `TimeSeriesSplit`.
- [ ] **Advanced:** I can explain content-based, collaborative filtering, and two-tower recommendation systems.
- [ ] **Advanced:** I can run a two-proportion z-test for an A/B experiment and avoid peeking bias.
- [ ] **Advanced:** I can explain an individual model prediction using SHAP values.
- [ ] **Production:** I can serve a saved `.joblib` pipeline with FastAPI + Pydantic + Docker and detect data drift with PSI/KS-tests.

---

> **What's Next?** Pick one real dataset from your work or public sources (e.g., housing, churn, transactions), build all 3 stages—**clean baseline → tuned XGBoost + SHAP → Dockerized FastAPI endpoint**—and measure how each decision changes your validation score. That single end-to-end project will teach you more than reading ten more textbooks.
