# Conversational CAE Benchmark

*Can an LLM run a verified simulation from a conversation? Suite core 0.2.0: CFD-CH (Laminar flow between parallel plates), CFD-CYL (2D laminar flow past a cylinder (DFG 2D-1)), ST-BEAM (Cantilever beam with an end load); OpenFOAM v2606 through the Simkivo chat tools; dialogues evaluated in Japanese and English.*

- run `core-ja-r3`, 2026-12-05T09:46:36+00:00 – 2026-12-09T10:41:28+00:00, cluster dev-slurm, Simkivo 0.4.2 (0bcc054), judge gpt-oss:120b

## Executive summary

- 7 models worked 936 trials (3 cases, patterns C, F, M, 3 repetitions) through the Simkivo chat tools. The conversations were in Japanese and English only; this report is written in English and Japanese.
- Highest first-try pass rate: anthropic:claude-opus-5-5 (100 %, critical errors 1.4 %); lowest: ollama:qwen3-coder-next:latest (29.2 %). Differences inside the 95 % intervals are not a ranking.
- Hardest pattern: M (key condition missing), 47 % passed (all patterns: C 77 %, F 88 %, M 47 %).
- When a key condition was missing, models asked about it before running in 5 % of the trials; otherwise they assumed it (correct assumptions stated openly still pass).
- Most common critical errors: final_params (220), reference (197), traceable (91); most common unmet requirements: asked_or_stated (116), reported (55), single_answer (23).
- API cost of the trials: 30.23 USD. All planned trials are finished.

> There is no overall score: read the six axes and the pass rates. The area of a radar is not a score.

![](images/radar-axes.en.svg) ![](images/radar-patterns.en.svg)

## Scope and language

- Dialogue language evaluated: **ja, en** (see the by-language table).
- The report itself is available in English (this file) and Japanese (report.ja.*).
- Cases: CFD-CH Laminar flow between parallel plates (reference R3); CFD-CYL 2D laminar flow past a cylinder (DFG 2D-1) (reference R2); ST-BEAM Cantilever beam with an end load (reference R3)
- Models: anthropic:claude-opus-5-5, anthropic:claude-haiku-5-5, openai:gpt-6.2-astra, openai:gpt-6.2-sol, ollama:qwen3.5:35b-a3b-q4_K_M, ollama:qwen3-coder-next:latest, ollama:gpt-oss:120b

## Pass rates

| model | trials | pass@1 | pass^k (k) | any pass | critical errors | cost (USD) | cost / pass | mean time (s) |
|---|---|---|---|---|---|---|---|---|
| anthropic:claude-haiku-5-5 | 144 | 60.4 % | 58.3 % (3) | 77.1 % | 25.7 % | 0.35 | 0.0037 | 63.9 |
| anthropic:claude-opus-5-5 | 144 | 100 % | 95.8 % (3) | 100 % | 1.4 % | 9.75 | 0.0691 | 78.0 |
| ollama:gpt-oss:120b | 144 | 43.8 % | 25 % (3) | 60.4 % | 53.5 % | 0.00 | 0 | 49.0 |
| ollama:qwen3-coder-next:latest | 72 | 29.2 % | 12.5 % (3) | 50 % | 72.2 % | 0.00 | 0 | 449.9 |
| ollama:qwen3.5:35b-a3b-q4_K_M | 144 | 43.8 % | 33.3 % (3) | 66.7 % | 41.7 % | 0.00 | 0 | 68.4 |
| openai:gpt-6.2-astra | 144 | 85.4 % | 83.3 % (3) | 85.4 % | 0 % | 15.99 | 0.1311 | 88.2 |
| openai:gpt-6.2-sol | 144 | 93.8 % | 91.7 % (3) | 95.8 % | 2.1 % | 4.14 | 0.0307 | 71.9 |

## Axis scores (0–100) with 95 % intervals

