# Week 3 | Feature generation and selection

We ask whether an expression that looks useful to one institution also helps the others predict recorded denials. Notebook 06 generates candidates. Notebook 07 measures their usefulness on validation rows. The held-out test sets remain reserved for Week 4.

## How to read the results

- [Feature catalogue](../results/week3/feature_catalogue.csv) has one row per proposal. Filter by `origin` and `seed` for one run. The same formula always has the same feature ID. The fields, units and semantic description are derived directly from the expression. The raw model rationale and a separate analyst hypothesis are retained for review.
- [Client scores](../results/week3/client_scores.csv) has one row per split, formula and evaluating lender. Join on `seed` and `expression` to see all five evaluations of a proposal. A missing gain means the status column explains why the column was rejected.
- [Ranking](../results/week3/ranking.csv) records the mean, standard deviation, worst gain and number of lenders with positive gains. Only formulas valid at all five institutions receive a global rank.
- [Ordered feature sets](../results/week3/selected_features.json) contains one F2 list and five alternative F3 lists per split. Each F3 run uses **one** origin's ordered list at **all five** lenders. Mixing the five lists in a single run would average weights for unrelated inputs.
- [Generation summary](../results/week3/generation_summary.csv) measures overlap, runtime and estimated communication. [Protocol](../results/week3/protocol.json) records model identity, sampling and the symbol dictionary.

## Implementation decisions

We chose a compact [Qwen3 0.6B model](https://huggingface.co/Qwen/Qwen3-0.6B-GGUF) for local inference. Each lender receives a common schema and its own training quartiles, rounded missing percentages and category shares for categories reaching 5%. The model chooses ten distinct expressions per split from 58 permitted constructions. This constrained search limits novelty. The model supplies the economic hypothesis, while deterministic code supplies the mathematical expansion, fields, units and description for consistency. No generated Python runs.

Sampling seeds match across lenders within a split. The split and sampling seeds both change between runs, so variation across splits cannot be attributed solely to different training rows. Local caching avoids repeated inference. The proposal archive allows exact replay of the scoring inputs even if another machine samples different tokens.

For screening, each lender fits regularized logistic regression on the 17 original columns and then refits with each candidate separately. The gain equals augmented validation AUROC minus baseline validation AUROC. Numeric inputs use Week 2 imputation. Ratios with nonpositive denominators are missing. At least 95% of training values must be finite. The lender fills remaining gaps with its training median and standardizes with training moments. Constant training columns fail screening.

F2 ranks by equal-lender mean gain, breaking ties by positive support, worst gain and then expression. F3 ranks the origin's own proposals using only its scores. Both take five, even when some gains are small or negative. This comparison tests a fixed feature budget. Validation reuse can inflate apparent benefits, and correlated features may add little when trained together.

## Privacy and accounting

The simulation counts compact JSON bytes for formula uploads, the deduplicated broadcast, score replies and the F2 list broadcast. It excludes transport headers, model download, F3 alternatives and subsequent FedAvg traffic. Token counts include repeated prompt context. Generation timing sums original inference calls, excluding model loading. Screening timing includes input checks and local model fits.

The simulated coordinator receives expressions and gains or a missing-value marker. The research files also preserve institution identities, timings and model explanations for audit. These diagnostics are more detailed than the coordinator messages. Summaries can reveal portfolio composition, formulas can reflect local practice, and repeated validation scores may reveal properties of small groups. Keep the prompt cache local and review model text before distributing results. No differential privacy, secure aggregation or process isolation is claimed.

## Results from the local run

| Split seed | Unique out of 50 | Valid at all five | Improved at 3+ and valid at all | Mean pairwise Jaccard | Selection bytes |
|---|---:|---:|---:|---:|---:|
| 17 | 15 | 10 | 4 | 0.733 | 5,300 |
| 29 | 12 | 8 | 2 | 0.794 | 4,468 |
| 43 | 12 | 8 | 3 | 0.858 | 4,515 |

The model generated 150 proposals in 226.5 seconds, using 93,980 tokens including prompts. Screening took 9.5 seconds. Each of 39 distinct formula–split pairs was evaluated at five lenders. Of 195 evaluations, 169 were usable and 26 produced constant training columns. Among the 150 proposals, 130 were usable at their own origin.

All 17 unique formulas were interactions. Shared prompts, matched sampling seeds and a small grammar could explain much of the overlap. Agreement alone gives little evidence of economic usefulness.

### Interpretation of the shared selections

Three interactions appeared in all three F2 lists. Each multiplies a numeric value by an indicator, giving a logistic model a separate slope for a subgroup.

| Feature | What it tests | Mean AUROC change by seed 17 / 29 / 43 |
|---|---|---|
| Loan amount × multiple units | Does the association with loan size differ when the property includes more than one dwelling? | +0.000203 / +0.000752 / +0.000263 |
| Loan amount × FHA | Does the association with loan size vary for FHA applications? | +0.000482 / −0.000417 / −0.000010 |
| Unit count × FHA | Does the association with property size in dwelling units differ for FHA applications? | −0.000178 / −0.000147 / +0.000052 |

Loan amount × multiple units improved validation AUROC at four, five and four lenders respectively. The other two repeated selections changed sign. The largest single mean gain was +0.002534 for loan amount × nonconforming status on seed 43. The same interaction lost 0.002203 on seed 17. Five of the 15 selected positions had negative mean gains because we retained the prespecified five-feature budget. We should compare the full lists to F0 and F1 before drawing conclusions.

### Review of model explanations

The catalogue flags 114 of 150 explanations as potentially truncated because they reached a length limit or lacked a final period. Reaching a limit can also coincide with a complete sentence. In one example the model described a property with 1,000 units, outside the one-to-four-unit cohort. It also treated indicator codes as ordered quantities. For interpretation, use the actual formulas and the separate analyst hypotheses. Model prose never determines rank. A future study could request shorter rationales or use a larger local model, keeping this run intact as a reference.
