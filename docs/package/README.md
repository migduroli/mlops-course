# Chapter 3: Package Structure

> "Good code is its own best documentation." — Steve McConnell

Most ML projects start as a collection of Jupyter notebooks. That is fine for exploration, but notebooks are impossible to test, hard to version, and painful to deploy. This chapter shows you how to organise ML code as a proper Python package that is modular, testable, and production-ready.

---

## What you will learn

- Why packaging ML code matters for production
- How to structure an ML application following separation of concerns
- How custom scikit-learn transformers and pipelines work
- How model serving with Flama connects everything together

---

## The Problem with Notebooks

Notebooks are great for exploration. They are terrible for production because:

| Notebooks | Packages |
|-----------|----------|
| Cannot be unit tested | Fully testable |
| Execution depends on cell order | Deterministic execution |
| Merge conflicts are unreadable | Clean diffs |
| No type checking possible | Full static analysis |
| Cannot be imported | Reusable across projects |

The goal is simple: **explore in notebooks, build in packages**.

---

## Our Package Structure

```
mlops/
├── __init__.py              # Package root
├── __main__.py              # Entry point: python -m mlops
├── app.py                   # Flama API application
├── config.py                # Configuration management (YAML-based)
├── apps/                    # Mounted sub-applications
│   └── churn/               # Churn prediction API endpoints
├── pipelines/               # ML pipeline definitions
│   └── churn.py             # Churn prediction training pipeline
├── processors/              # Data processing logic
│   └── churn.py             # Churn-specific data handling
└── transformers/            # Custom scikit-learn transformers
    ├── feature_selector.py  # Feature selection by correlation
    └── outlier_clipper.py   # IQR-based outlier handling
```

Each directory has a **single responsibility**:

| Directory | Responsibility | Changes when... |
|-----------|---------------|-----------------|
| `apps/` | HTTP endpoints | API contract changes |
| `pipelines/` | Training logic | Model architecture changes |
| `processors/` | Data loading/splitting | Data sources change |
| `transformers/` | Feature engineering | Preprocessing logic changes |

---

## Key Components

### 1. Custom Transformers

scikit-learn transformers are the building blocks of ML pipelines. We write custom ones when the standard library does not cover our needs.

A custom transformer must implement `fit()` and `transform()`:

```python
from sklearn.base import BaseEstimator, TransformerMixin

class OutlierClipper(BaseEstimator, TransformerMixin):
    """Clips outliers using the IQR method."""

    def __init__(self, factor=1.5):
        self.factor = factor

    def fit(self, X, y=None):
        q1 = X.quantile(0.25)
        q3 = X.quantile(0.75)
        iqr = q3 - q1
        self.lower_ = q1 - self.factor * iqr
        self.upper_ = q3 + self.factor * iqr
        return self

    def transform(self, X):
        return X.clip(lower=self.lower_, upper=self.upper_, axis=1)
```

Why custom transformers? Because they:
- Are serialisable (they save/load with the pipeline)
- Are composable (they plug into any sklearn pipeline)
- Are testable (standard fit/transform interface)

### 2. Training Pipelines

Pipelines chain preprocessing and model training into a single, reproducible unit:

```python
from sklearn.pipeline import Pipeline
from sklearn.compose import ColumnTransformer
from sklearn.preprocessing import StandardScaler, OneHotEncoder
from sklearn.impute import SimpleImputer
from sklearn.neural_network import MLPClassifier
from sklearn.model_selection import GridSearchCV

# Separate preprocessing for different feature types
preprocessor = ColumnTransformer([
    ("numerical", Pipeline([
        ("imputer", SimpleImputer(strategy="median")),
        ("outlier_clipper", OutlierClipper(factor=1.5)),
        ("scaler", StandardScaler()),
    ]), numeric_features),
    ("categorical", Pipeline([
        ("imputer", SimpleImputer(strategy="constant", fill_value="missing")),
        ("onehot", OneHotEncoder(handle_unknown="ignore")),
    ]), categorical_features),
])

# Full pipeline: preprocessing + model
model_pipeline = Pipeline([
    ("preprocessing", preprocessor),
    ("classifier", MLPClassifier(random_state=42)),
])

# Hyperparameter search
search = GridSearchCV(
    model_pipeline,
    param_grid,
    cv=5,
    scoring=["accuracy", "f1", "roc_auc"],
    refit="roc_auc",
    n_jobs=-1,
)
```

The key insight: **the entire preprocessing is part of the model**. When you serialise the pipeline, the scaler parameters, the encoder categories, and the clipper bounds are all saved together. No preprocessing skew between training and serving.

### 3. Model Serving with Flama

[Flama](https://flama.dev/) serves trained models as REST APIs with automatic OpenAPI documentation:

```python
from flama import Flama
from mlops import apps

app = Flama(
    openapi={
        "info": {
            "title": "MLOps API",
            "version": "1.0.0",
            "summary": "Serving ML API using Flama 🔥",
        },
    },
    docs="/docs/",
)

# Mount domain-specific sub-applications
app.mount("/churn/", app=apps.churn, name="churn")
```

This gives you:
- **`/docs/`** — interactive Swagger UI for testing predictions
- **`/churn/`** — prediction endpoint for the churn model
- **`/ping/`** — health check

### 4. Configuration Management

Model parameters live in `model.yaml`, not in code:

```yaml
models:
  churn:
    random_seed: 42
    drop_features:
      numerical: [...]
      categorical: [...]
```

This separation means you can change model behaviour without touching code, which is essential for experiment tracking and deployment flexibility.

---

## Running the Package

```bash
# As a module (uses __main__.py)
python -m mlops run --host 0.0.0.0 --port 8000

# Via Make (recommended)
make model-serve
```

---

## Design Principles

| Principle | How we apply it |
|-----------|----------------|
| **Single Responsibility** | Each module does one thing well |
| **Open/Closed** | Add new models by adding new apps, not modifying existing ones |
| **Dependency Inversion** | Pipelines depend on abstractions (sklearn interfaces), not concrete implementations |
| **Configuration as Data** | Model params in YAML, not hardcoded |
| **Testability** | Every component can be tested in isolation |

---

## Key takeaways

1. **Notebooks are for exploration, packages are for production.** Once you have validated an idea, move it into the package.
2. **Custom transformers make your preprocessing portable.** They travel with the model when serialised.
3. **Pipelines eliminate training/serving skew.** The same preprocessing runs in both contexts.
4. **Mounting sub-applications keeps your API modular.** Each model gets its own namespace.

---

**Next chapter:** [CI/CD](../cicd/README.md) — learn how to automate quality checks and deployment with GitHub Actions.

