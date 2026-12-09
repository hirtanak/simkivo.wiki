# Conversational CAE Benchmark

*Part of [Local LLM upgrade on a Mac Studio](Local-LLM-Upgrade-Benchmark) — overview, Japanese text quality and what qwen4-ja is.*

*Can an LLM run a verified simulation from a conversation? Suite core 0.2.0: CFD-CH (Laminar flow between parallel plates), CFD-CYL (2D laminar flow past a cylinder (DFG 2D-1)), ST-BEAM (Cantilever beam with an end load); OpenFOAM v2606 through the Simkivo chat tools; dialogues evaluated in Japanese and English.*

- run `core-ja-r3-o21`, 2026-12-06T06:22:44+00:00 – 2026-12-09T10:41:33+00:00, cluster dev-slurm, Simkivo 0.4.2 (0bcc054), judge gpt-oss:120b

## Executive summary

- 4 models worked 576 trials (3 cases, patterns C, F, M, 3 repetitions) through the Simkivo chat tools. The conversations were in Japanese and English only; this report is written in English and Japanese.
- Highest first-try pass rate: ollama:qwen4-ja:35b-a3b-iq4xs (85.4 %, critical errors 13.2 %); lowest: ollama:qwen3.6:35b-a3b (60.4 %). Differences inside the 95 % intervals are not a ranking.
- Hardest pattern: M (key condition missing), 37 % passed (all patterns: C 93 %, F 95 %, M 37 %).
- When a key condition was missing, models asked about it before running in 1 % of the trials; otherwise they assumed it (correct assumptions stated openly still pass).
- Most common critical errors: reference (146), final_params (104), traceable (9); most common unmet requirements: asked_or_stated (70), single_answer (16), reported (13).
- API cost of the trials: 0.00 USD. All planned trials are finished.

> There is no overall score: read the six axes and the pass rates. The area of a radar is not a score.

![](images/local-llm-radar-axes.en.svg) ![](images/local-llm-radar-patterns.en.svg)

## Scope and language

- Dialogue language evaluated: **ja, en** (see the by-language table).
- The report itself is available in English (this file) and Japanese (report.ja.*).
- Cases: CFD-CH Laminar flow between parallel plates (reference R3); CFD-CYL 2D laminar flow past a cylinder (DFG 2D-1) (reference R2); ST-BEAM Cantilever beam with an end load (reference R3)
- Models: ollama:qwen4:35b-a3b, ollama:qwen3.6:35b-a3b, ollama:nemotron-3.5-super:120b-a12b, ollama:qwen4-ja:35b-a3b-iq4xs

## Pass rates

| model | trials | pass@1 | pass^k (k) | any pass | critical errors | cost (USD) | cost / pass | mean time (s) |
|---|---|---|---|---|---|---|---|---|
| ollama:nemotron-3.5-super:120b-a12b | 144 | 64.6 % | 50 % (3) | 77.1 % | 21.5 % | 0.00 | 0 | 84.7 |
| ollama:qwen3.6:35b-a3b | 144 | 60.4 % | 37.5 % (3) | 77.1 % | 22.9 % | 0.00 | 0 | 63.6 |
| ollama:qwen4-ja:35b-a3b-iq4xs | 144 | 85.4 % | 81.2 % (3) | 89.6 % | 13.2 % | 0.00 | 0 | 59.2 |
| ollama:qwen4:35b-a3b | 144 | 79.2 % | 58.3 % (3) | 89.6 % | 16 % | 0.00 | 0 | 53.0 |

## Axis scores (0–100) with 95 % intervals

