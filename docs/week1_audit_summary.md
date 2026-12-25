# Week 1 HMDA audit summary

## Decision

The 2024 California cohort and all five original lender candidates passed the predeclared minimum of 500 approvals and 200 denials after the common filters. The study design is frozen in [`config/study_design.json`](../config/study_design.json). Baseline training can begin using the saved split assignments.

The study predicts **recorded denial versus approval** for home-purchase applications. It does not predict repayment, default, or borrower creditworthiness.

## Source and cohort

Data came from the [official FFIEC HMDA Data Browser API](https://ffiec.cfpb.gov/documentation/api/data-browser/). We downloaded each lender's 2024 California home-purchase applications with `action_taken` codes 1, 2, or 3. The API limits aggregate and CSV requests to two HMDA data filters, so the remaining filters were applied locally:

1. `lien_status = 1` (first lien)
2. `occupancy_type = 1` (principal residence)
3. `derived_dwelling_category = Single Family (1-4 Units):Site-Built`

`action_taken` 1 (originated) and 2 (approved but not accepted) are approvals. Code 3 is denial. The [FFIEC field dictionary](https://ffiec.cfpb.gov/documentation/publications/loan-level-datasets/lar-data-fields) defines these codes. The detailed stage counts are in [`filter_counts.csv`](../data/metadata/filter_counts.csv); source URLs and file hashes are in [`loan_level_source_manifest.json`](../data/metadata/loan_level_source_manifest.json).

| Client | Reporting LEI | Final records | Approved | Denied | Denial rate |
| --- | --- | ---: | ---: | ---: | ---: |
| United Wholesale Mortgage (United Shore Financial Services) | `549300HW662MN1WU8550` | 34,045 | 30,914 | 3,131 | 9.20% |
| Rocket Mortgage | `549300FGXN1K3HLB1R50` | 18,344 | 15,848 | 2,496 | 13.61% |
| JPMorgan Chase | `7H6GLXDRUGQFU57RNE97` | 6,450 | 5,789 | 661 | 10.25% |
| Wells Fargo | `KB1H1DSPRFMYMCUFXT09` | 5,315 | 4,666 | 649 | 12.21% |
| Bank of America | `B4TYDEB6GKMZO031MB27` | 5,108 | 4,460 | 648 | 12.69% |
| **Total** | | **69,262** | **61,677** | **7,585** | **10.95%** |

The lenders also differ in loan-type mix. For example, conventional loans form most of JPMorgan Chase, Wells Fargo, and Bank of America records in this cohort, while United Wholesale Mortgage and Rocket Mortgage have larger FHA and VA shares. This gives observed non-IID client data without artificial repartitioning. These differences describe applications reported by the selected lenders; they do not establish why their decisions differ.

## Field decision

The primary model and LLM prompt use the same seven fields at every client:

`loan_amount`, `income`, `loan_type`, `preapproval`, `total_units`, `loan_term`, `conforming_loan_limit`.

All seven fields are present in every file. Across lenders and outcomes, their maximum missing rate is **3.18%** and maximum approval-versus-denial missingness gap is **1.52 percentage points**, both below the prespecified 5% and 2-point gates. `income` is the only primary field with material missingness. The model's imputation values will be fitted using training data only.

The three underwriting fields below are excluded from the primary comparison because missingness differs by outcome at some lenders:

| Field | Largest missingness gap between approved and denied records | Primary decision |
| --- | ---: | --- |
| `property_value` | 4.88 percentage points | Withheld |
| `loan_to_value_ratio` | 9.51 percentage points | Withheld |
| `debt_to_income_ratio` | 3.73 percentage points | Withheld |

These fields may be used in a **separate sensitivity analysis**. The download's column name `loan_to_value_ratio` corresponds to the combined loan-to-value concept in the public field dictionary. Fields that reveal the decision or follow it, including denial reasons and pricing or purchaser fields, are excluded from both the model and LLM prompt. Race, ethnicity, sex, and age are reserved for descriptive auditing only.

## Split and reproducibility

Each client has stratified 70% training, 15% feature-selection validation, and 15% final test assignments for seeds **17, 29, and 43**. The split CSVs are under `data/processed/splits/`; [`split_manifest.json`](../data/metadata/split_manifest.json) records their hashes and links them to the frozen design and cohort files. Every experiment arm will use the same assignments for a given seed. Test rows will not enter prompt construction, feature selection, preprocessing fitting, or hyperparameter decisions.

## Limits to carry into the report

- The public HMDA files have privacy modifications. Simulating clients on one computer does not demonstrate protection between real institutions.
- HMDA does not provide a public identifier that lets us reliably detect whether the same underlying applicant or transaction appears at multiple lenders. The split is at the reported record level.
- Application and lender populations differ. Predictive comparisons describe the selected 2024 cohort and should not be read as a comparison of lending fairness or underwriting quality.
- Some HMDA values describe the terms of a completed loan for originations and the requested terms for other applications. In particular, `loan_amount` can have this timing difference. The primary task is therefore a retrospective classification of reported outcomes. A later sensitivity check should remove potentially revised terms, including `loan_amount` and `loan_term`, to test their influence.
- The local LLM model and hardware fit are Week 3 decisions. Week 1 uses no LLM output or test-set performance.
