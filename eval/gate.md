# Flakiness and pass-rate gates

Scoring uses the six deterministic checks D1-D6 from the eval-checks skill. A run passes only if all six checks pass. Only the 12 cases in `eval/cases.jsonl` are included; non-case transcript files are outside this calculation.

## Flaky cases

- **Baseline (`data/transcripts/`):** No flaky cases. The only eval case with multiple runs is 1514: `1514-1` pass; `1514-2` pass.
- **Candidate (`data/after/`):** Case 1346 is flaky: `1346-1` fail (D1, D2, D3, D4, D5, D6 fail); `1346-2` pass (all six checks pass). Case 1514 is repeated but not flaky: `1514-1` pass; `1514-2` pass; `1514-3` pass.

## Pass rates on non-flaky cases

Use the first run of each non-flaky case. The flaky candidate case 1346 is excluded.

| Set | Pass rate | Passed case IDs | Failed case IDs | Non-flaky denominator case IDs |
|---|---:|---|---|---|
| Baseline | 9/12 (75%) | 183, 236, 379, 506, 638, 702, 725, 796, 1514 | 878, 998, 1346 | 183, 236, 379, 506, 638, 702, 725, 796, 878, 998, 1346, 1514 |
| Candidate | 6/11 (54.5%) | 379, 506, 638, 702, 725, 1514 | 183, 236, 796, 878, 998 | 183, 236, 379, 506, 638, 702, 725, 796, 878, 998, 1514 |

## Gate results

| Gate | Baseline (9/12, 75%) | Candidate (6/11, 54.5%) |
|---:|---|---|
| 95% | Does not pass | Does not pass |
| 85% | Does not pass | Does not pass |
| 50% | Passes | Passes |

## Recommendation

Recommend an **85% gate** as a forward-looking minimum: 50% is permissive enough that the candidate's 54.5% passes despite its lower score, while 95% requires near-perfect performance on this small set. The current baseline is only 75%, so an 85% gate would block both sets and should be treated as a target after the baseline improves, not as a gate the current baseline already satisfies.
