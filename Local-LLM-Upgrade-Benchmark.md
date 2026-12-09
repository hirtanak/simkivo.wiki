# Local LLM upgrade on a Mac Studio / Mac Studio のローカル LLM 更新

**Which open model should run Simkivo's chat on one Mac Studio?** — Mac Studio 1 台で Simkivo の Chat を動かすなら、どのオープンモデルか

A follow-up to the [Conversational CAE Benchmark](Conversational-CAE-Benchmark): the same suite (3 cases × 24
dialogues × 3 repetitions, now in Japanese **and English**) run on newer local models — Qwen4, a Japanese-fix build of
Qwen4, Qwen3.6, Qwen3.8 and NVIDIA Nemotron 3.5 Super — on a Mac Studio (M5 Max, 128 GB, Ollama).

[会話型 CAE ベンチマーク](Conversational-CAE-Benchmark)の続編。同じスイート（3 ケース × 24 の会話 × 3 回、今回は日本語と
**英語**）を、新しいローカルモデル（Qwen4、Qwen4 の日本語向け修正版、Qwen3.6、Qwen3.8、NVIDIA Nemotron 3.5 Super）で
Mac Studio（M5 Max、128 GB、Ollama）上で実行した。

| Full report / 全文 | PDF |
|---|---|
| [English](https://github.com/hirtanak/simkivo/wiki/Local-LLM-Upgrade-Benchmark-Report-EN) | [EN PDF](files/local-llm-upgrade-core-ja-r3-o21.en.pdf) |
| [日本語](https://github.com/hirtanak/simkivo/wiki/Local-LLM-Upgrade-Benchmark-Report-JA) | [JA PDF](files/local-llm-upgrade-core-ja-r3-o21.ja.pdf) |

![](images/local-llm-radar-axes.en.svg)

## Results / 結果

Passed trials out of 72 per language (scored with the current checks, the same as the full reports). M = a key
condition is missing (the model should ask or state its assumption), 30 trials per language.

言語ごとに 72 試行中の合格数（全文レポートと同じ現行の判定）。M は重要条件の欠落（確認するか仮定を明示すべき）で各言語 30 試行。

| model | Ollama | passed ja | passed en | M ja | M en | decode tok/s |
|---|---|---|---|---|---|---|
| **qwen4-ja:35b-a3b-iq4xs** (see below) | 0.40.21 | **60** | **63** | 18 | **21** | 94 |
| qwen4:35b-a3b (official, MLX nvfp4) | 0.40.21 | **60** | 49 | 18 | 9 | 91 |
| nemotron-3.5-super:120b-a12b | 0.40.21 | 44 | 48 | 5 | 7 | 63 |
| qwen3.6:35b-a3b | 0.40.21 | 40 | 42 | 4 | 6 | 155 |
| qwen3.6:35b-a3b | 0.40.14 | 46 | – | 7 | – | – |
| qwen3.8:27b | 0.40.14 | 38 | – | 5 | – | 54 |
| qwen3.5:35b-a3b-q4_K_M (previous default) | 0.40.14 / 0.40.21 | 38 | 35 | 2 | 4 | 123 |
| gpt-oss:120b | 0.40.14 / 0.40.21 | 31 | 29 | 5 | 4 | 79 |
| *claude-opus-5-5 (cloud, reference)* | – | *70* | *71* | *28* | *29* | – |
| *gpt-6.2-sol (cloud, reference)* | – | *72* | *63* | *30* | *24* | – |

Decode tok/s: separate measurement (~3k-token prompt, 512 tokens, thinking off). Previous-run models: Japanese on
Ollama 0.40.14, English on 0.40.21. Model sizes in memory: qwen4 36 GB, qwen4-ja 32 GB, nemotron 107 GB.

decode tok/s は別に測った生成速度（入力約 3k トークン、出力 512、思考オフ）。前回のモデルは日本語を Ollama 0.40.14、
英語を 0.40.21 で実行。メモリ上のサイズ：qwen4 36 GB、qwen4-ja 32 GB、nemotron 107 GB。

## Japanese text quality / 日本語の質

Qwen4 is known to drop words of other languages into Japanese answers ([Qwen4-35B-A3B discussion #45](https://huggingface.co/Qwen/Qwen4-35B-A3B/discussions/45)).
Measured on the Japanese trials (assistant prose only; code, math, tables, units and capitalised names ignored):

Qwen4 は日本語の回答に他言語の語が混じることが報告されている。日本語の試行で測った結果（アシスタントの文章のみ。
コード・数式・表・単位・大文字始まりの固有名は除外）：

| model | Chinese-only characters / 簡体字 | Hangul / ハングル | English words / 英単語 |
|---|---|---|---|
| qwen4-ja | **0 %** | 0 % | 19 % |
| qwen4 (official) | 11 % | 1.4 % | 19 % |
| qwen3.6 | 7 % | 0 % | 4 % |
| nemotron-3.5-super | 0 % | 0 % | 3 % |
| cloud models / クラウド | 0 % | 0 % | 0–3 % |

Share of trials with at least one such character or word (e.g. 发, 请, 质; "steady", "adequate").
該当する文字や語が 1 つでもあった試行の割合（例：发・请・质、"steady"・"adequate"）。

## What qwen4-ja is / qwen4-ja とは

**Not an official Qwen release.** It is the community build
[mattyatea/Qwen4-35B-A3B-UD-IQ4_XS-JA-NoZhLeak-GGUF](https://huggingface.co/mattyatea/Qwen4-35B-A3B-UD-IQ4_XS-JA-NoZhLeak-GGUF)
(Apache 2.0) of [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) UD-IQ4_XS, itself a
quantization of [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) (Apache 2.0). The only change: in the
output layer (`output.weight`, one row per vocabulary token) the rows of 28,428 of 248,320 tokens are set to zero bytes
— tokens with Han characters outside JIS X 0213 (simplified Chinese), Bopomofo, Hangul, and 20 Chinese-only function
words. A zero row gives a logit of exactly 0, which `top_k` ≤ 40 or `min_p` ≥ 0.01 always cuts off. The model can no
longer write Chinese or Korean; reading them, the transformer layers, tokenizer and chat template are unchanged. It is
not an "uncensored"/abliterated variant. Imported into Ollama from the split GGUF with the official qwen4 renderer and
parser and `min_p 0.05`.

**公式の Qwen ではない。** コミュニティ版 [mattyatea/Qwen4-35B-A3B-UD-IQ4_XS-JA-NoZhLeak-GGUF](https://huggingface.co/mattyatea/Qwen4-35B-A3B-UD-IQ4_XS-JA-NoZhLeak-GGUF)
（Apache 2.0）で、元は [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) の UD-IQ4_XS
（[Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) の量子化）。変更は出力層（`output.weight`、語彙 1 語に 1 行）
だけで、248,320 語のうち 28,428 語の行を 0 バイトにしている（JIS X 0213 にない漢字＝簡体字、注音、ハングル、中国語にしか
ない機能語 20 語）。0 の行はロジットがちょうど 0 になり、`top_k` 40 以下か `min_p` 0.01 以上で必ず候補から外れる。
中国語・韓国語は書けなくなるが、読むことや本体の層・トークナイザ・テンプレートは元のまま。検閲解除（abliterated）版ではない。
Ollama には分割 GGUF から取り込み、公式 qwen4 の renderer/parser と `min_p 0.05` を設定した。

A multilingual LoRA that claims to remove English-word leakage
([LPFchan/Qwen4-35B-A3B-Multilingual-Fix-LoRA](https://huggingface.co/LPFchan/Qwen4-35B-A3B-Multilingual-Fix-LoRA))
did not reduce English words in a small llama-server test (24 answers), and Ollama 0.40.21 no longer loads LoRA
adapters, so it was not used.

英単語の混入を抑えるとされる LoRA は、llama-server での小規模な試験（24 回答）で英単語を減らさず、Ollama 0.40.21 は LoRA に
対応しないため使わなかった。

## Findings / わかったこと

- **Qwen4 is a step change for local use.** 60/72 in Japanese (previous default qwen3.5: 38/72) and the only local
  model that often asks for a missing condition (M 18/30; others 2–7).
- **qwen4-ja keeps that accuracy and removes Chinese characters.** Same 60/72 in Japanese, 63/72 in English
  (gpt-6.2-sol: 63/72), 0 % Chinese-only characters. English words in Japanese prose (19 %) remain.
- **The two Qwen4 builds differ in English.** Official qwen4 fell to 49/72 in English, almost all in M (9/30 vs 21/30
  for qwen4-ja). The builds differ in quantization (MLX nvfp4 vs GGUF IQ4_XS), engine and sampling (`min_p`); which
  of these matters is not isolated.
- **Ollama 0.40.21 hurt qwen3.6.** 46 → 40/72 in Japanese, and 4 answers that repeated until the 10-minute timeout
  (no such loops with Qwen4). Simkivo now caps local answers (`SIMKIVO_LLM_MAX_TOKENS`, default 16000).
- **Nemotron 3.5 Super writes clean Japanese but is slow and large** (≈ 70 s per trial, 107 GB loaded).
- **Chosen default:** qwen4-ja:35b-a3b-iq4xs.

- **Qwen4 はローカル用途で大きく前進。** 日本語 60/72（従来の既定 qwen3.5 は 38/72）。条件が欠けたときに確認することが
  多いのはローカルではこれだけ（M 18/30、他は 2〜7）。
- **qwen4-ja は正確さを保ったまま簡体字をなくす。** 日本語 60/72、英語 63/72（gpt-6.2-sol と同じ）、簡体字 0 %。日本語の
  文章への英単語の混入（19 %）は残る。
- **2 つの Qwen4 は英語で差が出た。** 公式版は英語で 49/72 に下がり、ほぼ M（9/30、qwen4-ja は 21/30）。量子化（MLX nvfp4 と
  GGUF IQ4_XS）・エンジン・サンプリング（`min_p`）が違い、どれが効いたかは切り分けていない。
- **Ollama 0.40.21 で qwen3.6 は悪化。** 日本語 46 → 40/72、10 分のタイムアウトまで繰り返す回答が 4 回（Qwen4 では 0 回）。
  Simkivo はローカルの回答の長さに上限を設けた（`SIMKIVO_LLM_MAX_TOKENS`、既定 16000）。
- **Nemotron 3.5 Super は日本語がきれいだが遅く大きい**（1 試行約 70 秒、読み込み 107 GB）。
- **採用した既定モデル：** qwen4-ja:35b-a3b-iq4xs。

## Scope and limits / 前提と限界

One Mac Studio, one dev cluster (Docker Slurm, OpenFOAM v2606), 3 cases, 72 trials per model and language: differences
of a few trials are within noise (the full reports give 95 % intervals). The judge that maps questions to facts is
gpt-oss:120b, which does not fit in memory together with nemotron or qwen4, so those trials include model swaps. The
language-quality figures are a lexical check, not a human review. Runs 2026-12-06/07.

Mac Studio 1 台、開発用クラスタ 1 つ（Docker の Slurm、OpenFOAM v2606）、3 ケース、モデル・言語ごとに 72 試行。数試行の差は
誤差の範囲（全文レポートに 95 % 区間）。質問を事実に対応付ける判定モデル gpt-oss:120b は nemotron や qwen4 と同時にメモリに
載らず、その試行にはモデルの入れ替えを含む。日本語の質の数字は字句の検査で、人によるレビューではない。実施 2026-12-06〜07。
