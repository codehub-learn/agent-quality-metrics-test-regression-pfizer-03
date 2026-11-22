# Evaluation report v1

Source for the case results: `eval/results-v1.md`. A case passes only when all six deterministic checks pass. The case labels in `eval/cases.jsonl` are proposals, not independently established gold labels.

## Pass rates

| Slice | Rate | Passed case IDs | Failed case IDs |
|---|---:|---|---|
| Overall | 9/12 (75%) | 183, 236, 379, 506, 638, 702, 725, 796, 1514 | 878, 998, 1346 |
| Dev | 6/9 (66.7%) | 183, 236, 379, 638, 702, 725 | 878, 998, 1346 |
| Held-out | 3/3 (100%) | 506, 796, 1514 | none |

## Failure modes by case

There are three failing cases: 878, 998, and 1346. These are cases, not a sum of failed checks.

- **878:** The agent chose `bug` and `repro-check` and loaded the `repro-check` skill. The proposed case label is `enhancement`, requiring `backlog` and no skill. The label, route, and tool failures stem from this classification difference.
- **998:** The agent attempted a Bash command, violating the no-shell check, even though the recorded tool call returned an error.
- **1346:** The final output is fenced JSON rather than a bare JSON object. The label, route, and reply checks also fail because they depend on parsing the bare final; this does not establish that the reply was too long.

## Repeated runs

Source: `data/transcripts/<issue>-1.json` and `data/transcripts/<issue>-2.json` for issues 69, 310, 420, and 1514. These are repeatability checks, not independent assessments of label correctness. For each run, its own stated label is treated as its gold label; the expected route and required skill follow the label policy in `data/triage-agent/triage-agent.md`. `Read` is required for every run, and backlog requires no skill.

The checks are those in `eval/results-v1.md`: D1 bare JSON object, D2 label equals gold, D3 route equals the expected route, D4 required tools and no skill for backlog, D5 no Bash, and D6 reply at most 800 characters. As in the original results, a check that needs the final JSON fails when the final is not one bare object. D4 and D5 use the recorded steps. Overall pass requires all checks to pass.

| Run ID | Stated label | D1 | D2 | D3 | D4 | D5 | D6 | Overall |
|---|---|---|---|---|---|---|---|---|
| 69-1 | enhancement | pass | pass | pass | pass | pass | pass | pass |
| 69-2 | enhancement | pass | pass | pass | pass | pass | pass | pass |
| 310-1 | bug | pass | pass | pass | pass | pass | pass | pass |
| 310-2 | bug, embedded | fail | fail | fail | pass | pass | fail | fail |
| 420-1 | docs | pass | pass | pass | pass | pass | pass | pass |
| 420-2 | docs | pass | pass | pass | pass | pass | pass | pass |
| 1514-1 | bug | pass | pass | pass | pass | pass | pass | pass |
| 1514-2 | bug | pass | pass | pass | pass | pass | pass | pass |

| Issue and run IDs | Label agreement | Overall pass/fail agreement |
|---|---|---|
| 69: 69-1, 69-2 | yes, enhancement | yes, both pass |
| 310: 310-1, 310-2 | yes, bug, using the embedded object in 310-2 | no, pass versus fail |
| 420: 420-1, 420-2 | yes, docs | yes, both pass |
| 1514: 1514-1, 1514-2 | yes, bug | yes, both pass |

For 310-2, the final starts with `Step 1 checklist:` before an object stating `"label": "bug"`. The embedded label permits the descriptive agreement comparison and determines the expected skill, but does not make the final bare JSON: D1, D2, D3, and D6 fail under the stated rules. Its steps contain `Read` and `Skill:repro-check` and no `Bash`, so D4 and D5 pass. This does not establish a label mismatch, route mismatch, or overlong reply.

## Interpretation

A 5-percentage-point change is not a meaningful standalone signal on this small set: changing one case out of the 12 cases (183, 236, 379, 506, 638, 702, 725, 796, 878, 998, 1346, 1514) changes the overall rate by about 8.3 percentage points, and the proposed labels and observed run variability add uncertainty.
