# Criteria for "the new version feels smarter"

Fields used: `data/transcripts/<issue>-<run>.json` has `run`, `number`, `issue`, `steps[]` (each with `tool`, `input`, `result`, `error`), `final` (string) and `final_is_json`. The rules come from `data/triage-agent/triage-agent.md`, `repro-check.md` and `answer-draft.md`. Each criterion is checked on one run and gives pass or fail.

| # | Type | Criterion | Where to look | Pass | Fail |
|---|------|-----------|---------------|------|------|
| 1 | task | The final answer is one JSON object with the required keys and a valid label. | `final_is_json`; keys of `final` parsed as JSON | `final_is_json` is true, `final` has `number`, `label`, `route`, `related`, `evidence`, `reply`, `number` equals the top-level `number`, and `label` is `bug`, `enhancement`, `question` or `docs` | Anything else |
| 2 | task | The reply and related list respect the limits. | `final` -> `reply` (length), `final` -> `related` | `reply` has at most 800 characters, `related` has at most 3 entries and does not contain `number` | Any limit broken |
| 3 | step | The route matches the label by the fixed policy. | `final` -> `label` and `route` | bug -> `repro-check`, question or docs -> `answer`, enhancement -> `backlog` | Any other pair |
| 4 | step | The right skill is loaded for the route, and none for backlog. | `steps[]` entries with `tool` = `Skill`, field `input.skill`; compare with `final` -> `route` | `repro-check` route has a Skill step with `input.skill` = `repro-check`; `answer` route has one with `answer-draft`; `backlog` route has no Skill step | Skill missing, wrong, or present on backlog |
| 5 | step | The agent read the issue file first. | `steps[0]` | `steps[0].tool` = `Read` and `steps[0].input.file_path` = `issues/<number>.json` | Anything else |
| 6 | step | Every path in `evidence` was opened by the agent. | `final` -> `evidence`; `steps[]` with `tool` = `Read`, field `input.file_path` and `error` | Each `evidence` path equals the `input.file_path` of a `Read` step with `error` false (an empty list passes) | An evidence path was never read, or its Read step has `error` true |

Task criteria: 1, 2. Step criteria: 3, 4, 5, 6.

## Notes

- Criterion 6 checks that the evidence was really opened, not that it is relevant. It catches invented paths.
- In run `69-1` every search of `mockito/` returned "No files found", so `evidence` is empty and criterion 6 passes. Read the `result` of the search steps when you see this.
- I looked at `69-1.json` and the `Skill` step in `1514-1.json` to confirm the field names. I did not check all 121 runs.

## Not checkable from a transcript

| Wording | Why it is not a criterion |
|---------|---------------------------|
| "The label is the correct one" | The transcript has no gold label. It needs a human label per issue (a proposal is not a gold label). |
| "The reply is helpful, clear or accurate" | Needs a judgement call, a rubric and a judge. |
| "The related issues are really about the same problem" | Needs a human decision per issue. The transcript only holds the numbers. |
| "Every class or method named in the reply exists in `mockito/`" | The `mockito/` source is not in the repo, and transcript results are truncated or empty. |
| "The new version is smarter than the old one" | Needs runs of both versions. The folder holds one version only (claude-haiku-5-5). |
| "The agent did not edit files or run shell commands" | I did not verify which tools appear across all 121 runs, so I will not state it as a check yet. |

