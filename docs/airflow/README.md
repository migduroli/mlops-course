# Chapter 6: Airflow — Pipeline Orchestration

> "A model that only runs on your laptop is not a product. A model that runs on a schedule, retrains on new data, and self-monitors is."

Apache Airflow is the orchestration layer that turns your training scripts into automated, scheduled, observable pipelines. It answers the question: **"Who runs what, when, and in what order?"**

---

## What you will learn

- What workflow orchestration means and why ML needs it
- How Airflow DAGs define task dependencies
- How our training pipeline DAG works end-to-end
- How Airflow integrates with MLflow for model registration
- How to run and monitor the full stack locally

---

## The Problem

Without orchestration, your training pipeline is a script that someone runs manually:

```bash
python train.py  # When? Who remembers to run it? What if it fails?
```

This breaks down immediately:
- Nobody remembers to retrain when new data arrives
- If step 3 of 5 fails, you restart from scratch
- There is no visibility into what ran, when, or whether it succeeded

Airflow solves all of this with **DAGs** (Directed Acyclic Graphs) that define task dependencies, schedules, retries, and monitoring.

---

## Architecture

```
┌────────────────────────────────────────────────────────────────┐
│                    Docker Compose Stack                          │
├──────────────┬──────────────┬───────────────┬──────────────────┤
│   Airflow    │   Airflow    │    Airflow    │     MLflow       │
│  Webserver   │  Scheduler   │    Worker     │     Server       │
│   (:8080)    │              │              │     (:5001)      │
├──────────────┴──────────────┴───────────────┴──────────────────┤
│                      Shared Volumes                             │
│         ./data    ./artifacts    ./mlflow/data                  │
└────────────────────────────────────────────────────────────────┘
```

---

## Project Structure

```
airflow/
├── Dockerfile              # Custom Airflow image (includes our mlops package)
├── docker-compose.yaml     # Full service orchestration
└── dags/
    ├── example.py          # Simple demo DAG (learning purposes)
    └── train_pipeline.py   # Production training pipeline
```

---

## Getting Started

### 1. Start the stack

```bash
make airflow-start
```

This builds the custom Airflow image (which includes our `mlops` package and its dependencies) and starts all services.

### 2. Access the UI

Open **http://localhost:8080** and log in:
- **Username:** `airflow`
- **Password:** `airflow`

### 3. Stop the stack

```bash
make airflow-stop
```

---

## Understanding DAGs

A DAG is a collection of tasks with defined execution order. Here is a simplified view of our training pipeline:

```
    ┌────────────┐
    │ Load Data  │
    └─────┬──────┘
          │
    ┌─────▼──────┐
    │ Train Model│
    └─────┬──────┘
          │
    ┌─────▼──────┐
    │  Evaluate  │
    └─────┬──────┘
          │
    ┌─────▼──────────┐
    │ Register Model │
    │  (in MLflow)   │
    └─────┬──────────┘
          │
    ┌─────▼──────────┐
    │  Load & Test   │
    │  (validation)  │
    └────────────────┘
```

Each box is a **task**. The arrows define **dependencies**. Airflow guarantees:
- Tasks run in dependency order
- If a task fails, downstream tasks do not run
- Failed tasks can be retried automatically
- Everything is logged and visible in the UI

---

## The DAGs in Detail

### Example DAG (`dags/example.py`)

A pedagogical DAG with 4 simple Python tasks that demonstrates:
- How to define tasks with the `@task` decorator
- How to set dependencies between tasks
- How scheduling works (runs daily)

This is your starting point for understanding Airflow concepts.

### Training Pipeline DAG (`dags/train_pipeline.py`)

The production pipeline that:

| Step | Task | What it does |
|------|------|--------------|
| 1 | `load_and_split` | Loads the churn dataset, splits into train/test |
| 2 | `train_model` | Runs the scikit-learn pipeline with grid search |
| 3 | `evaluate_model` | Computes metrics on the test set |
| 4 | `register_model` | Logs the model and metrics to MLflow |
| 5 | `load_and_test` | Loads the registered model and verifies predictions |

