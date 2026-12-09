# Conversational CAE Benchmark / 会話型 CAE ベンチマーク

**Can an LLM run a verified simulation from a conversation?** — LLM は会話から検証済みの解析を完遂できるか

7 LLMs (Claude, OpenAI, local models on a Mac Studio) were given CAE requests in plain Japanese and had to finish
the work through the [Simkivo](https://github.com/hirtanak/simkivo) chat tools: choose inputs, run OpenFOAM on an
HPC cluster (Slurm) and report the result. Each answer is checked against a published or analytic reference and
against the run it claims to come from. 504 trials (3 cases × 24 dialogues × 3 repetitions × 7 models).

7 つの LLM（Claude・OpenAI・Mac Studio のローカルモデル）に日本語で CAE の依頼を出し、Simkivo の Chat のツールで
条件の設定 → OpenFOAM の実行（Slurm クラスタ）→ 結果の報告までを完遂させた。答えは公開の参照解・解析解と、
根拠となったランの結果の両方で判定。504 試行（3 ケース × 24 の会話 × 3 回 × 7 モデル）。

| Full report / 全文 | PDF |
|---|---|
| [English](https://github.com/hirtanak/simkivo/wiki/Conversational-CAE-Benchmark-Report-EN) | [EN PDF](files/conversational-cae-benchmark-core-ja-r3.en.pdf) |
| [日本語](https://github.com/hirtanak/simkivo/wiki/Conversational-CAE-Benchmark-Report-JA) | [JA PDF](files/conversational-cae-benchmark-core-ja-r3.ja.pdf) |

**Follow-up / 続編:** [Local LLM upgrade on a Mac Studio](Local-LLM-Upgrade-Benchmark) — newer local models (Qwen4 and
others) on the same suite, in Japanese and English. 新しいローカルモデル（Qwen4 など）を同じスイートで、日本語と英語で評価。

![](images/radar-axes.en.svg)

## Results / 結果

| model | type | passed | F: fully specified / 完全指定 | M: key condition missing / 条件の欠落 | critical errors / 重大誤り | API cost (USD) | effective output tok/s |
|---|---|---|---|---|---|---|---|
| gpt-6.2-sol | cloud | 72/72 | 100 % | 100 % | 0 % | 2.11 | 52.7 |
| claude-opus-5-5 | cloud | 70/72 | 100 % | 93.3 % | 2.8 % | 4.95 | 89.9 |
| gpt-6.2-astra | cloud | 62/72 | 100 % | 66.7 % | 0 % | 8.18 | 30.8 |
| claude-haiku-5-5 | cloud | 50/72 | 100 % | 26.7 % | 20.8 % | 0.18 | 172.8 |
| qwen3.5:35b-a3b-q4_K_M | local | 38/72 | 93.3 % | 6.7 % | 37.5 % | 0.00 | 83.3 |
| gpt-oss:120b | local | 31/72 | 63.3 % | 16.7 % | 52.8 % | 0.00 | 63.3 |
| qwen3-coder-next:latest | local | 20/72 | 53.3 % | 6.7 % | 72.2 % | 0.00 | 19.6 |

Cases / ケース: cantilever beam (analytic), parallel-plate channel (analytic, IAPWS water), DFG 2D-1 cylinder
(Schäfer & Turek 1996). Patterns: F fully specified, M a key condition missing, C a condition changed mid-way.
No overall score: six axes (understanding, dialogue, setup, execution, result validity, reporting integrity).

## Where local LLMs fit / ローカル LLM の使いどころ

- **Fully specified, routine requests: usable.** With every condition stated, qwen3.5:35b-a3b passed 93 %
  (gpt-oss:120b 63 %, qwen3-coder-next 53 %), at zero API cost, with the data staying on site and ~83 tok/s.
- **Ambiguous or open requests: not yet.** When a key condition was missing they almost never asked and rarely
  stated their assumption (pass 7–17 %); product defaults went straight into the run.
- **Reports need checking.** gpt-oss:120b reported values that no run produced in 25 of 72 trials; keep the
  approval card on the inputs and verify reported numbers against the run.
- **Suggested split:** local models for templated parameter studies and confidential work under human approval;
  top cloud models (here gpt-6.2-sol, claude-opus-5-5) for conversations that need clarification.

- **条件をすべて伝える定型の依頼なら実用範囲。** qwen3.5:35b-a3b は完全指定で 93 % 合格（gpt-oss:120b 63 %、
  qwen3-coder-next 53 %）。API 費用 0、データは社外に出ず、実効 83 tok/s。
- **曖昧な依頼はまだ任せられない。** 重要条件が欠けても確認せず、仮定も書かずに製品の既定値で実行（合格 7〜17 %）。
- **報告値の検証が必要。** gpt-oss:120b は 72 試行中 25 回、ランの結果でない値を報告した。入力は承認カードで確認し、
  報告値はランの結果と照合する運用にする。
- **使い分けの提案：** 定型のパラメータスタディや機密案件はローカル＋人の承認、確認が要る会話は上位のクラウドモデル
  （今回は gpt-6.2-sol、claude-opus-5-5）。

## Scope and limits / 前提と限界

Dialogues in Japanese only (English planned); one dev cluster (Docker Slurm, OpenFOAM v2606); 3 cases; the
judge that maps questions to facts is gpt-oss:120b (also a tested model). Speeds are effective speeds
(prompt reading, reasoning and network included). Run 2026-12-05/06.

会話は日本語のみ（英語は今後）、開発用クラスタ 1 つ、3 ケース。判定モデル gpt-oss:120b は被評価モデルでもある。
速度は入力の処理・推論・通信を含む実効値。実施 2026-12-05〜06。
