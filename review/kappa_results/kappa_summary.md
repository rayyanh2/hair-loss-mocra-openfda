# Kappa validation results

Source: kappa_ratings.csv. Dictionary hash 8c90d705513a, unchanged since the key was frozen.

## Sample (unweighted): describes these 250 names only

- Agreement: 207 of 250, 82.8% (Wilson 95% CI, 77.6-87.0)
- Chance agreement: 20.6%
- Cohen κ: 0.783. Stratified bootstrap 95% CI, 0.743-0.819 (reported). Analytic SE 0.028, 95% CI, 0.728-0.839 (assumes simple random sampling)

## Weighted to the sampled strata

Covers 9,521 of 11,099 names in nontalc reports. Kish design effect 2.21, effective sample size 113.

| Target | Agreement | κ (stratified bootstrap 95% CI) |
|---|---|---|
| Names (primary) | 78.2% (Wilson on effective n, 69.7-84.8) | 0.719 (0.641-0.787) |
| Report mentions (secondary) | 87.0% (bootstrap, 82.3-89.8) | 0.815 (0.751-0.855) |

Weighting changed agreement by -4.6 points and κ by -0.064.

## Agreement by stratum

| Stratum | Sampled of frame | Weight | Agreed | Agreement (95% CI) |
|---|---|---|---|---|
| skin_care | 20 of 3025 | 151.2 | 17 | 85.0% (64.0-94.8) |
| multiple_rule_names | 30 of 2574 | 85.8 | 27 | 90.0% (74.4-96.5) |
| hair_care | 80 of 2234 | 27.9 | 76 | 95.0% (87.8-98.0) |
| unclassified | 30 of 1323 | 44.1 | 2 | 6.7% (1.8-21.3) |
| hair_dye_bleach | 50 of 235 | 4.7 | 46 | 92.0% (81.2-96.8) |
| hair_relaxer_straightener | 40 of 130 | 3.2 | 39 | 97.5% (87.1-99.6) |

## Agreement by category

| Category | Dictionary n | Human n | Both | Positive agreement | One-vs-rest κ | Note |
|---|---|---|---|---|---|---|
| deodorant | 1 | 1 | 1 | 100.0% | 1.00 | Too few to interpret |
| depilatory | 2 | 2 | 2 | 100.0% | 1.00 | Too few to interpret |
| eye_lash_brow | 2 | 4 | 2 | 66.7% | 0.66 | Too few to interpret |
| fragrance | 1 | 0 | 0 | 0.0% | -0.00 | Too few to interpret |
| hair_care | 86 | 84 | 82 | 96.5% | 0.95 |  |
| hair_dye_bleach | 54 | 53 | 50 | 93.5% | 0.92 |  |
| hair_relaxer_straightener | 41 | 42 | 40 | 96.4% | 0.96 |  |
| lip | 7 | 9 | 7 | 87.5% | 0.87 | Too few to interpret |
| makeup | 1 | 1 | 0 | 0.0% | -0.00 | Too few to interpret |
| nail | 1 | 1 | 1 | 100.0% | 1.00 | Too few to interpret |
| oral | 0 | 1 | 0 | 0.0% | -0.00 | Too few to interpret |
| skin_care | 22 | 32 | 19 | 70.4% | 0.67 |  |
| skin_lightening | 0 | 4 | 0 | 0.0% | -0.00 | Too few to interpret |
| supplement_or_drug | 0 | 3 | 0 | 0.0% | -0.00 | Too few to interpret |
| talc_powder | 0 | 1 | 0 | 0.0% | -0.00 | Too few to interpret |
| tattoo_henna | 2 | 2 | 1 | 50.0% | 0.50 | Too few to interpret |
| unclassified | 30 | 10 | 2 | 10.0% | 0.04 |  |

## Disagreements

43 names are in `disagreements_for_adjudication.csv`. Adjudication does not change the κ above, and the dictionary stays frozen.

## Sentences

**Results:** The dictionary and reviewer agreed on 207 of 250 names (82.8%; κ = 0.78 [95% CI, 0.74-0.82]); weighted to stratum sizes, agreement was 78.2% (95% CI, 69.7-84.8) and κ was 0.72 (95% CI, 0.64-0.79).

**Compact, for the Methods parenthesis:** (κ = 0.78 [95% CI, 0.74-0.82]; weighted agreement, 78.2%)

## Check before reporting

- In the five single-category strata, the dictionary label is constant, so stratum agreement is the precision of that label. κ reflects differences across strata.
- Weighted results describe the sampled strata only. They say nothing about strata with no sampled names, or about talc-only names.