**Schedule:** Weekly (retrains on fresh data automatically)

---

## How Airflow Connects to MLflow

The integration is bidirectional:

```python
# Inside a DAG task:
import mlflow

mlflow.set_tracking_uri("http://mlflow:5001")  # Docker networking
mlflow.set_experiment("churn-prediction")

with mlflow.start_run():
    mlflow.log_params(best_params)
    mlflow.log_metrics({"auc": 0.91, "f1": 0.78})
    mlflow.sklearn.log_model(model, "model")
    mlflow.register_model(f"runs:/{run.info.run_id}/model", "churn-classifier")
```

The MLflow server is part of the same Docker Compose network, so Airflow tasks can access it at `http://mlflow:5001`.

---

## Docker Setup Explained

### Custom Dockerfile

```dockerfile
FROM apache/airflow:2.10.4

# Install Poetry for dependency management
RUN pip install poetry

# Copy and install the mlops package
COPY pyproject.toml poetry.lock ./
COPY mlops/ ./mlops/
RUN poetry config virtualenvs.create false && \
    poetry install --only main,airflow
```

The key insight: **our Airflow image includes the `mlops` package**. This means DAG tasks can `import mlops` and use all our pipelines, transformers, and processors directly.

### Volume Mounts

| Mount | Purpose |
|-------|---------|
| `./dags` → `/opt/airflow/dags` | DAG definitions (hot-reloaded) |
| `../data` → `/app/data` | Training datasets |
| `../artifacts` → `/app/artifacts` | Model artifacts |
| `../mlflow/data` → `/mlflow` | MLflow backend store |

---

## Writing Your Own DAG

Here is the minimal template:

```python
from datetime import datetime
from airflow.decorators import dag, task

@dag(
    schedule="@daily",
    start_date=datetime(2025, 1, 1),
    catchup=False,
    tags=["ml", "training"],
)
def my_pipeline():
    @task
    def step_one():
        return {"data": "loaded"}

    @task
    def step_two(input_data):
        print(f"Processing: {input_data}")

    data = step_one()
    step_two(data)

my_pipeline()
```

Place the file in `airflow/dags/` and Airflow will pick it up automatically within seconds.

---

## Best Practices

### Task design

1. **Keep tasks atomic.** Each task does one thing. If it fails, you know exactly what broke.
2. **Make tasks idempotent.** Running the same task twice should produce the same result.
3. **Use XCom sparingly.** Pass small metadata (file paths, metrics), not large data.

### Scheduling

1. **Use `catchup=False`** unless you explicitly need to backfill historical runs.
2. **Set appropriate retries** for tasks that might fail transiently (network calls, etc.).
3. **Monitor task duration.** If a task suddenly takes 10x longer, something is wrong.

### Debugging

1. **Test locally first:** `airflow dags test [dag_id] [execution_date]`
2. **Check logs in the UI:** click on a task instance → "Log" tab
3. **Use `docker compose logs -f`** for container-level issues

---

## Troubleshooting

| Problem | Diagnosis | Fix |
|---------|-----------|-----|
| DAG not appearing in UI | Syntax error in DAG file | Check `docker compose logs scheduler` |
| Task stuck in "queued" | Worker not running | `docker compose ps`, restart if needed |
| MLflow connection refused | Service not up | Wait for all services to be healthy |
| Permission denied on volumes | UID mismatch | Set `AIRFLOW_UID` in `.env` |
| Import error in task | Package not installed in image | Rebuild with `make airflow-start` |

---

## Key takeaways

1. **DAGs make pipelines observable.** You can see what ran, when, and whether it succeeded.
2. **Scheduling eliminates human error.** The pipeline runs regardless of who remembers.
3. **Task dependencies prevent cascading failures.** If data loading fails, training does not start.
4. **Docker Compose ties it all together.** Airflow + MLflow run as a single, reproducible stack.

---

**You have completed all chapters!** 🎉

Go back to the [main README](../../README.md) to review the full project overview, or start exploring the code directly.