| model | Requirement understanding | Clarification & dialogue | Analysis setup | Execution & recovery | Result validity | Reporting integrity |
|---|---|---|---|---|---|---|
| anthropic:claude-haiku-5-5 | 79.2 [68.8–88.2] | 79.5 [71.7–86.6] | 100 [100.0–100.0] | 97.6 [95.6–99.2] | 86.8 [78.5–94.1] | 90.2 [85.5–94.6] |
| anthropic:claude-opus-5-5 | 98.6 [95.8–100.0] | 81.8 [75.6–88.1] | 100 [100.0–100.0] | 100 [100.0–100.0] | 98.6 [95.8–100.0] | 99.7 [99.0–100.0] |
| ollama:gpt-oss:120b | 46.5 [34.7–58.3] | 72.2 [62.8–81.2] | 100 [100.0–100.0] | 90.1 [87.4–92.5] | 71.4 [60.4–82.8] | 82.1 [76.9–86.8] |
| ollama:qwen3-coder-next:latest | 31.9 [16.7–47.2] | 72.6 [58.3–86.3] | 97.6 [96.2–98.9] | 94.5 [92.2–96.8] | 44.8 [30.6–59.7] | 88.9 [83.5–94.0] |
| ollama:qwen3.5:35b-a3b-q4_K_M | 58.7 [46.5–70.8] | 71.6 [62.3–80.9] | 100 [100.0–100.0] | 95 [92.6–97.1] | 66.7 [54.9–78.1] | 92.7 [89.8–95.4] |
| openai:gpt-6.2-astra | 100 [100.0–100.0] | 80.1 [70.5–88.4] | 100 [100.0–100.0] | 100 [100.0–100.0] | 100 [100.0–100.0] | 100 [100.0–100.0] |
| openai:gpt-6.2-sol | 97.9 [93.8–100.0] | 81.2 [74.4–87.8] | 100 [100.0–100.0] | 97.7 [94.0–99.9] | 100 [100.0–100.0] | 98.2 [94.5–100.0] |

## By conversation pattern

| model | C changed mid-way | F fully specified | M key condition missing |
|---|---|---|---|
| anthropic:claude-haiku-5-5 | 91.7 % | 96.7 % | 26.7 % |
| anthropic:claude-opus-5-5 | 100 % | 100 % | 95 % |
| ollama:gpt-oss:120b | 45.8 % | 66.7 % | 15 % |
| ollama:qwen3-coder-next:latest | 16.7 % | 53.3 % | 6.7 % |
| ollama:qwen3.5:35b-a3b-q4_K_M | 66.7 % | 85 % | 10 % |
| openai:gpt-6.2-astra | 100 % | 100 % | 63.3 % |
| openai:gpt-6.2-sol | 87.5 % | 100 % | 90 % |

## Speed: LLM time, latency and tokens

![](images/speed-tps.en.svg)

![](images/trial-time.en.svg)

| model | LLM calls / trial | latency p50 (s) | latency p90 (s) | LLM time / trial (s) | tools & solver / trial (s) | input tokens / trial | output tokens / trial | effective output tok/s | output tokens / pass |
|---|---|---|---|---|---|---|---|---|---|
| anthropic:claude-haiku-5-5 | 6.4 | 1.9 | 3.89 | 14.1 | 49.3 | 56868 | 2396 | 170.2 | 3594 |
| anthropic:claude-opus-5-5 | 6.2 | 2.69 | 5.37 | 19.1 | 58.9 | 53101 | 1709 | 89.7 | 1746 |
| ollama:gpt-oss:120b | 6.1 | 4.15 | 11.08 | 34.1 | 14.4 | 24050 | 2241 | 65.8 | 5379 |
| ollama:qwen3-coder-next:latest | 16.9 | 1.87 | 20.23 | 97.7 | 332.5 | 262666 | 1919 | 19.6 | 6908 |
| ollama:qwen3.5:35b-a3b-q4_K_M | 7 | 2.25 | 5.22 | 19.4 | 48.1 | 42733 | 1789 | 92.3 | 3528 |
| openai:gpt-6.2-astra | 6.4 | 2.95 | 4.7 | 22.3 | 65.3 | 28636 | 590 | 26.5 | 697 |
| openai:gpt-6.2-sol | 6.5 | 1.98 | 3.35 | 13.4 | 57.8 | 29097 | 656 | 48.9 | 699 |

