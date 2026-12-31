# LLM-driven Federated Feature Engineering on HMDA

This course project studies whether features proposed by a **local LLM** and selected across lenders improve a federated model of historical mortgage application decisions. Five real 2024 HMDA reporting institutions act as simulated clients on one computer.

## Final results

All four weeks are complete. Start with the [five-page report](docs/final_report.pdf), [workflow](docs/workflow.md) and [aggregate results](results/week4/summary.csv). AUROC gives each lender equal weight and averages three test splits. SD is the sample standard deviation over splits.

| Experiment | Mean AUROC | SD |
|---|---:|---:|
| C0 pooled reference | 0.70546 | 0.00934 |
| F0 original FedAvg | 0.67249 | 0.00060 |
| F1 five conventional features | 0.66996 | 0.00576 |
| F2 five globally selected LLM features | 0.66671 | 0.00847 |
| F3 five features from one lender, averaged across origins | 0.67958 | 0.00352 |

F2 trailed F0 on each split. F3 was the strongest federated approach on average, with performance varying by origin. The splits overlap, so the results are descriptive. All models predict historical decisions.

## Week 4 evaluation and reproduction

1. Set up Python 3.12 and the kernel as described below. Install all four weeks with `.venv/bin/python -m pip install --only-binary=:all: -r requirements-week4-lock.txt` on the tested Apple silicon setup. Run 01 through 07 in order for fresh generation. For a replay using the saved proposals and selections, install Week 2 plus `reportlab==4.4.10` and `pillow==13.0.0`, run 01 through 05, then 07 using the saved proposals or 08 directly using the saved lists. Keep an unmodified copy of the submitted results before rerunning.
2. [Notebook 08](notebooks/08_final_comparisons.ipynb) reuses the C0 and F0 checkpoints. It trains 27 additional models and checks each Flower aggregation. It freezes weights, thresholds and scaling locally in `outputs/week4/` before loading held-out rows. The sensitivity arms S0 and S2 drop loan amount, term and dependent expressions from F0 and F2.
3. [Notebook 09](notebooks/09_final_report.ipynb) checks test counts against split assignments, verifies metrics and generates the PDF. Interpretive text describes this run. Review it before reporting new results.
4. Inspect [paired differences](results/week4/paired.csv), [lender results](results/week4/by_lender.csv), [all origin runs](results/week4/by_seed.csv), [model definitions](results/week4/models.csv), [group audit](results/week4/group_audit.csv) and [training costs](results/week4/costs.csv). F3 in [comparison.csv](results/week4/comparison.csv) averages the five runs within each seed. Its mean threshold is descriptive. Actual thresholds are in the individual run files.

The frozen design calls the audit age field `ageapplicant`. The available HMDA column is `applicant_age`, used only in the group audit. Public downloads and model generation can vary over time. The submission includes aggregate outputs and formula proposals. Raw data, record-level partitions, inference caches and training checkpoints are regenerated locally.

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
