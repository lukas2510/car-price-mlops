# Recommenditos: used-car prices as an ML system in production

![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white) ![Serving: FastAPI](https://img.shields.io/badge/serving-FastAPI-009688?logo=fastapi&logoColor=white) ![Model: LightGBM](https://img.shields.io/badge/model-LightGBM-2E7D32) ![Tracking: DVC and MLflow](https://img.shields.io/badge/tracking-DVC%20%2B%20MLflow-13ADC7?logo=dvc&logoColor=white) ![Monitoring: Prometheus and Grafana](https://img.shields.io/badge/monitoring-Prometheus%20%2B%20Grafana-E6522C?logo=prometheus&logoColor=white) ![Deploy: Docker Compose](https://img.shields.io/badge/deploy-Docker%20Compose-2496ED?logo=docker&logoColor=white) ![Tests: 1887 pytest](https://img.shields.io/badge/tests-1887%20pytest-0A9EDC?logo=pytest&logoColor=white) ![License: MIT](https://img.shields.io/badge/license-MIT-F5C518)

An end-to-end MLOps project: a LightGBM model that estimates the asking price of a used car, served as a REST API with a web page, and released, monitored, and retrained through a versioned and tested pipeline.

![The web page values a BMW 320 with a price range, the factors behind the estimate, and similar listings; then the Swagger UI of the versioned API and the Grafana service-health dashboard](docs/media/demo.gif)

*The web page and the API documentation served by the API container on a laptop, recorded on 14 December 2026; the Grafana dashboard is from a load test on the course VM.*

## What it does

You describe a used car (make, model, first registration, mileage, power, fuel, and a few more fields), and the service answers with:

- **A price estimate** in euros, with an explanation of how much each detail moved it (LightGBM's per-feature SHAP contributions).
- **A 90 % price range**: where 9 in 10 listings like this one are priced, even for a car described only in part (quantile models calibrated with conformal prediction).
- **Comparable listings**: real listings of the same make and model, of a similar age and mileage, the closest mileage first.

It is a versioned REST API (`/v1/predict`, `/v1/price-range`, `/v1/comparables`, `/v1/makes`) built with FastAPI, with an OpenAPI document and errors as RFC 9457 problem details.
A browser that opens the service gets a web page that calls the same `/v1` endpoints.

The model is trained on the [AutoScout24 Car Listings Dataset](https://zenodo.org/records/17643343): 118,382 listings from eight European countries.
The scope is used passenger cars of the 11 makes with at least 300 listings each.
The Spanish listings of about 40 % of the Spanish sellers are held out as a market the model has never seen, so that the drift monitoring and the retraining can be shown on real data.

## Architecture

```mermaid
flowchart LR
    subgraph offline["Offline: data and model versioning"]
        data[("AutoScout24 snapshot<br/>Zenodo")] --> pipeline["DVC pipeline<br/>validate, split, features,<br/>train, evaluate"]
        pipeline <--> dagshub[("DagsHub<br/>DVC remote, MLflow")]
        pipeline --> gate{"Release gate<br/>six success criteria<br/>metrics.json"}
    end

    subgraph cicd["GitHub Actions"]
        gate -->|pull request,<br/>required check| ci["CI<br/>lint, types, tests"]
        ci --> cd["CD<br/>build images, integration tests,<br/>Trivy scan, push to GHCR"]
        cd --> deploy["Deploy<br/>self-hosted runner on the VM,<br/>smoke check, rollback"]
    end

    subgraph vm["VM: Docker Compose stack"]
        nginx["nginx"] --> api["FastAPI<br/>model baked into the image"]
        api --> log[("Prediction log<br/>SQLite")]
        log --> monitor["Drift job<br/>Alibi Detect"]
        api --> prom["Prometheus"]
        monitor --> prom
        exporters["cAdvisor,<br/>node-exporter"] --> prom
        prom --> grafana["Grafana"]
        prom --> am["Alertmanager"]
    end

    users(["Users and<br/>web page"]) --> nginx
    deploy --> nginx
    am -->|alert with runbook step| discord(["Discord"])
    discord -.->|a person starts<br/>the Retrain workflow| pipeline
```

The pipeline hands its results over as files: the model bundle and the comparables index go into the API image, and the reference sample for drift detection goes into the monitor's image.
Every answer names the model version that produced it, which is the bundle's hash in `dvc.lock`.
Training, checks, release, and monitoring run by themselves; a person decides when to retrain and whether a retrained model is promoted.
[docs/docs/architecture.md](docs/docs/architecture.md) and the report's Milestone 4 section have the details.

## Tech stack

- **ML:** Python 3.12, LightGBM, scikit-learn, MAPIE, pandas, Great Expectations, CodeCarbon
- **Data and model versioning, experiment tracking:** DVC, DagsHub, MLflow
- **Model serving:** FastAPI, Pydantic, uvicorn, nginx
- **Containerization:** Docker, Docker Compose, GitHub Container Registry
- **CI/CD:** GitHub Actions (CI, CD, Deploy, and Retrain workflows), self-hosted runner, Trivy, gitleaks
- **Monitoring and alerting:** Prometheus, Grafana, Alertmanager, cAdvisor, node-exporter, Alibi Detect, Better Stack
- **Testing and code quality:** pytest, Schemathesis, Locust, promtool, ruff, mypy, pre-commit, hadolint
- **Docs and process:** MkDocs, LaTeX, uv, Scrum

## Engineering highlights

Each number links to the file it comes from.

- **Gated model promotion.** The `evaluate` stage checks six success criteria on the test split and writes the verdict to [`metrics.json`](metrics.json); a required check blocks the merge of a model whose gate did not pass.
  The served model reaches a test MdAPE of **6.80 %** against 12.19 % for a median-price baseline, puts 89.7 % of its predictions within ±20 % of the asking price, and its 90 % ranges cover 91.8 % of prices with partial input.
  It misses one criterion: cars older than 20 years have an MdAPE of 17.64 % against a bound of 15 %, which the team accepted as a known limitation ([`metrics.json`](metrics.json), [report introduction](reports/latex/sections/1-introduction.tex)).
- **Reproducible pipeline.** Each stage of [`dvc.yaml`](dvc.yaml) is one module, configured only by [`params.yaml`](params.yaml); `dvc.lock` pins the data, the code, and the model, and every MLflow run carries the hashes of its inputs.
- **Load-tested API.** On the course VM (one vCPU, 3.8 GiB), with the full stack running, the API answered **20.30 requests per second for 5 minutes with none of 6,091 requests failing**.
  The p95 latency of `/v1/predict` was 180 ms against a 250 ms target, the API container peaked at 306 MiB, and the image is 723 MB ([load test record](reports/loadtest/vm-2026-12-02-full-stack-workers-1.md), [report section 2.4](reports/latex/sections/2-4-api.tex)).
- **Automated testing at three levels.** Unit and in-process API tests with pytest run on Linux and Windows and covered 98 % of the package's statements and branches at the end of Milestone 3, where 80 % is required ([report section 2.3](reports/latex/sections/2-3-quality-assurance.tex)).
  Schemathesis contract tests generate requests from the OpenAPI document, and an integration suite runs against the whole Compose stack through nginx (166 tests in CD, [report section 2.4](reports/latex/sections/2-4-api.tex)).
  The alerting rules have unit tests too ([`deploy/prometheus/tests/`](deploy/prometheus/tests/)).
- **CI/CD with automatic rollback.** A merge to `main` runs CI, then CD, which builds the images, runs the integration suite, fails on a fixable HIGH or CRITICAL vulnerability, and pushes to GHCR.
  A self-hosted runner on the VM deploys, because the VM accepts no SSH from outside the university; `deploy.sh` restores the previous release if the stack does not become healthy, and a failed smoke check rolls it back.
  In a rollback drill, with the smoke check pointed at a closed port on purpose, the previous release was back 46 s after the deploy ended ([report section 2.5](reports/latex/sections/2-5-packaging.tex)).
- **Infrastructure monitoring and alerting.** Prometheus scrapes the API, cAdvisor, and node-exporter; Grafana shows provisioned dashboards; 14 alerting rules post through Alertmanager to Discord with the runbook step to take.
  An external monitor recorded **99.94 % availability** from 2026-11-04 to 2026-12-10 ([`reports/uptime/availability.json`](reports/uptime/availability.json), [docs/docs/monitoring.md](docs/docs/monitoring.md)).
- **Data drift detection and retraining.** Every 15 minutes a drift job tests each window of 1,000 logged requests against the training data with Alibi Detect (Kolmogorov-Smirnov and chi-square tests on 23 features), and tracks the real error and the coverage of the price ranges.
  Replaying the held-out Spanish market on the VM, no control window was flagged and every Spanish window was, in 13 to 15 of the 23 features.
  After a retrain on part of the Spanish sellers, the MdAPE on the Spanish listings neither model had seen fell from 9.13 % to 7.68 %; the release took 24 minutes from merge to the new model answering ([report section 2.6](reports/latex/sections/2-6-monitoring.tex), [`reports/monitoring/`](reports/monitoring/)).
- **Hardened containers.** Every container runs with a read-only root file system, no Linux capabilities, and no privilege escalation, and all but cAdvisor run as a non-root user; the integration suite checks this on the running stack.
  Images are pinned by digest and Python packages are installed with hash checks.
- **Documented decisions.** 62 engineering decisions, each with the alternatives weighed and the evidence, are recorded in the [Engineering Decision Notebook](reports/edn.md).

## Run it locally

You need [uv](https://docs.astral.sh/uv/), Git, and Docker for the full stack.
The data and the trained model are not in Git: DVC pulls them from the public DagsHub repository, which needs a free DagsHub account and its access token ([Getting started](docs/docs/getting-started.md) has every step).

```bash
uv sync
uv run dvc remote modify origin --local user <your-dagshub-username>
uv run dvc remote modify origin --local password <your-dagshub-token>
uv run dvc pull models/lgbm-basic data/processed/comparables.parquet data/monitoring

make api     # the API alone on http://127.0.0.1:8000, docs at /docs
make stack   # the whole stack, with nginx on http://localhost:8080
make test    # the test suite
```

`make help` lists the other targets, such as `make repro` for the DVC pipeline and `make loadtest`.
The [documentation](docs/docs/index.md) covers the pipeline, the API, deployment, and monitoring.

## My role

I am Lukas Häußler. As the team agreed in the final report, I did most of the coordination as Scrum Master, set up the GitHub repository, the DagsHub organisation, and MLflow tracking, implemented almost all of the code including CI and quality assurance, wrote the requirements, the specification, and most of the documentation, and wrote the first draft of the report.
203 of the 269 commits on the original repository's `main` branch are mine.
My final grade in the course was 10.0 out of 10, the highest in the class.

## Project organization

```
├── .env.template      <- The variables `.env` needs; `.env` itself is gitignored
├── Dockerfile         <- The API image; see docs/docs/deployment.md
├── LICENSE            <- Open-source license
├── Makefile           <- Convenience commands like `make lint` or `make test`
├── README.md          <- This file
├── data               <- Raw, interim and processed data, versioned with DVC
├── deploy             <- The serving stack (Compose, nginx) and the VM bootstrap
├── docs               <- MkDocs project with the project documentation, and the demo recording
├── gx                 <- Great Expectations context, built by `configure_gx` (DVC output, not committed)
├── models             <- Trained and serialized models
├── notebooks          <- Jupyter notebooks, named `<number>.<version>-<initials>-<description>`
├── dvc.yaml           <- The pipeline; see docs/docs/pipeline.md
├── params.yaml        <- Everything the pipeline is configured by
├── metrics.json       <- The SC-01 to SC-06 gate result, written by `evaluate`
├── monitoring         <- M6's replay and drift jobs, in a locked environment of their own
├── pyproject.toml     <- Serving dependencies, the dependency groups and tool configuration
├── reports            <- Report and EDN (LaTeX, with the EDN's source in edn.md), metrics, figures, and the records of analyses, load tests, and monitoring
├── tests              <- Pytest test suite
├── tools              <- Repository tooling, such as the requirement matrix, the notebook lint, the secret scan, the promotion gate, and the EDN transfer
└── recommenditos      <- Source code of the package
    ├── config.py      <- Paths
    ├── schema.py      <- The data contract every stage reads and writes against
    ├── pipeline.py    <- Shared stage plumbing: params in, checked frames out
    ├── tracking.py    <- MLflow against DagsHub, and the setup check that proves it works
    ├── api            <- The FastAPI service: routes, schemas, and the web page; see docs/docs/api.md
    ├── data           <- One module per data stage of the pipeline
    │   ├── download_raw_dataset.py     <- `download`
    │   ├── profile_data.py             <- `profile-data`
    │   ├── preprocess.py               <- `preprocess`
    │   ├── gx_context_configuration.py <- `configure_gx`
    │   ├── validate_data.py            <- `validate-data`
    │   ├── split_data.py               <- `split`
    │   ├── build_comparables.py        <- `comparables`
    │   ├── monitoring_samples.py       <- `monitoring_samples`
    │   ├── build_features.py           <- `features`
    │   └── synthetic.py                <- The generated test fixture
    └── modeling       <- One module per model stage, and the model itself
        ├── train.py            <- `train`
        ├── evaluate.py         <- `evaluate`
        ├── compare_energy.py   <- `compare-energy`
        ├── compare_segments.py <- `compare-segments`
        └── model.py            <- The estimators, and the load-and-predict seam
```

The tree names every pipeline stage's module and the main shared ones, not every helper module.

## About this project

Recommenditos was built by a team of five in the course *Machine Learning Systems in Production (MLOps)* of the Master in Data Science at the Universitat Politècnica de Catalunya (UPC), in the autumn semester of 2026: Lukas Häußler, Kevin Adameit, Urszula Sawczuk, Michal Dudek, and Mark Atzberger.

This repository is a copy of the `main` branch of the team repository, [mlops-2627q1-mds-upc/MLOPS_Recommenditos](https://github.com/mlops-2627q1-mds-upc/MLOPS_Recommenditos), without the course's own material.
Issue and pull request numbers in commit messages and in the documentation refer to that repository.
During the course the API ran on a university VM at <http://nattech.fib.upc.edu:40520>; that address may no longer answer after the course.
