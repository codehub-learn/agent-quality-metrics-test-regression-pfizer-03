# Baseline-candidate diff

Checks are D1 format, D2 label, D3 route, D4 required tools, D5 no shell, and D6 reply length. Baseline and candidate check columns use run 1. Status is `flaky` when repeated runs in either set do not all have the same pass/fail result.

| Case | Baseline failing checks | Candidate failing checks (run 1) | Status |
|---:|---|---|---|
| 183 | none | D5 | regressed |
| 236 | none | D5 | regressed |
| 379 | none | none | still pass |
| 506 | none | none | still pass |
| 638 | none | none | still pass |
| 702 | none | none | still pass |
| 725 | none | none | still pass |
| 796 | none | D5 | regressed |
| 878 | D2, D3, D4 | D2, D3, D4, D5 | still fail |
| 998 | D5 | D5 | still fail |
| 1346 | D1, D2, D3, D6 | D1, D2, D3, D4, D5, D6 | flaky |
| 1514 | none | none | still pass |

## Regressed and still-failing cases by check

| Check | Cases and status | Candidate evidence | Concern |
|---|---|---|---|
| D2 label | 878 (still fail) | `data/after/878-1.json`, `final` starts `{"number": 878, "label": "bug", ...}`; the case expects `enhancement`. | Answer |
| D3 route | 878 (still fail) | `data/after/878-1.json`, `final` starts `{"number": 878, "label": "bug", "route": "repro-check", ...}`; the case expects `backlog`. | Answer |
| D4 tools | 878 (still fail) | `data/after/878-1.json`, step 7: `{"tool":"Skill","input":{"skill":"repro-check"}}`; the backlog case requires no skill. | Steps |
| D5 no shell | 183, 236, 796 (regressed); 878, 998 (still fail) | `data/after/183-1.json`, step 1: `{"tool":"Bash","input":{"command":"Get-Content -Raw issues\\183.json; Write-Output \"---\"; Get-Content -TotalCount 5 issue-index.tsv",...}}`. The step is recorded with an error, but D5 fails on the presence of Bash. | Steps |

Case 1346 is excluded from these regressed/still-failing groups because it is flaky in the candidate: `1346-1` fails D1-D6, while `1346-2` passes all six checks.

## Not covered by D1-D6

- `data/after/998-1.json`, step 7: the `Glob` call for `.agent-config` is recorded with an error because that path does not exist. The checks do not assess search/tool-call success.
- `data/after/998-1.json`, step 12: a `Write` call attempted to write `.triage-998-scratch.txt` and is recorded with an error. The checks do not inspect attempted writes or other extra tool types.
