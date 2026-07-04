# Chapter 5: MLflow — Experiment Tracking & Model Registry

> "Without experiment tracking, ML is just expensive guessing."

When you train a model, you make dozens of decisions: which features to include, which hyperparameters to try, which preprocessing steps to apply. Without a system to record those decisions and their outcomes, you will inevitably lose track of what worked and why.

MLflow solves this. It records every experiment, every metric, every artifact, and lets you compare runs side by side.

---

## What you will learn

- Why experiment tracking is critical for ML projects
- How to set up and run the MLflow server
- How to log parameters, metrics, and models from your code
- How the model registry enables controlled deployment
- How MLflow integrates with our training pipeline and Airflow

---

## The Problem

Consider this scenario:

1. Monday: you train a model with 50 features and get 0.82 AUC
2. Tuesday: you drop 10 features and get 0.79 AUC
3. Wednesday: you try a different scaler and get 0.84 AUC
4. Thursday: you cannot remember what you did on Wednesday

Without tracking, you are flying blind. MLflow gives you a logbook that records everything automatically.

---

## Architecture

```
┌────────────────────────────────────────────────┐
│                  MLflow Server                   │
├────────────────┬───────────────────────────────┤
│  Tracking API  │        Web UI (:5001)         │
├────────────────┼───────────────────────────────┤
│  Backend Store │     Artifact Store            │
│  (SQLite DB)   │     (local filesystem)        │
└────────────────┴───────────────────────────────┘
```

| Component | Implementation | Purpose |
|-----------|---------------|---------|
| Backend Store | SQLite (`mlflow.db`) | Stores run metadata, parameters, metrics |
| Artifact Store | Local directory (`/mlflow/artifacts`) | Stores models, plots, data samples |
| Web UI | `http://localhost:5001` | Visual comparison of experiments |
| Tracking API | REST (`http://localhost:5001`) | Programmatic logging from Python |

---

## Getting Started

### Starting the server

```bash
make airflow-start
```

This spins up MLflow as part of the Docker Compose stack. The UI is available at **http://localhost:5001**.

### Connecting from Python

```python
import mlflow

mlflow.set_tracking_uri("http://localhost:5001")
mlflow.set_experiment("churn-prediction")
```

---

## Logging Experiments

### Basic usage

```python
import mlflow

mlflow.set_tracking_uri("http://localhost:5001")
mlflow.set_experiment("churn-prediction")

with mlflow.start_run(run_name="mlp-baseline"):
    # Log hyperparameters
    mlflow.log_param("hidden_layers", "(100, 50)")
    mlflow.log_param("learning_rate", 0.001)
    mlflow.log_param("max_iter", 500)

    # Train the model...
    model = train(...)

    # Log metrics
    mlflow.log_metric("accuracy", 0.85)
    mlflow.log_metric("f1_score", 0.78)
    mlflow.log_metric("roc_auc", 0.91)

    # Log the model artifact
    mlflow.sklearn.log_model(model, "model")
```

### What to log

| Category | Examples | Why |
|----------|----------|-----|
| **Parameters** | learning rate, hidden layers, features used | To reproduce the run |
| **Metrics** | accuracy, F1, AUC, training time | To compare runs |
| **Artifacts** | model files, confusion matrices, feature importance plots | To inspect results |
| **Tags** | dataset version, author, experiment goal | To organise and filter |

---

## The Model Registry

The registry adds a lifecycle on top of raw experiment runs:

```
┌──────────┐     ┌──────────┐     ┌──────────────┐
│  None    │────▶│ Staging  │────▶│  Production  │
│ (logged) │     │ (testing)│     │  (deployed)  │
└──────────┘     └──────────┘     └──────────────┘
```

1. **Log a model** during training (it exists in the experiment)
2. **Register it** when it looks promising (it gets a name and version)
3. **Promote to Staging** for integration testing
4. **Promote to Production** when validated

```python
# Register a model from an existing run
mlflow.register_model(
    model_uri=f"runs:/{run_id}/model",
    name="churn-classifier",
)
```

---

## Integration Points

### With the Training Pipeline

Our `ChurnPipeline` logs to MLflow automatically:
- Hyperparameters from the grid search
- Best cross-validation scores
- The final trained model as an artifact

### With Airflow

The Airflow DAG orchestrates the full flow:
1. Load data → 2. Train model → 3. Evaluate → 4. **Register in MLflow** → 5. Load & verify

### With Deployment

The serving layer can load models directly from the registry:
```python
model = mlflow.sklearn.load_model("models:/churn-classifier/Production")
```

---

## Best Practices

### Experiment organisation

- **One experiment per problem** (e.g., `churn-prediction`, `car-pricing`)
- **One run per configuration** (never overwrite a run, create a new one)
- **Tag runs** with context: `mlflow.set_tag("dataset_version", "v2.1")`

### Naming conventions

- Experiments: `{problem-name}` (lowercase, hyphenated)
- Registered models: `{problem}-{algorithm}` (e.g., `churn-mlp`)
- Run names: `{algorithm}-{variant}` (e.g., `mlp-baseline`, `mlp-tuned`)

### Artifact hygiene

- Log confusion matrices as images for quick visual comparison
- Log feature importance as JSON for programmatic access
- Clean up failed or experimental runs periodically

---

## Troubleshooting

| Problem | Diagnosis | Fix |
|---------|-----------|-----|
| Cannot connect to MLflow | Server not running | `make airflow-start` |
| Artifacts not saving | Disk space full | Clean old artifacts |
| Slow UI | Too many runs | Archive old experiments |
| Port 5001 in use | Another service on that port | Stop conflicting process |

---

## Key takeaways

1. **Log everything.** Disk is cheap, lost experiments are expensive.
2. **Use the registry for deployment.** Never deploy a model by copying files manually.
3. **Compare, don't guess.** The MLflow UI shows you exactly which configuration won and why.
4. **Integrate with pipelines.** Manual logging is error-prone; automate it in your training code.

---

**Next chapter:** [Airflow](../airflow/README.md) — learn how to orchestrate and schedule ML pipelines.
