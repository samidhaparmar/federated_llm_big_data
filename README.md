# LLM-driven Federated Feature Engineering on HMDA

This course project studies whether features proposed by a **local LLM** and selected across lenders improve a federated model of historical mortgage application decisions. Five real 2024 HMDA reporting institutions act as simulated clients on one computer.

## Week 1 deliverables

- [Frozen experiment protocol](docs/experiment_protocol.md): research question, cohort, lender list, fields, splits, comparisons, metrics, and privacy scope.
- [Whole-project workflow diagram](docs/workflow.md): data, client, feature-selection, and evaluation stages.
- [Week 1 audit summary](docs/week1_audit_summary.md): final cohort counts, field decisions, and limitations.
- [Notebook 01](notebooks/01_hmda_protocol_audit.ipynb): verifies LEIs and fetches preliminary aggregate counts.
- [Notebook 02](notebooks/02_hmda_loan_level_audit.ipynb): downloads and hashes loan-level files, applies cohort filters, and audits fields.
- [Notebook 03](notebooks/03_freeze_cohort_and_splits.ipynb): checks the frozen design and creates three reproducible client splits.
- [Machine-readable study design](config/study_design.json): the settings Week 2 code must use.

Run the notebooks in numerical order from this repository or the `notebooks/` directory. Notebook 02 downloads public loan-level CSV files into `data/raw/` and saves filtered Parquet files under `data/processed/cohort/`. Notebook 03 writes split assignments under `data/processed/splits/`. Source URLs, hashes, filter counts, missingness tables, and split manifests are under `data/metadata/`. The large data directories are ignored by `.gitignore`.

## Week 2 baselines

After Notebook 03, install the Week 2 packages with `.venv/bin/python -m pip install -r requirements-week2.txt`. For the tested Python 3.12 environment on macOS, use [the Week 2 lock file](requirements-week2-lock.txt) instead. Run both notebooks in order with the Fed Features kernel.

1. [Notebook 04](notebooks/04_preprocessing_and_centralized_baseline.ipynb) fits shared preprocessing on training data and trains C0.
2. [Notebook 05](notebooks/05_fedavg_baseline.ipynb) runs Flower FedAvg, verifies both checkpoints and exports [validation results](results/week2/).

See the [baseline summary](docs/week2_baselines.md) for training settings, results and limitations. Model checkpoints stay in `outputs/week2/` and prepared arrays stay in `data/processed/model_inputs/`.

## Week 3 feature generation and selection

After Week 2, use the same Python 3.12 kernel. On Apple silicon install the local inference package with the Metal wheel index specified in [requirements-week3.txt](requirements-week3.txt).

```bash
.venv/bin/python -m pip install --only-binary=:all: -r requirements-week3.txt
```

The [Week 3 lock file](requirements-week3-lock.txt) records the tested environment.

1. [Notebook 06](notebooks/06_local_llm_proposals.ipynb) downloads and verifies a 639 MB Qwen model on first use. It generates proposals locally and caches each response in `data/processed/week3/`. Reruns reuse matching cached calls.
2. [Notebook 07](notebooks/07_validate_and_select.ipynb) screens the proposals and creates the [catalogue](results/week3/feature_catalogue.csv) and [ordered selections](results/week3/selected_features.json). To repeat scoring without inference, run 07 after 04 with the saved [proposal archive](results/week3/proposals.json) and matching split files. This replay only needs the Week 2 packages.

See the [Week 3 analysis](docs/week3_selection.md) for the selection rules, costs and caveats. Rerunning the notebooks overwrites the corresponding result files. Preserve a copy before changing the settings.

## Notebook environment

Use Python 3.12 for the project. The Week 1 dependencies are listed in [`requirements-week1.txt`](requirements-week1.txt). From this folder:

```bash
python3.12 -m venv .venv
.venv/bin/python -m pip install -r requirements-week1.txt
.venv/bin/python -m ipykernel install --prefix .venv --name fed-features --display-name "Python (Fed Features)"
.venv/bin/jupyter lab
```

Choose **Python (Fed Features)** as the kernel. A Python 3.12 interpreter is available at `/opt/homebrew/opt/python@3.12/bin/python3.12` on this computer if `python3.12` is not on the shell path. The project already has a `.venv` with these Week 1 dependencies and a registered local kernel. The Python 3.12 environment prepares for the federated training stage.

[`requirements-week1-lock.txt`](requirements-week1-lock.txt) records the exact package versions used for the successful Week 1 rerun. Use it with `pip install -r requirements-week1-lock.txt` when an exact replay of this environment is needed.

## Data sources

- [FFIEC HMDA Data Browser API](https://ffiec.cfpb.gov/documentation/api/data-browser/)
- [FFIEC public LAR field definitions](https://ffiec.cfpb.gov/documentation/publications/loan-level-datasets/lar-data-fields)
- [CFPB HMDA overview](https://www.consumerfinance.gov/data-research/hmda/)

The outcome is a recorded lending decision, not a measure of borrower repayment or creditworthiness. This is a research simulation using public, privacy-modified data; it does not establish a formal privacy guarantee.
