# First-run pass rates

| Set | Slice | Pass rate | Passed case IDs | Failed case IDs |
|---|---|---:|---|---|
| Baseline (`data/transcripts/`) | Overall | 9/12 (75%) | 183, 236, 379, 506, 638, 702, 725, 796, 1514 | 878, 998, 1346 |
| Baseline (`data/transcripts/`) | Dev | 6/9 (66.7%) | 183, 236, 379, 638, 702, 725 | 878, 998, 1346 |
| Baseline (`data/transcripts/`) | Held-out | 3/3 (100%) | 506, 796, 1514 | none |
| Candidate (`data/after/`) | Overall | 6/12 (50%) | 379, 506, 638, 702, 725, 1514 | 183, 236, 796, 878, 998, 1346 |
| Candidate (`data/after/`) | Dev | 4/9 (44.4%) | 379, 638, 702, 725 | 183, 236, 878, 998, 1346 |
| Candidate (`data/after/`) | Held-out | 2/3 (66.7%) | 506, 1514 | 796 |

Each result uses run 1 (`<case-id>-1.json`) and passes only when all six deterministic checks pass.
