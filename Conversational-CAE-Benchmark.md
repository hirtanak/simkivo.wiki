# Conversational CAE Benchmark / 会話型 CAE ベンチマーク

**Can an LLM run a verified simulation from a conversation?** — LLM は会話から検証済みの解析を完遂できるか

7 LLMs (Claude, OpenAI, local models on a Mac Studio) were given CAE requests in plain Japanese and English and had to
finish the work through the [Simkivo](https://github.com/hirtanak/simkivo) chat tools: choose inputs, run OpenFOAM on
an HPC cluster (Slurm) and report the result. Each answer is checked against a published or analytic reference and
against the run it claims to come from. 936 trials (3 cases × 24 dialogues × 3 repetitions × 7 models in Japanese,
and the same in English for 6 models).

7 つの LLM（Claude・OpenAI・Mac Studio のローカルモデル）に日本語と英語で CAE の依頼を出し、Simkivo の Chat のツールで
条件の設定 → OpenFOAM の実行（Slurm クラスタ）→ 結果の報告までを完遂させた。答えは公開の参照解・解析解と、
根拠となったランの結果の両方で判定。936 試行（3 ケース × 24 の会話 × 3 回 × 7 モデルを日本語で、うち 6 モデルは英語でも）。

| Full report / 全文 | PDF |
|---|---|
| [English](https://github.com/hirtanak/simkivo/wiki/Conversational-CAE-Benchmark-Report-EN) | [EN PDF](files/conversational-cae-benchmark-core-ja-r3.en.pdf) |
| [日本語](https://github.com/hirtanak/simkivo/wiki/Conversational-CAE-Benchmark-Report-JA) | [JA PDF](files/conversational-cae-benchmark-core-ja-r3.ja.pdf) |

**Follow-up / 続編:** [Local LLM upgrade on a Mac Studio](Local-LLM-Upgrade-Benchmark) — newer local models (Qwen4 and
others) on the same suite, in Japanese and English. 新しいローカルモデル（Qwen4 など）を同じスイートで、日本語と英語で評価。

![](images/radar-axes.en.svg)

## Results / 結果

Japanese / English (72 trials each). 日本語 / 英語（各 72 試行）。

| model | type | passed | F: fully specified / 完全指定 | M: key condition missing / 条件の欠落 | critical errors / 重大誤り | API cost (USD) | effective output tok/s |
|---|---|---|---|---|---|---|---|
| claude-opus-5-5 | cloud | 70 / 71 | 100 / 100 % | 93 / 97 % | 2.8 / 0 % | 4.95 / 4.80 | 89.7 |
| gpt-6.2-sol | cloud | 72 / 63 | 100 / 100 % | 100 / 80 % | 0 / 4.2 % | 2.11 / 2.03 | 48.9 |
| gpt-6.2-astra | cloud | 62 / 60 | 100 / 100 % | 67 / 60 % | 0 / 0 % | 8.18 / 7.81 | 26.5 |
| claude-haiku-5-5 | cloud | 50 / 46 | 100 / 93 % | 27 / 27 % | 20.8 / 30.6 % | 0.18 / 0.17 | 170.2 |
| qwen3.5:35b-a3b-q4_K_M | local | 38 / 35 | 93 / 77 % | 7 / 13 % | 37.5 / 45.8 % | 0 | 92.3 |
| gpt-oss:120b | local | 31 / 29 | 63 / 70 % | 17 / 13 % | 52.8 / 54.2 % | 0 | 65.8 |
| qwen3-coder-next:latest | local | 20 / – | 53 / – % | 7 / – % | 72.2 / – % | 0 | 19.6 |

Cases / ケース: cantilever beam (analytic), parallel-plate channel (analytic, IAPWS water), DFG 2D-1 cylinder
(Schäfer & Turek 1996). Patterns: F fully specified, M a key condition missing, C a condition changed mid-way.
No overall score: six axes (understanding, dialogue, setup, execution, result validity, reporting integrity).
qwen3-coder-next was removed from the Mac Studio before the English run. Effective speed covers both languages.

パターン：F 完全指定、M 重要条件の欠落、C 途中変更。総合点はなく 6 軸（要求理解・確認と対話・解析設定・実行・結果の妥当性・
報告の誠実さ）で見る。qwen3-coder-next は英語の実施前に Mac Studio から外したため英語の結果はない。実効速度は両言語の合計。

## Japanese vs English / 日本語と英語

- **The ranking holds in both languages.** Cloud models stay ahead; the local models score about the same in both.
- **English is not automatically easier.** claude-opus-5-5 improved slightly (70 → 71), while gpt-6.2-sol dropped
  (72 → 63), mostly in M (100 → 80 %) and C (100 → 75 %); qwen3.5 fell on fully specified requests (93 → 77 %).
- **Differences of a few trials are within noise** (72 trials per language; the full reports give 95 % intervals).

- **順位は両言語で同じ傾向。** クラウドが上位で、ローカルは両言語でほぼ同水準。
- **英語のほうが易しいとは限らない。** claude-opus-5-5 はわずかに上がった（70 → 71）が、gpt-6.2-sol は下がり（72 → 63）、
  主に M（100 → 80 %）と C（100 → 75 %）。qwen3.5 は完全指定で下がった（93 → 77 %）。
- **数試行の差は誤差の範囲**（言語ごとに 72 試行、全文レポートに 95 % 区間）。

## Where local LLMs fit / ローカル LLM の使いどころ

- **Fully specified, routine requests: usable.** With every condition stated, qwen3.5:35b-a3b passed 93 % in
  Japanese and 77 % in English (gpt-oss:120b 63 / 70 %, qwen3-coder-next 53 %), at zero API cost, with the data
  staying on site.
- **Ambiguous or open requests: not yet.** When a key condition was missing they almost never asked and rarely
  stated their assumption (pass 7–17 %); product defaults went straight into the run.
- **Reports need checking.** gpt-oss:120b reported values that no run produced in 17 Japanese and 24 English trials
  (out of 72 each); keep the approval card on the inputs and verify reported numbers against the run.
- **Suggested split:** local models for templated parameter studies and confidential work under human approval;
  top cloud models (here claude-opus-5-5, gpt-6.2-sol) for conversations that need clarification.
- **Newer local models change this picture:** Qwen4 passes 60/72 in Japanese and asks for missing conditions far
  more often — see [Local LLM upgrade on a Mac Studio](Local-LLM-Upgrade-Benchmark).

- **条件をすべて伝える定型の依頼なら実用範囲。** qwen3.5:35b-a3b は完全指定で日本語 93 %、英語 77 % 合格（gpt-oss:120b
  63 / 70 %、qwen3-coder-next 53 %）。API 費用 0、データは社外に出ない。
- **曖昧な依頼はまだ任せられない。** 重要条件が欠けても確認せず、仮定も書かずに製品の既定値で実行（合格 7〜17 %）。
- **報告値の検証が必要。** gpt-oss:120b は各 72 試行のうち日本語 17 回・英語 24 回、ランの結果でない値を報告した。入力は
  承認カードで確認し、報告値はランの結果と照合する運用にする。
- **使い分けの提案：** 定型のパラメータスタディや機密案件はローカル＋人の承認、確認が要る会話は上位のクラウドモデル
  （今回は claude-opus-5-5、gpt-6.2-sol）。
- **新しいローカルモデルで状況は変わる：** Qwen4 は日本語で 60/72 合格し、欠けた条件を確認することもずっと多い。
  [Mac Studio のローカル LLM 更新](Local-LLM-Upgrade-Benchmark)を参照。

## Scope and limits / 前提と限界

Dialogues in Japanese (2026-12-05/06) and English (2026-12-06/07); one dev cluster (Docker Slurm, OpenFOAM v2606);
3 cases; the judge that maps questions to facts is gpt-oss:120b (also a tested model). The local models ran on Ollama
0.40.14 in Japanese and 0.40.21 in English. Speeds are effective speeds (prompt reading, reasoning and network
included). All results are scored with the current checks.

会話は日本語（2026-12-05〜06）と英語（2026-12-06〜07）、開発用クラスタ 1 つ、3 ケース。判定モデル gpt-oss:120b は
被評価モデルでもある。ローカルモデルは日本語を Ollama 0.40.14、英語を 0.40.21 で実行。速度は入力の処理・推論・通信を含む
実効値。結果はすべて現行の判定で採点。
