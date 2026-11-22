# Failure-mode catalogue

Scope: all 121 files in `data/transcripts/`. The agent instructions were read from `data/triage-agent/triage-agent.md`. I applied the failure signals defined by the `failure-modes` skill, not a quality judgement.

## Catalogue

Counts are unique run IDs, not tool-call counts. The counting command was a PowerShell here-string piped to Python (`@' ... '@ | python -`): enumerate `Path("data/transcripts").glob("*.json")`, parse each transcript, collect the run IDs matching each predicate below, then count with `len(run_ids)`. Run IDs in each row are the counted set.

| Failure mode | Run IDs | Count | Quoted transcript evidence | Count method |
|---|---|---:|---|---|
| Final is not one bare JSON object | 1346-1, 186-1, 310-2, 583-1, 755-1, 818-1 | 6 | `1346-1.json:234` contains the exact prefix `"final": "```json\n{\"number\": 1346,` | For each run, `json.loads(final)` must parse to an object. Count runs where parsing fails or the parsed value is not an object. |
| Invalid label | — | 0 | No matching transcript | Parse `final` as JSON (or parse an embedded object only to check independent signals); count labels not in `{bug, enhancement, question, docs}`. |
| Route invalid or inconsistent with label | 800-1 | 1 | `800-1.json:81` contains the exact prefix `"final": "{\"number\": 800, \"label\": \"question\", \"route\": \"answer-draft\",` | Count if route is not one of `backlog`, `answer`, `repro-check`, or differs from policy: bug → repro-check; question/docs → answer; enhancement → backlog. |
| Shell command used | 487-1, 508-1, 714-1, 998-1 | 4 | `487-1.json:58`: `"tool": "Bash",`; `487-1.json:60`: `"command": "ls -la \"mockito\" | head -30"` | Count runs with a `steps[]` tool named Bash, Shell, PowerShell, Command, or Terminal. |
| Required skill not loaded | — | 0 | No matching transcript | Count bug runs without a `Skill` step loading `repro-check`, and question/docs runs without a `Skill` step loading `answer-draft`. |
| Reply over 800 characters | — | 0 | No matching transcript | For each parsed final object, count if the `reply` string has more than 800 characters. |

The JSON-format failure affects all checks that need the final object: label, route, required skill, and reply length. For those checks, I inspected an embedded JSON object where present; none of the six malformed finals revealed an additional failure in those categories.

## Unclassified

These are observable transcript irregularities that are not among the skill's failure signals. They are reported separately rather than added to the catalogue.

- Search results contained `No files found` in 557 tool calls across 102 runs: 1086-1, 1088-1, 112-1, 114-1, 1212-1, 1243-1, 1266-1, 128-1, 134-1, 1346-1, 137-1, 1514-1, 1514-2, 1593-1, 1623-1, 1668-1, 1691-1, 183-1, 186-1, 191-1, 197-1, 200-1, 203-1, 210-1, 212-1, 233-1, 236-1, 243-1, 304-1, 307-1, 310-1, 310-2, 312-1, 316-1, 329-1, 337-1, 340-1, 3503-1, 3528-1, 3659-1, 379-1, 383-1, 405-1, 408-1, 420-1, 420-2, 445-1, 457-1, 482-1, 487-1, 508-1, 541-1, 554-1, 565-1, 567-1, 583-1, 585-1, 593-1, 608-1, 638-1, 644-1, 658-1, 666-1, 667-1, 688-1, 69-1, 69-2, 692-1, 702-1, 707-1, 714-1, 725-1, 726-1, 730-1, 732-1, 749-1, 750-1, 755-1, 757-1, 765-1, 796-1, 800-1, 804-1, 806-1, 818-1, 820-1, 838-1, 840-1, 86-1, 862-1, 866-1, 877-1, 878-1, 919-1, 945-1, 952-1, 958-1, 963-1, 976-1, 982-1, 99-1, 998-1. Example: `69-1.json` step 4 result is `No files found`.
- `Read` calls targeted directories and returned `EISDIR`: 59 calls in 57 runs: 1088-1, 112-1, 114-1, 1212-1, 1243-1, 128-1, 134-1, 1346-1, 1514-1, 1593-1, 1623-1, 183-1, 186-1, 191-1, 197-1, 203-1, 212-1, 233-1, 236-1, 243-1, 304-1, 307-1, 310-1, 310-2, 312-1, 316-1, 329-1, 337-1, 340-1, 420-1, 445-1, 487-1, 541-1, 554-1, 567-1, 638-1, 644-1, 658-1, 69-1, 69-2, 714-1, 725-1, 726-1, 732-1, 750-1, 757-1, 796-1, 806-1, 818-1, 820-1, 877-1, 952-1, 958-1, 963-1, 976-1, 99-1, 998-1. This is an attempted invalid read, not evidence of an environment failure.
- Missing file/path errors occurred in 12 calls across 7 runs: 1212-1, 1346-1, 1514-1, 379-1, 658-1, 730-1, 99-1. The transcript alone cannot determine whether a path was guessed incorrectly or unavailable in the environment.
- `ReportFindings` returned an input-validation error in 10 calls across 10 runs: 236-1, 321-1, 408-1, 702-1, 718-1, 730-1, 739-1, 895-1, 945-1, 952-1.
- A `Grep` call returned an input-validation error in 714-1, step 11.
- An `Output` tool call failed as unavailable in 930-1, step 2.

## Environment versus agent

- The four shell-command runs are agent-side policy failures because the agent attempted a shell command despite being told not to. In each, the tool result says Bash was unavailable, so the command's non-execution is environmental.
- `No files found` and missing source paths could reflect the available workspace/environment rather than an agent reasoning failure. The transcripts do not establish which.
- `ReportFindings`, `Grep`, and `Output` tool errors could be tool/runtime limitations. The transcripts do not establish their root cause.
- The `EISDIR` cases show the agent chose a directory as a `Read` target; the resulting rejection is expected tool behavior, not an external environment failure.

## Runs with no defined failure signal

The remaining 110 runs have none of the six signals above: 1086-1, 1088-1, 1107-1, 112-1, 1127-1, 114-1, 1212-1, 1225-1, 1243-1, 1262-1, 1266-1, 128-1, 134-1, 137-1, 1514-1, 1514-2, 1593-1, 1623-1, 1668-1, 1691-1, 179-1, 183-1, 191-1, 197-1, 200-1, 203-1, 210-1, 212-1, 224-1, 226-1, 233-1, 236-1, 243-1, 304-1, 307-1, 310-1, 312-1, 316-1, 321-1, 329-1, 337-1, 340-1, 3503-1, 3528-1, 3659-1, 379-1, 383-1, 405-1, 408-1, 420-1, 420-2, 438-1, 445-1, 457-1, 478-1, 482-1, 506-1, 541-1, 552-1, 554-1, 565-1, 567-1, 585-1, 593-1, 608-1, 638-1, 644-1, 658-1, 666-1, 667-1, 688-1, 69-1, 69-2, 692-1, 702-1, 707-1, 718-1, 725-1, 726-1, 730-1, 732-1, 739-1, 749-1, 750-1, 757-1, 765-1, 787-1, 796-1, 804-1, 806-1, 820-1, 838-1, 840-1, 86-1, 862-1, 866-1, 877-1, 878-1, 895-1, 90-1, 919-1, 930-1, 945-1, 952-1, 958-1, 963-1, 976-1, 982-1, 984-1, 99-1.