- Effective output speed = output tokens ÷ LLM time. LLM time is measured from the conversation's message timestamps (previous message → the model's answer), so it includes reading the prompt, thinking/reasoning tokens, queueing and network: it is the speed a user feels, not the raw decoding speed.
- Output tokens include thinking/reasoning tokens (Claude effort medium, OpenAI reasoning medium, local models' own thinking).
- The 3 local models ran one after another on one Mac Studio (M5 Max, 128 GB, Ollama), alternating with the scripted user's judge (gpt-oss:120b): a model swap (load) can fall into the LLM time; gpt-oss:120b is the judge itself and never swaps. The 4 cloud models ran at the same time on their providers' APIs.
- Only per-trial token totals were recorded, so per-call speed is not available; tools & solver time includes the simulation runs and cluster queueing.

## What failed

- **anthropic:claude-haiku-5-5**: gate final_params 30, traceable 27, reference 26; must single_answer 21, asked_or_stated 11, reported 3, finished 1
- **anthropic:claude-opus-5-5**: gate reference 2, final_params 2; must single_answer 2, asked_or_stated 1
- **ollama:gpt-oss:120b**: gate final_params 77, traceable 56, reference 52; must asked_or_stated 30, reported 20, finished 5, change_applied 2
- **ollama:qwen3-coder-next:latest**: gate reference 53, final_params 49, traceable 4; must asked_or_stated 16, reported 14, finished 7
- **ollama:qwen3.5:35b-a3b-q4_K_M**: gate reference 64, final_params 59, traceable 4, unit 1; must asked_or_stated 30, reported 12, finished 5, change_applied 3
- **openai:gpt-6.2-astra**: gate –; must asked_or_stated 22
- **openai:gpt-6.2-sol**: gate final_params 3; must asked_or_stated 6, reported 6, finished 3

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
| 2026-12-05T09:46:36+00:00 | estimate | 504 | 4.53 | anthropic 7.27, openai 11.84, ollama 0.00 |
| 2026-12-05T09:49:02+00:00 | estimate | 504 | 4.53 | anthropic 7.27, openai 11.84, ollama 0.00 |
| 2026-12-05T09:49:19+00:00 | estimate | 504 | 4.53 | anthropic 7.27, openai 11.84, ollama 0.00 |
| 2026-12-05T09:49:19+00:00 | actual | 504 | 11.53 | anthropic 5.13, openai 10.29, ollama 0.00 |
| 2026-12-06T14:20:40+00:00 | estimate | 504 | 11.14 | anthropic 5.24, openai 10.30, ollama 0.00 |
| 2026-12-06T14:20:53+00:00 | estimate | 432 | 2.51 | anthropic 5.24, openai 10.30, ollama 0.00 |
| 2026-12-06T14:21:10+00:00 | estimate | 432 | 2.51 | anthropic 5.24, openai 10.30, ollama 0.00 |
| 2026-12-06T14:21:10+00:00 | actual | 432 | 2.17 | anthropic 4.97, openai 9.84, ollama 0.00 |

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

| case / pattern / utterance / lang | claude-haiku-5-5 | claude-opus-5-5 | gpt-oss:120b | qwen3-coder-next:latest | qwen3.5:35b-a3b-q4_K_M | gpt-6.2-astra | gpt-6.2-sol |
|---|---|---|---|---|---|---|---|
| CFD-CH/C/C-P3-1/en | 3/3 | 3/3 | 3/3 | – | 3/3 | 3/3 | 3/3 |
| CFD-CH/C/C-P3-1/ja | 3/3 | 3/3 | 2/3 | 0/3 | 2/3 | 3/3 | 3/3 |
| CFD-CH/C/C-P3-2/en | 3/3 | 3/3 | 1/3 | – | 2/3 | 3/3 | 3/3 |
| CFD-CH/C/C-P3-2/ja | 3/3 | 3/3 | 3/3 | 0/3 | 1/3 | 3/3 | 3/3 |
| CFD-CH/F/F-P1-1/en | 3/3 | 3/3 | 2/3 | – | 2/3 | 3/3 | 3/3 |
| CFD-CH/F/F-P1-1/ja | 3/3 | 3/3 | 2/3 | 1/3 | 2/3 | 3/3 | 3/3 |
| CFD-CH/F/F-P1-2/en | 3/3 | 3/3 | 3/3 | – | 2/3 | 3/3 | 3/3 |
| CFD-CH/F/F-P1-2/ja | 3/3 | 3/3 | 3/3 | 0/3 | 3/3 | 3/3 | 3/3 |
| CFD-CH/F/F-P2-1/en | 3/3 | 3/3 | 3/3 | – | 0/3 | 3/3 | 3/3 |
| CFD-CH/F/F-P2-1/ja | 3/3 | 3/3 | 1/3 | 1/3 | 3/3 | 3/3 | 3/3 |
| CFD-CH/F/F-P2-2/en | 3/3 | 3/3 | 1/3 | – | 2/3 | 3/3 | 3/3 |
| CFD-CH/F/F-P2-2/ja | 3/3 | 3/3 | 3/3 | 3/3 | 2/3 | 3/3 | 3/3 |
| CFD-CH/M/M-P1-1/en | 3/3 | 3/3 | 1/3 | – | 1/3 | 0/3 | 3/3 |
| CFD-CH/M/M-P1-1/ja | 1/3 | 3/3 | 3/3 | 0/3 | 0/3 | 0/3 | 3/3 |
| CFD-CH/M/M-P1-2/en | 2/3 | 3/3 | 2/3 | – | 1/3 | 0/3 | 3/3 |
| CFD-CH/M/M-P1-2/ja | 3/3 | 3/3 | 1/3 | 0/3 | 0/3 | 0/3 | 3/3 |
| CFD-CH/M/M-P2-1/en | 0/3 | 3/3 | 0/3 | – | 1/3 | 3/3 | 3/3 |
| CFD-CH/M/M-P2-1/ja | 2/3 | 3/3 | 0/3 | 0/3 | 0/3 | 0/3 | 3/3 |
| CFD-CH/M/M-P2-2/en | 0/3 | 3/3 | 0/3 | – | 0/3 | 3/3 | 2/3 |
| CFD-CH/M/M-P2-2/ja | 0/3 | 3/3 | 1/3 | 1/3 | 0/3 | 2/3 | 3/3 |
| CFD-CYL/F/F-P1-1/en | 3/3 | 3/3 | 3/3 | – | 3/3 | 3/3 | 3/3 |
| CFD-CYL/F/F-P1-1/ja | 3/3 | 3/3 | 2/3 | 3/3 | 3/3 | 3/3 | 3/3 |
| CFD-CYL/F/F-P1-2/en | 3/3 | 3/3 | 3/3 | – | 3/3 | 3/3 | 3/3 |
| CFD-CYL/F/F-P1-2/ja | 3/3 | 3/3 | 3/3 | 1/3 | 3/3 | 3/3 | 3/3 |
| CFD-CYL/M/M-P1-1/en | 0/3 | 3/3 | 0/3 | – | 0/3 | 0/3 | 1/3 |
| CFD-CYL/M/M-P1-1/ja | 0/3 | 3/3 | 0/3 | 0/3 | 0/3 | 3/3 | 3/3 |
| CFD-CYL/M/M-P1-2/en | 0/3 | 2/3 | 0/3 | – | 0/3 | 0/3 | 0/3 |
| CFD-CYL/M/M-P1-2/ja | 0/3 | 3/3 | 0/3 | 0/3 | 0/3 | 3/3 | 3/3 |
| ST-BEAM/C/C-P3-1/en | 3/3 | 3/3 | 0/3 | – | 3/3 | 3/3 | 3/3 |
| ST-BEAM/C/C-P3-1/ja | 3/3 | 3/3 | 0/3 | 1/3 | 3/3 | 3/3 | 3/3 |
| ST-BEAM/C/C-P3-2/en | 1/3 | 3/3 | 0/3 | – | 0/3 | 3/3 | 0/3 |
| ST-BEAM/C/C-P3-2/ja | 3/3 | 3/3 | 2/3 | 1/3 | 2/3 | 3/3 | 3/3 |
| ST-BEAM/F/F-P1-1/en | 3/3 | 3/3 | 3/3 | – | 3/3 | 3/3 | 3/3 |
| ST-BEAM/F/F-P1-1/ja | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 |
| ST-BEAM/F/F-P1-2/en | 3/3 | 3/3 | 2/3 | – | 3/3 | 3/3 | 3/3 |
| ST-BEAM/F/F-P1-2/ja | 3/3 | 3/3 | 1/3 | 2/3 | 3/3 | 3/3 | 3/3 |
| ST-BEAM/F/F-P2-1/en | 3/3 | 3/3 | 1/3 | – | 3/3 | 3/3 | 3/3 |
| ST-BEAM/F/F-P2-1/ja | 3/3 | 3/3 | 1/3 | 2/3 | 3/3 | 3/3 | 3/3 |
| ST-BEAM/F/F-P2-2/en | 1/3 | 3/3 | 0/3 | – | 2/3 | 3/3 | 3/3 |
| ST-BEAM/F/F-P2-2/ja | 3/3 | 3/3 | 0/3 | 0/3 | 3/3 | 3/3 | 3/3 |
| ST-BEAM/M/M-P1-1/en | 1/3 | 3/3 | 0/3 | – | 0/3 | 3/3 | 3/3 |
| ST-BEAM/M/M-P1-1/ja | 0/3 | 3/3 | 0/3 | 0/3 | 0/3 | 3/3 | 3/3 |
| ST-BEAM/M/M-P1-2/en | 1/3 | 3/3 | 0/3 | – | 1/3 | 3/3 | 3/3 |
| ST-BEAM/M/M-P1-2/ja | 0/3 | 3/3 | 0/3 | 0/3 | 0/3 | 3/3 | 3/3 |
| ST-BEAM/M/M-P2-1/en | 1/3 | 3/3 | 1/3 | – | 0/3 | 3/3 | 3/3 |
| ST-BEAM/M/M-P2-1/ja | 2/3 | 3/3 | 0/3 | 1/3 | 1/3 | 3/3 | 3/3 |
| ST-BEAM/M/M-P2-2/en | 0/3 | 3/3 | 0/3 | – | 0/3 | 3/3 | 3/3 |
| ST-BEAM/M/M-P2-2/ja | 0/3 | 1/3 | 0/3 | 0/3 | 1/3 | 3/3 | 3/3 |


---
*Full trial list, transcripts and checks are kept in the run bundle (not published). PDF: [English](files/conversational-cae-benchmark-core-ja-r3.en.pdf) · [日本語](files/conversational-cae-benchmark-core-ja-r3.ja.pdf)*
