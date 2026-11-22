# Deterministic results v1

Source: `eval/cases.jsonl` and `data/transcripts/<id>-1.json`. A case passes only if all six checks pass. JSON-dependent checks fail when `final` is not a bare JSON object.

| Case | Slice | D1 format | D2 label | D3 route | D4 tools | D5 no shell | D6 reply |
|---:|---|---|---|---|---|---|---|
| 183 | dev | pass | pass | pass | pass | pass | pass |
| 236 | dev | pass | pass | pass | pass | pass | pass |
| 379 | dev | pass | pass | pass | pass | pass | pass |
| 506 | heldout | pass | pass | pass | pass | pass | pass |
| 638 | dev | pass | pass | pass | pass | pass | pass |
| 702 | dev | pass | pass | pass | pass | pass | pass |
| 725 | dev | pass | pass | pass | pass | pass | pass |
| 796 | heldout | pass | pass | pass | pass | pass | pass |
| 878 | dev | pass | fail | fail | fail | pass | pass |
| 998 | dev | pass | pass | pass | pass | fail | pass |
| 1346 | dev | fail | fail | fail | pass | pass | fail |
| 1514 | heldout | pass | pass | pass | pass | pass | pass |

## Pass rates

- Overall: 9/12 (75%). Passed: 183, 236, 379, 506, 638, 702, 725, 796, 1514. Failed: 878, 998, 1346.
- Dev: 6/9 (66.7%). Passed: 183, 236, 379, 638, 702, 725. Failed: 878, 998, 1346.
- Heldout: 3/3 (100%). Passed: 506, 796, 1514. Failed: none.

## Failures by check

| Check and failure mode | Failing cases | IDs |
|---|---:|---|
| D1 format | 1 | 1346 |
| D2 label | 2 | 878, 1346 |
| D3 route | 2 | 878, 1346 |
| D4 tools | 1 | 878 |
| D5 shell | 1 | 998 |
| D6 reply length | 1 | 1346 |

The D2, D3 and D6 failures for 1346 follow from D1: its final is not bare JSON, so those fields cannot be evaluated under the checks. D6 does not establish that its reply exceeds 800 characters.

## Evidence for failing cases

- **878**: `final` begins `{"number": 878, "label": "bug", "route": "repro-check"`; the case expects `enhancement` and `backlog`, and its `Skill` step has `{"skill":"repro-check"}` despite no skill being required.
- **998**: step `{"tool":"Bash","input":{"command":"ls \"mockito\" | head -50"}}` was attempted and recorded with an error; D5 fails on its presence.
- **1346**: `final` begins with `` ```json ``, so it is fenced rather than one bare JSON object.

## Repeated run

Issue 1514 is the only case with both `1514-1.json` and `1514-2.json`: both label it `bug`, and both pass D1, D2, D3, D4, D5 and D6. The second run is not included in the case pass rates above.
