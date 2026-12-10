# Parlons evals

A hand-graded evaluation of the AI tutor in **Parlons**, a voice-first French tutor I built (https://ai-parlez-moi.lovable.app). I expected to improve correction accuracy. The eval showed accuracy was already at ceiling, and the real problems were in how the tutor talks: the spoken reply skipped corrections, explanations leaned on jargon, and the tutor "corrected" normal casual French. This repo holds the test sets, scoring rules, every run's raw output, and the results.

The app code is private. The tutor prompts are described in plain words in the change log but not published.

![Held-out results](charts/c4_heldout_v1_v2.png)

## Headline result

On 10 held-out sentences never used for tuning (5 with one error, 5 correct), v1 against v2:

| Metric | v1 | v2 |
| --- | --- | --- |
| Errors caught | 5 / 5 | 5 / 5 |
| False corrections | 0 / 5 | 0 / 5 |
| Fix said aloud in the spoken reply | 3 / 5 (60%) | 5 / 5 (100%) |
| Explanation clarity (1 to 3) | 2.4 | 3.0 |
| Tokens per turn | 281 | 468 |

494 graded model responses across 6 configurations, 8 to 10 Dec 2026.

## How it works

![Eval loop](charts/d1_eval_loop.png)

- **Harness:** an owner-only page in the app sends each test sentence through the same tutor function the app uses, single turn, in Correct Me mode, and exports a CSV with the spoken reply, structured corrections, tokens and latency per model call.
- **Model:** gemini-3-flash-preview through the Lovable AI gateway.
- **Test sets (82 unique cases):** see `test-sets/`.

| Set | Size | Purpose | Used |
| --- | --- | --- | --- |
| Main 30 | 20 errors, 10 correct | Core grammar errors at A2 to B1 | Every version |
| Hard 14 | 7 errors, 7 correct | Spoken-style input, B1 errors, a two-error sentence, traps | Every version |
| Spoken 20 | 8 errors, 12 correct | Normal casual French that must not be corrected | From v1.2 |
| Held-out 10 | 5 errors, 5 correct | Honest before and after | v1 and v2 only |
| Spoken held-out 8 | 3 errors, 5 correct | Unseen casual French | Twice only |

- **Scoring:** rules written before results, in `SCORING_RULES.md`. Pre-scored by Claude from the CSVs, reviewed by me.
- **Changes:** one per version, each rerun on every tuning set. See `CHANGELOG.md`.

## What the eval found

![What went wrong at v1](charts/c5_v1_failure_types.png)

1. **Accuracy was at ceiling.** v1 caught 27 of 27 errors on the main and hard sets, identical across two runs.
2. **The spoken reply skipped the fix** on 9 of 27 errors at v1. Fixed by v1.1: 100% from then on.
3. **Explanations leaned on jargon** (auxiliary, subjunctive mood, partitive). v1.2 removed it but made some explanations vague.
4. **The tutor over-corrected casual French**, and repeated correct sentences back more formally. v1.3 cut this from 5 of 19 to 2 of 19 correct casual sentences.
5. **A fix that sounded right made things worse.** v1.3.1 made the tutor echo sentences in the first person (5 to 12 of 20) and was reverted.
6. **The root cause was architectural.** The spoken reply and the corrections come from two parallel model calls that never see each other's output.

![Two calls vs merged](charts/d2_architecture.png)

## Two calls vs one merged call

![Comparison](charts/c3_two_call_vs_merged.png)

| Metric (64 cases: 35 errors, 29 correct) | Two-call v1.3 | Merged | Merged + M4 |
| --- | --- | --- | --- |
| Errors caught | 35 / 35 | 33 / 35 | 34 / 35 |
| False corrections | 2 / 29 | 0 / 29 | 1 / 29 |
| Recasts in the first person | 7 / 35 | 1 / 35 | 1 / 35 |
| Voice and chip disagree | 2 / 35 | 0 / 35 | 0 / 35 |
| Tokens per turn | 475 | 510 | 552 |
| Median latency | 1.15 s | 1.22 s | 1.23 s |

Before the deciding run I set a rule: the merged design ships only if it catches 35 of 35 with no new false corrections. It caught 34, so the two-call design was frozen as v2. The merged call stays a documented candidate: it fixed the consistency problems in both runs.

## Cost

![Tokens per turn](charts/c2_tokens_by_config.png)

Every instruction added to a prompt is resent on every call, so tokens per turn rose from about 290 to about 475. Accepted for a personal-use app; prompt compression and caching are next.

## Limits

- One grader, and Claude pre-scored most runs; I reviewed the first run line by line.
- Test sets were written with Claude and have not been checked by a native speaker.
- Single-turn text only: no speech-to-text errors, no long conversations.
- One run per configuration. The same prompt flipped one or two cases between runs, so one-case differences are within noise.
- Small held-out sets (10 and 8 cases).

## Repo contents

- `test-sets/`: the five test sets (id, type, what it tests, sentence, expected correction, notes).
- `SCORING_RULES.md`: how every response was scored.
- `CHANGELOG.md`: each version, what changed, why, and the outcome.
- `results/runs/`: the raw CSV from every run, numbered in the order they were run.
- `results/metrics.csv`: every metric per configuration and test set.
- `results/scored-workbook.xlsx`: every case, reply and score, with the change log.
- `charts/`: charts and diagrams (SVG and PNG).

## Next

Run both designs three times each before deciding whether the merged call ships; compress the prompts; test real speech and longer conversations; get a native-speaker check of the test sets.

## Licence

MIT. Built by Aalisha Padhy.
