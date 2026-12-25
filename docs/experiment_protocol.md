# Experiment protocol — version 1.0

**Status:** Week 1 cohort, client list, primary predictors, target, and split seeds are frozen for baseline training. The executable settings are in [`config/study_design.json`](../config/study_design.json). Any subsequent change must be logged with a reason before comparing results.

## 1. Research question and scope

Can locally generated, economically interpretable LLM features, selected using evidence from all five lenders, improve federated prediction of **historical HMDA application denial** over the same model trained on original fields?

This is **horizontal federated learning**: lenders have different application records but use a common feature schema. All clients and the coordinator run on one computer for the course project. The local LLM is invoked separately with each client's metadata and training-only summaries. Raw loan records are not sent through the simulated coordinator interface.

HMDA does not provide loan default outcomes. The model describes reported approval and denial decisions. It must not be presented as a creditworthiness score or an operational lending tool.

### Hypotheses

- **H1:** A globally selected set of LLM-generated features improves mean held-out client AUROC compared with original fields under the same FedAvg training procedure.
- **H2:** Global selection yields more stable cross-lender performance than selecting the same number of features from one lender alone.
- **H3:** Feature-generation and coordination have measurable time, communication, and disclosure costs; these are reported alongside predictive results.

Null or negative findings remain valid project results.

## 2. Source, clients, and cohort

- **Source:** 2024 public HMDA loan/application records from the FFIEC Data Browser. Save query parameters, retrieval time, source URL, and SHA-256 digest for every downloaded loan-level file.
- **Geography:** California (`state_code = CA`).
- **Product:** home purchase (`loan_purpose = 1`), first lien (`lien_status = 1`), principal residence (`occupancy_type = 1`), and single-family site-built dwelling (`derived_dwelling_category = Single Family (1-4 Units):Site-Built`). Retain available loan types 1–4 so product mix can be measured and used as a predictor.
- **Outcome:** `action_taken = 3` is denial (`y = 1`); `action_taken` in `{1, 2}` is approval (`y = 0`). Codes 4–8 are excluded from this decision task.
- **Reporting entity:** one `lei` per simulated client. Brand names are labels only.

| Client label | Official 2024 California filer name | LEI | Strict-cohort approvals | Strict-cohort denials |
| --- | --- | --- | ---: | ---: |
| United Wholesale Mortgage | UNITED SHORE FINANCIAL SERVICES, LLC | `549300HW662MN1WU8550` | 30,914 | 3,131 |
| Rocket Mortgage | Rocket Mortgage, LLC | `549300FGXN1K3HLB1R50` | 15,848 | 2,496 |
| JPMorgan Chase | JPMorgan Chase Bank, National Association | `7H6GLXDRUGQFU57RNE97` | 5,789 | 661 |
| Wells Fargo | Wells Fargo Bank, National Association | `KB1H1DSPRFMYMCUFXT09` | 4,666 | 649 |
| Bank of America | Bank of America, National Association | `B4TYDEB6GKMZO031MB27` | 4,460 | 648 |

The table gives **final filtered cohort counts**, derived from the downloaded loan-level files. Source URLs, hashes, filter-stage counts, and missingness are saved in [`data/metadata/`](../data/metadata/). All five lenders passed the predeclared minimum of 500 approvals and 200 denials.

The selected cohort has 69,262 records: 61,677 approvals and 7,585 denials. Differences in denial rates and loan-type mix between institutions are part of the observed heterogeneity.

## 3. Field eligibility and leakage policy

Only variables plausibly known by the time the lender evaluates the application may enter the main model or LLM prompt. The loan-level audit measured missingness **by lender and outcome** before fixing the list. Every primary field is present in all five cohorts, has at most 5% missing values in either outcome at any lender, and has at most a 2 percentage point outcome missingness gap at any lender.

| Tier | Fields | Decision |
| --- | --- | --- |
| Frozen primary inputs | `loan_amount`, `income`, `loan_type`, `preapproval`, `total_units`, `loan_term`, `conforming_loan_limit` | Shared model and LLM input schema. `income` is reported in thousands of dollars; expressions must respect units. |
| Withheld underwriting inputs | `property_value`, `loan_to_value_ratio`, `debt_to_income_ratio` | Excluded from the primary comparison because missingness differs by outcome at some lenders. They may enter a clearly separate sensitivity analysis. The CSV uses `loan_to_value_ratio` for the combined loan-to-value concept in the dictionary. |
| Constant or near-constant fields | `open-end_line_of_credit`, `business_or_commercial_purpose`, `submission_of_application`, `negative_amortization`, `balloon_payment` | Not used as primary predictors in this cohort. |
| Excluded outcome or downstream fields | `action_taken` as input, `denial_reason-*`, `purchaser_type`, `interest_rate`, `rate_spread`, `total_loan_costs`, `origination_charges`, `discount_points`, `lender_credits`, `hoepa_status` | Never enter the model or LLM feature generator. |
| Audit-only fields | race, ethnicity, sex, age, geographic identifiers | Excluded from model and prompt. Use broad demographic groups only for descriptive auditing when group sizes support it. |

