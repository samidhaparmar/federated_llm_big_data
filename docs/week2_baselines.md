# Week 2 | Historical mortgage decisions

The centralized reference had higher mean validation AUROC on all three splits. Each lender contributes equally to the mean within a seed. The last row averages the three seeds.

| Seed | Centralized C0 | FedAvg F0 | F0 minus C0 |
|---|---:|---:|---:|
| 17 | 0.68231 | 0.65061 | −0.03169 |
| 29 | 0.68498 | 0.64592 | −0.03906 |
| 43 | 0.69236 | 0.66315 | −0.02922 |
| Mean | 0.68655 | 0.65323 | −0.03332 |

Mean average precision was 0.3229 for C0 and 0.2745 for F0. At a fixed probability cutoff of 0.5, denial F1 was 0.0274 and 0.0074 respectively. Balanced accuracy stayed close to 0.50 for both. The models show some ability to rank outcomes but miss most denials at this cutoff. The cutoff is descriptive. Any final threshold must be chosen on validation data. No test predictions were produced.

## Experimental conditions

The seven frozen fields become 17 columns using fixed category lists and three numeric transformations. For each seed, imputation uses the weighted median of lender training medians, weighted by observed counts. This approximates a pooled median. Each client applies an inverse hyperbolic sine transformation to handle skew and negative income. Training counts, sums and squared sums determine shared scaling. Both baselines use the same prepared arrays and seed-specific initial weights.

C0 pools training rows for 20 epochs. F0 runs five sequential clients in one Jupyter process using Flower 1.47.0 FedAvg for 20 rounds, one local epoch per round. Both use a PyTorch linear logit with unweighted binary cross entropy, SGD, batch size 512, learning rate 0.05 and weight decay 0.0001. Equal passes over the data still produce different optimization paths because each lender takes a different number of minibatch steps before averaging. The observed gap cannot be attributed solely to lender heterogeneity.

## Verification and cost

Every round passed an independent check against the example-weighted average of the five updates. Replaying C0 reproduced its per-lender validation scores. The simulation exchanges 18 float32 parameters in each direction per lender per round, or 14,400 model bytes per seed. This estimate excludes transport overhead, metrics, preprocessing and evaluation. Notebook 04 records the JSON size of the local preprocessing summaries separately. Round timings include verification and may include first-run initialization.

See [lender scores](../results/week2/validation_by_lender.csv), [seed means](../results/week2/validation_by_seed.csv) and [round logs](../results/week2/fedavg_rounds.csv).