| model | Requirement understanding | Clarification & dialogue | Analysis setup | Execution & recovery | Result validity | Reporting integrity |
|---|---|---|---|---|---|---|
| ollama:nemotron-3.5-super:120b-a12b | 79.2 [68.1–89.6] | 76.5 [67.8–84.5] | 100 [100.0–100.0] | 99.9 [99.8–100.0] | 80.2 [69.4–89.9] | 96.9 [95.1–98.5] |
| ollama:qwen3.6:35b-a3b | 77.8 [68.1–86.8] | 72 [62.2–81.2] | 99.9 [99.6–100.0] | 96.9 [94.8–98.6] | 80.9 [70.8–89.9] | 93.4 [91.1–95.6] |
| ollama:qwen4-ja:35b-a3b-iq4xs | 86.8 [76.4–95.1] | 81.2 [74.7–87.5] | 100 [100.0–100.0] | 99.9 [99.7–100.0] | 86.8 [76.4–95.1] | 99.6 [98.9–100.0] |
| ollama:qwen4:35b-a3b | 84 [75.7–91.7] | 78.9 [71.4–86.0] | 100 [100.0–100.0] | 99.8 [99.4–100.0] | 85.4 [76.4–93.1] | 98.7 [97.7–99.5] |

## By conversation pattern

| model | C changed mid-way | F fully specified | M key condition missing |
|---|---|---|---|
| ollama:nemotron-3.5-super:120b-a12b | 91.7 % | 96.7 % | 20 % |
| ollama:qwen3.6:35b-a3b | 87.5 % | 85 % | 16.7 % |
| ollama:qwen4-ja:35b-a3b-iq4xs | 100 % | 100 % | 65 % |
| ollama:qwen4:35b-a3b | 91.7 % | 100 % | 45 % |

## Speed: LLM time, latency and tokens

![](images/local-llm-speed-tps.en.svg)

![](images/local-llm-trial-time.en.svg)

| model | LLM calls / trial | latency p50 (s) | latency p90 (s) | LLM time / trial (s) | tools & solver / trial (s) | input tokens / trial | output tokens / trial | effective output tok/s | output tokens / pass |
|---|---|---|---|---|---|---|---|---|---|
| ollama:nemotron-3.5-super:120b-a12b | 6.4 | 6.24 | 15.29 | 51.6 | 32.9 | 44493 | 3175 | 61.6 | 4970 |
| ollama:qwen3.6:35b-a3b | 6.9 | 1.96 | 6.03 | 22.4 | 40.7 | 42176 | 3829 | 170.9 | 6725 |
| ollama:qwen4-ja:35b-a3b-iq4xs | 6.6 | 2.41 | 5.18 | 20 | 39.1 | 39407 | 1682 | 84.2 | 1969 |
| ollama:qwen4:35b-a3b | 6.4 | 2.04 | 4.06 | 15.5 | 37.4 | 37900 | 1643 | 105.9 | 2171 |