The validator rejects any LLM expression that references an excluded field, the target, an identifier, or a feature unavailable to the common schema. Numeric expressions must specify units and safe handling of missing values or zero denominators.

HMDA may report completed-loan terms for originations and requested terms for other applications. We therefore interpret the main model as a **retrospective outcome classifier**. A separate sensitivity check will omit `loan_amount` and `loan_term` to assess whether these potentially revised terms drive the results.

## 4. Data separation and preprocessing

Within each lender, use a reproducible stratified split: **70% training, 15% selection validation, 15% final test**. Assignments are saved for seeds **17, 29, and 43** in `data/processed/splits/`. Preserve natural outcome prevalence in all partitions. The test data are reserved until final comparisons. No prompt, feature choice, preprocessing fit, or hyperparameter decision uses test rows.

Use the same categorical mapping and ordered feature vector at every client. Fit any data-dependent preprocessing parameters using training data only; if parameters are coordinated, exchange only specified aggregate statistics and include those bytes in communication accounting. Keep the final test rows identical across experiment arms. Do not rebalance the test sets. Any training class weights are determined from training rows alone.

## 5. Models and comparisons

The primary classifier is a small regularized logistic model, implemented with a shared input schema so the centralized and FedAvg versions have comparable capacity. Fix the FedAvg rounds, local epochs, optimizer, learning rate, and feature budget before final test evaluation. Use **five engineered features** as the initial budget; change only for documented feasibility reasons.

| Arm | Training | Inputs | Purpose |
| --- | --- | --- | --- |
| C0 | Centralized | Original eligible fields | Pooled-data reference for this model family |
| F0 | FedAvg | Original eligible fields | Main federated baseline |
| F1 | FedAvg | Original + five conventional engineered features | Equal-budget non-LLM control |
| F2 | FedAvg | Original + five globally selected LLM features | Primary experimental arm |
| F3 | FedAvg | Original + five features selected by one client and broadcast to all | Local-selection comparator; repeat for each origin client if feasible |

All FedAvg arms use the **same feature definitions and ordering at all clients**. A separate personalized local-model comparison may be reported as a supplement, but it is not substituted for F3.

## 6. Local generation and global selection

Each client receives the same prompt template, the official field descriptions, and summaries from its **training partition only**: types, allowed categories, missingness, coarse distributions, and task description. The local LLM returns a bounded number of structured candidates with expression, semantic description, economic rationale, input fields, and units. Do not execute arbitrary generated Python. Use a restricted transformation grammar and record prompt, model version, temperature, response, and runtime.

Validate each candidate mechanically. Then evaluate every valid, schema-compatible candidate on all five clients' selection-validation partitions. The server sees the normalized expression and compact client scores; it ranks by mean validation utility, support, and worst-client effect, then selects the fixed budget. These scores are selection data and are not final test results.

The catalogue records: `feature_id`, expression, fields, units, description, rationale, origin LEI, prompt/model version, validation status and reason, per-client validation results, selection score, and final selection status.

## 7. Evaluation and reporting rules

- **Primary metric:** unweighted mean of the five client test AUROCs, reported with each client AUROC. This gives each institution equal weight.
- **Secondary metrics:** pooled AUROC, F1, balanced accuracy, precision-recall AUC, and worst-client AUROC. Fix the classification threshold using validation data only.
- **Reliability:** repeat the main arms with at least three split/training seeds; report mean and dispersion. Cache LLM responses and record generation settings so model stochasticity can be distinguished from training variation.
- **Feature quality:** validity rate, duplicate rate, overlap among clients, proportion useful across clients, and a concise human interpretability review.
- **Cost:** LLM wall time and token counts, feature validation time, FedAvg round time, and bytes of model and feature-selection messages.
- **Privacy:** inspect local prompts and coordinator payloads for raw records or sensitive values. Public HMDA data are privacy-modified, and this simulation provides no formal differential-privacy or secure-aggregation guarantee. Report these limits explicitly.
- **Group audit:** where sample sizes allow, summarize performance and outcome rates by broad protected groups without making causal fairness claims.

## 8. Week 1 acceptance criteria

1. **Complete:** Notebook 01 verifies all five official LEIs and saves preliminary action counts.
2. **Complete:** Notebook 02 downloads and hashes five loan-level files.
3. **Complete:** Notebook 02 measures strict-cohort counts, class balance, and missingness by lender and outcome.
4. **Complete:** Notebook 03 validates the frozen client list and seven primary fields, then saves three stratified split assignments.

## 9. Methodological references

- [FFIEC Data Browser API](https://ffiec.cfpb.gov/documentation/api/data-browser/)
- [FFIEC public HMDA LAR field definitions](https://ffiec.cfpb.gov/documentation/publications/loan-level-datasets/lar-data-fields)
- [CAAFE](https://arxiv.org/abs/2305.03403): semantic feature proposals and empirical validation.
- [Federated Automated Feature Engineering](https://arxiv.org/abs/2412.04404): feature construction and evaluation across distributed clients.
