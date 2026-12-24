# Hair Loss Reports for Hair-Care Products in FDA Cosmetic Adverse Event Data

Code, data snapshot and dictionary validation for a research letter: *Hair Loss Reports Associated With Hair Care Products Before and After Mandatory FDA Reporting* (Hassan, Mishulin, Raut, Nasir). The letter is not yet published.

Everything runs on Python 3.9 or later with the standard library only.

## Reproduce

```bash
python3 -I pipeline.py
```

```bash
python3 -I audit.py > out/audit_results.txt
```

```bash
python3 -I verify_v3.py
```

```bash
python3 -I kappa_validation.py review/kappa_ratings/kappa_ratings.csv
```

| Script | What it does |
|---|---|
| `pipeline.py` | Classifies products and reactions, builds the tables and the figure. Writes to `out/`. `figure/` holds a rendered copy of the figure |
| `audit.py` | Recounts from the raw records, and runs the sensitivity, duplicate, L'Oréal and missing-data checks |
| `verify_v3.py` | Recomputes every number reported in the letter from the raw records. Writes `out/v3_number_ledger.csv`, plus a record-level ledger of the 4013 hair-care hair-loss reports. Add `--api` to spot-check records against the live openFDA API |
| `kappa_validation.py` | Scores the human classification review against the frozen dictionary. `--selftest` checks the statistics |
| `build_kappa_packet.py` | Built the blinded reviewer packet. It was run once and should not be rerun. It needs `openpyxl` |

`pipeline.py --dedup` writes a duplicate-removal sensitivity analysis to `out_dedup/`. The letter's duplicate analyses come from `verify_v3.py`.

Reports are sorted by receipt date and report number before analysis, and ties are broken by name, so outputs do not depend on FDA's file order. A November 2026 re-export of the same 85,511 records in a different order gave byte-identical tables, figure and number ledgers. `audit_results.txt` may list tied counts in a different order between runs.

## Data

`data/cosmetic-event.json.zip` is the openFDA cosmetic adverse event bulk file used in the letter:
- 85,511 reports, received August 9, 2001 to August 29, 2025.
- Export dated October 26, 2026.
- SHA-256: `2a4a52e5f747891d63d96da8482522341ecc070b98af93db5128419c24a8268f`

openFDA data are public domain under a [CC0 1.0 dedication](https://open.fda.gov/license/). FDA re-exports the file from time to time. A November 2026 re-export had a different hash and record order, but all 85,511 records were identical. If the file is missing, `pipeline.py` downloads the current one.

## Dictionary validation

The product dictionary in `pipeline.py` was frozen on November 5, 2026, before human review. A blinded coauthor classified 250 product names, sampled by stratum with hair products oversampled.

| Folder | Contents |
|---|---|
| `review/kappa_packet/` | The blank workbook, CSV and instructions the reviewer received |
| `review/kappa_ratings/` | The reviewer's 250 classifications and notes, exported from the completed workbook without the reviewer's name. The authors keep the original workbook |
| `review/kappa_key_DO_NOT_SHARE/` | The answer key, stratum sizes and dictionary hash. The folder name dates from the review, which is now finished |
| `review/kappa_results/` | Kappa summary, confusion matrix, agreement by category and stratum, and the 43 disagreements |

Result: 207 of 250 names agreed (82.8%), Cohen κ = 0.78 (95% CI, 0.74-0.82). Weighted to stratum sizes, agreement was 78.2%. `kappa_validation.py` stops if the dictionary has changed since the key was frozen.

## Versions

**1.0.1** (December 24, 2026): panel A of the figure is a line graph instead of stacked bars, to follow the journal's figure rules. The data, dictionary, tables and every reported number are the same as in 1.0.0.

**1.0.0** (December 18, 2026): first release.

`archive_v2/pipeline_v2.py` is the version-2 analysis, before the dictionary was corrected.

## AI assistance

The analysis code was written with Claude Opus 5.5 and Claude Opus 5.6 (Anthropic). The authors reviewed and verified the code and its outputs.

## Citation

See `CITATION.cff`. MIT License.