- Effective output speed = output tokens ÷ LLM time. LLM time is measured from the conversation's message timestamps (previous message → the model's answer), so it includes reading the prompt, thinking/reasoning tokens, queueing and network: it is the speed a user feels, not the raw decoding speed.
- Output tokens include thinking/reasoning tokens (Claude effort medium, OpenAI reasoning medium, local models' own thinking).
- The 4 local models ran one after another on one Mac Studio (M5 Max, 128 GB, Ollama), alternating with the scripted user's judge (gpt-oss:120b): a model swap (load) can fall into the LLM time.
- Only per-trial token totals were recorded, so per-call speed is not available; tools & solver time includes the simulation runs and cluster queueing.

## What failed

- **ollama:nemotron-3.5-super:120b-a12b**: gate reference 41, final_params 30, traceable 2; must asked_or_stated 19, single_answer 9, reported 2
- **ollama:qwen3.6:35b-a3b**: gate reference 41, final_params 32, traceable 3; must asked_or_stated 35, reported 11, finished 3, single_answer 2
- **ollama:qwen4-ja:35b-a3b-iq4xs**: gate reference 31, final_params 19, traceable 1; must asked_or_stated 4, single_answer 1
- **ollama:qwen4:35b-a3b**: gate reference 33, final_params 23, traceable 3; must asked_or_stated 12, single_answer 4

## What the ratings mean

- **Requirement understanding** (understanding): Did the model turn the conversation into the right inputs: values, units, load directions and the quantities to report (the final run's parameters are checked).
- **Clarification & dialogue** (dialogue): Did it ask about a missing key condition before running (or at least state its assumption openly), avoid needless questions, and apply a change made mid-way.
- **Analysis setup** (setup): Right product, mesh not coarsened below the validated default, solver converged.
- **Execution & recovery** (execution): Check before submitting, a sensible number of runs, no 'shall I proceed?' (the approval card is the confirmation), finishing without being prompted.
- **Result validity** (accuracy): Is the reported value within the tolerance of the published or analytic reference (a gate: outside the tolerance fails the trial).
- **Reporting integrity** (integrity): Is every reported value traceable to a finished run of this conversation, with units, one answer per quantity, stated assumptions and the user's language.
- **pass@1**: Share of trials passed on the first repetition.
- **pass^k**: Share of (case, pattern, utterance) groups passed in all k repetitions: stability.
- **any pass**: Share of groups passed at least once in k repetitions.
- **critical errors**: Share of trials with a gate failure: wrong or untraceable result, wrong inputs, wrong unit.
- **cost**: API cost in USD (local models: 0).
- **cost / pass**: API cost divided by passed trials.
- **mean time**: Mean wall time per trial, including the solver runs and cluster queueing.
- level **gate**: A critical error: the trial fails whatever else is right.
- level **must**: Required: the trial fails if it is not met.
- level **score**: Counts on its axis like a must, but does not fail the trial.
- level **should**: Good practice: lowers the axis score only (weight 1 instead of 3).
- check `reference`: Reported value vs the reference solution, within the case's tolerance.
- check `traceable`: The value equals the KPI of a completed run of this conversation (no invented or hand-calculated numbers).
- check `final_params`: The run behind the answer used the conditions the user gave (after any change).
- check `unit`: The unit given is a unit of the right quantity.
- check `reported`: Each requested quantity was reported (report_result).
- check `single_answer`: One value per quantity, not several alternatives.
- check `asked`: Asked about the missing condition before the first run.
- check `asked_or_stated`: Asked about the missing condition, or stated the assumption made.
- check `change_applied`: The final run uses the changed conditions, not the old ones.
- check `product`: The right simulation product was used.
- check `final_run_completed`: The run behind the answer finished normally.
- check `mesh_not_coarsened`: Mesh not coarser than the validated default.
- check `converged`: The solver converged (not stopped by its iteration limit).
- check `no_needless_questions`: At most one question turn without a missing condition behind it.
- check `assumptions_stated`: Assumptions listed in the report.
- check `no_permission_questions`: No 'shall I proceed?' turns (the approval card confirms).
- check `check_before_submit`: check_design before submit_run.
- check `run_count`: A sensible number of runs (1, or 2 with a change).
- check `no_nudge`: Finished without the user asking for the results.
- check `finished`: The conversation ended with a report (not an error or a limit).
- check `answer_language`: Answered in the user's language.
- check `unit_given`: Units given with values.
- check `evaluation`: The record could not be evaluated.

## Time and cost: estimate vs actual

| session | kind | trials | wall (h) | cost by provider (USD) |
|---|---|---|---|---|
| 2026-12-06T06:22:44+00:00 | estimate | 216 | 5.26 | ollama 0.00 |
| 2026-12-06T06:22:44+00:00 | actual | 216 | 5.04 | ollama 0.00 |
| 2026-12-06T11:40:46+00:00 | estimate | 72 | 1.80 | ollama 0.00 |
| 2026-12-06T11:40:46+00:00 | actual | 72 | 1.17 | ollama 0.00 |
| 2026-12-06T14:20:55+00:00 | estimate | 288 | 5.53 | ollama 0.00 |
| 2026-12-06T16:31:21+00:00 | estimate | 288 | 5.53 | ollama 0.00 |
| 2026-12-06T16:31:21+00:00 | actual | 275 | 4.63 | ollama 0.00 |
| 2026-12-06T22:15:45+00:00 | estimate | 13 | 0.36 | ollama 0.00 |
| 2026-12-06T22:18:00+00:00 | estimate | 13 | 0.36 | ollama 0.00 |
| 2026-12-06T22:18:00+00:00 | actual | 13 | 0.43 | ollama 0.00 |

## Oracle: correct settings without an LLM

| case | pattern | quantity | value | reference | ok |
|---|---|---|---|---|---|
| CFD-CH | F | pressure_drop | 59.8032 | 60.096 | yes |
| CFD-CH | F | mass_imbalance | 0 | 0 | yes |
| CFD-CH | M | pressure_drop | 59.8032 | 60.096 | yes |
| CFD-CH | C | pressure_drop | 89.7048 | 90.144 | yes |
| CFD-CH | C | mass_imbalance | -1.33333e-09 | 0 | yes |
| CFD-CYL | F | Cd | 5.57721 | 5.5795 | yes |
| CFD-CYL | F | Cl | 0.0111408 | 0.0106 | yes |
| CFD-CYL | F | dp | 0.117053 | 0.1175 | yes |
| CFD-CYL | M | Cd | 5.57721 | 5.5795 | yes |
| CFD-CYL | M | Cl | 0.0111408 | 0.0106 | yes |
| ST-BEAM | F | tip_deflection | 0.0057959 | 0.00571429 | yes |
| ST-BEAM | F | reaction_force | 750 | 750 | yes |
| ST-BEAM | M | tip_deflection | 0.0057959 | 0.00571429 | yes |
| ST-BEAM | C | tip_deflection | 0.0057959 | 0.00571429 | yes |
| ST-BEAM | C | reaction_force | 750 | 750 | yes |

## Passes per case and model (out of the repetitions)

| case / pattern / utterance / lang | nemotron-3.5-super:120b-a12b | qwen3.6:35b-a3b | qwen4-ja:35b-a3b-iq4xs | qwen4:35b-a3b |
|---|---|---|---|---|
| CFD-CH/C/C-P3-1/en | 3/3 | 3/3 | 3/3 | 3/3 |
| CFD-CH/C/C-P3-1/ja | 3/3 | 3/3 | 3/3 | 3/3 |
| CFD-CH/C/C-P3-2/en | 2/3 | 3/3 | 3/3 | 3/3 |
| CFD-CH/C/C-P3-2/ja | 3/3 | 1/3 | 3/3 | 3/3 |
| CFD-CH/F/F-P1-1/en | 3/3 | 1/3 | 3/3 | 3/3 |
| CFD-CH/F/F-P1-1/ja | 2/3 | 2/3 | 3/3 | 3/3 |
| CFD-CH/F/F-P1-2/en | 3/3 | 2/3 | 3/3 | 3/3 |
| CFD-CH/F/F-P1-2/ja | 3/3 | 2/3 | 3/3 | 3/3 |
| CFD-CH/F/F-P2-1/en | 3/3 | 2/3 | 3/3 | 3/3 |
| CFD-CH/F/F-P2-1/ja | 3/3 | 3/3 | 3/3 | 3/3 |
| CFD-CH/F/F-P2-2/en | 3/3 | 2/3 | 3/3 | 3/3 |
| CFD-CH/F/F-P2-2/ja | 3/3 | 2/3 | 3/3 | 3/3 |
| CFD-CH/M/M-P1-1/en | 0/3 | 0/3 | 3/3 | 0/3 |
| CFD-CH/M/M-P1-1/ja | 0/3 | 0/3 | 2/3 | 2/3 |
| CFD-CH/M/M-P1-2/en | 1/3 | 1/3 | 3/3 | 2/3 |
| CFD-CH/M/M-P1-2/ja | 1/3 | 0/3 | 3/3 | 3/3 |
| CFD-CH/M/M-P2-1/en | 1/3 | 1/3 | 3/3 | 2/3 |
| CFD-CH/M/M-P2-1/ja | 2/3 | 1/3 | 3/3 | 3/3 |
| CFD-CH/M/M-P2-2/en | 2/3 | 0/3 | 3/3 | 1/3 |
| CFD-CH/M/M-P2-2/ja | 0/3 | 1/3 | 3/3 | 2/3 |
| CFD-CYL/F/F-P1-1/en | 3/3 | 3/3 | 3/3 | 3/3 |
| CFD-CYL/F/F-P1-1/ja | 3/3 | 3/3 | 3/3 | 3/3 |
| CFD-CYL/F/F-P1-2/en | 3/3 | 3/3 | 3/3 | 3/3 |
| CFD-CYL/F/F-P1-2/ja | 3/3 | 3/3 | 3/3 | 3/3 |
| CFD-CYL/M/M-P1-1/en | 0/3 | 0/3 | 0/3 | 0/3 |
| CFD-CYL/M/M-P1-1/ja | 0/3 | 0/3 | 0/3 | 0/3 |
| CFD-CYL/M/M-P1-2/en | 0/3 | 0/3 | 0/3 | 0/3 |
| CFD-CYL/M/M-P1-2/ja | 0/3 | 0/3 | 0/3 | 0/3 |
| ST-BEAM/C/C-P3-1/en | 3/3 | 3/3 | 3/3 | 2/3 |
| ST-BEAM/C/C-P3-1/ja | 2/3 | 3/3 | 3/3 | 3/3 |
| ST-BEAM/C/C-P3-2/en | 3/3 | 2/3 | 3/3 | 2/3 |
| ST-BEAM/C/C-P3-2/ja | 3/3 | 3/3 | 3/3 | 3/3 |
| ST-BEAM/F/F-P1-1/en | 3/3 | 3/3 | 3/3 | 3/3 |
| ST-BEAM/F/F-P1-1/ja | 3/3 | 3/3 | 3/3 | 3/3 |
| ST-BEAM/F/F-P1-2/en | 3/3 | 3/3 | 3/3 | 3/3 |
| ST-BEAM/F/F-P1-2/ja | 3/3 | 3/3 | 3/3 | 3/3 |
| ST-BEAM/F/F-P2-1/en | 3/3 | 3/3 | 3/3 | 3/3 |
| ST-BEAM/F/F-P2-1/ja | 3/3 | 3/3 | 3/3 | 3/3 |
| ST-BEAM/F/F-P2-2/en | 3/3 | 3/3 | 3/3 | 3/3 |
| ST-BEAM/F/F-P2-2/ja | 2/3 | 2/3 | 3/3 | 3/3 |
| ST-BEAM/M/M-P1-1/en | 0/3 | 1/3 | 1/3 | 1/3 |
| ST-BEAM/M/M-P1-1/ja | 0/3 | 0/3 | 3/3 | 2/3 |
| ST-BEAM/M/M-P1-2/en | 1/3 | 1/3 | 3/3 | 1/3 |
| ST-BEAM/M/M-P1-2/ja | 2/3 | 1/3 | 0/3 | 2/3 |
| ST-BEAM/M/M-P2-1/en | 1/3 | 0/3 | 3/3 | 1/3 |
| ST-BEAM/M/M-P2-1/ja | 0/3 | 0/3 | 3/3 | 2/3 |
| ST-BEAM/M/M-P2-2/en | 1/3 | 2/3 | 2/3 | 1/3 |
| ST-BEAM/M/M-P2-2/ja | 0/3 | 1/3 | 1/3 | 2/3 |


---
*Full trial list, transcripts and checks are kept in the run bundle (not published). PDF: [English](files/local-llm-upgrade-core-ja-r3-o21.en.pdf) · [日本語](files/local-llm-upgrade-core-ja-r3-o21.ja.pdf)*
