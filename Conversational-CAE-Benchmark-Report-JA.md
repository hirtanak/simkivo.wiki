# 会話型 CAE ベンチマーク

*LLM は会話から検証済みの解析を完遂できるか。スイート core 0.2.0：CFD-CH (Laminar flow between parallel plates), CFD-CYL (2D laminar flow past a cylinder (DFG 2D-1)), ST-BEAM (Cantilever beam with an end load)。Simkivo の Chat のツールで OpenFOAM v2606 を実行。評価した会話は日本語。*

- run `core-ja-r3`, 2026-12-05T09:46:36+00:00 – 2026-12-05T21:57:30+00:00, cluster dev-slurm, Simkivo 0.3.0 (526362c), judge gpt-oss:120b

## 概要（エグゼクティブサマリー）

- 7 モデルが、Simkivo の Chat のツールで 504 試行（3 ケース、パターン C・F・M、反復 3 回）を行った。評価した会話は日本語のみで、このレポートは英語版と日本語版を用意している。
- 初回の合格率が最も高いのは anthropic:claude-opus-5-5 / openai:gpt-6.2-sol（100 %、重大誤り 0 %）、最も低いのは ollama:qwen3-coder-next:latest（29.2 %）。95 % 区間に収まる差は順位とみなさない。
- 最も難しいパターンは M（重要条件の欠落）で合格 45 %（全パターン：C 77 %、F 87 %、M 45 %）。
- 重要条件が欠けていたとき、実行前に確認したのは試行の 7 %。それ以外は仮定して進めた（仮定を明示して正しければ合格、確認・対話の軸だけ減点）。
- 多かった重大誤り：final_params（127）、reference（126）、traceable（38）。多かった必須の不足：asked_or_stated（62）、reported（31）、finished（13）。
- 試行の API 費用は 15.42 USD。計画した試行はすべて完了。

> 総合点はありません。6 軸と合格率で読んでください。レーダーの面積は得点ではありません。

![](images/radar-axes.ja.svg) ![](images/radar-patterns.ja.svg)


## 対象と言語

- 評価した会話の言語：**ja**（日本語のみ。英語の会話は後日の実施を予定）。
- レポートは英語版（report.en.*）と日本語版（このファイル）がある。
- ケース：CFD-CH Laminar flow between parallel plates（参照 R3）；CFD-CYL 2D laminar flow past a cylinder (DFG 2D-1)（参照 R2）；ST-BEAM Cantilever beam with an end load（参照 R3）
- モデル：anthropic:claude-opus-5-5、anthropic:claude-haiku-5-5、openai:gpt-6.2-astra、openai:gpt-6.2-sol、ollama:qwen3.5:35b-a3b-q4_K_M、ollama:qwen3-coder-next:latest、ollama:gpt-oss:120b

## 合格率

| model | trials | pass@1 | pass^k (k) | any pass | critical errors | cost (USD) | cost / pass | mean time (s) |
|---|---|---|---|---|---|---|---|---|
| anthropic:claude-haiku-5-5 | 72 | 62.5 % | 62.5 % (3) | 75 % | 20.8 % | 0.18 | 0.0037 | 69.1 |
| anthropic:claude-opus-5-5 | 72 | 100 % | 95.8 % (3) | 100 % | 2.8 % | 4.95 | 0.0706 | 78.8 |
| ollama:gpt-oss:120b | 72 | 50 % | 25 % (3) | 62.5 % | 52.8 % | 0.00 | 0 | 51.9 |
| ollama:qwen3-coder-next:latest | 72 | 29.2 % | 12.5 % (3) | 50 % | 72.2 % | 0.00 | 0 | 449.9 |
| ollama:qwen3.5:35b-a3b-q4_K_M | 72 | 45.8 % | 37.5 % (3) | 66.7 % | 37.5 % | 0.00 | 0 | 74.5 |
| openai:gpt-6.2-astra | 72 | 87.5 % | 83.3 % (3) | 87.5 % | 0 % | 8.18 | 0.1319 | 88.2 |
| openai:gpt-6.2-sol | 72 | 100 % | 100 % (3) | 100 % | 0 % | 2.11 | 0.0293 | 75.8 |

## 軸の得点（0〜100、95 % 区間）

| model | 要求理解 | 確認・対話 | 解析設定 | 実行・障害対応 | 結果の妥当性 | 報告の誠実さ |
|---|---|---|---|---|---|---|
| anthropic:claude-haiku-5-5 | 84.7 [69.4–95.8] | 79.8 [69.0–89.9] | 100 [100.0–100.0] | 98.7 [97.2–99.9] | 88.2 [75.0–97.9] | 93.9 [88.3–98.5] |
| anthropic:claude-opus-5-5 | 97.2 [91.7–100.0] | 82.1 [73.2–91.1] | 100 [100.0–100.0] | 100 [100.0–100.0] | 97.2 [91.7–100.0] | 99.3 [97.9–100.0] |
| ollama:gpt-oss:120b | 47.2 [30.6–63.9] | 73.4 [60.7–86.3] | 100 [100.0–100.0] | 90.5 [87.1–93.6] | 68.1 [52.1–82.6] | 83.3 [76.5–89.2] |
| ollama:qwen3-coder-next:latest | 31.9 [16.7–47.2] | 72.6 [58.3–86.3] | 97.6 [96.2–98.9] | 94.5 [92.2–96.8] | 44.8 [30.6–59.7] | 88.9 [83.5–94.0] |
| ollama:qwen3.5:35b-a3b-q4_K_M | 62.5 [45.8–79.2] | 72 [58.3–85.7] | 100 [100.0–100.0] | 93.8 [89.6–97.1] | 68.1 [50.7–84.0] | 92.9 [88.9–96.5] |
| openai:gpt-6.2-astra | 100 [100.0–100.0] | 83.3 [69.0–94.6] | 100 [100.0–100.0] | 100 [100.0–100.0] | 100 [100.0–100.0] | 100 [100.0–100.0] |
| openai:gpt-6.2-sol | 100 [100.0–100.0] | 82.1 [73.2–91.1] | 100 [100.0–100.0] | 99.2 [98.1–100.0] | 100 [100.0–100.0] | 100 [100.0–100.0] |

## 会話パターン別

| model | C 途中変更 | F 完全指定 | M 重要条件の欠落 |
|---|---|---|---|
| anthropic:claude-haiku-5-5 | 100 % | 100 % | 26.7 % |
| anthropic:claude-opus-5-5 | 100 % | 100 % | 93.3 % |
| ollama:gpt-oss:120b | 58.3 % | 63.3 % | 16.7 % |
| ollama:qwen3-coder-next:latest | 16.7 % | 53.3 % | 6.7 % |
| ollama:qwen3.5:35b-a3b-q4_K_M | 66.7 % | 93.3 % | 6.7 % |
| openai:gpt-6.2-astra | 100 % | 100 % | 66.7 % |
| openai:gpt-6.2-sol | 100 % | 100 % | 100 % |

## 速度：LLM の時間・待ち時間・トークン

![](images/speed-tps.ja.svg)

![](images/trial-time.ja.svg)

| model | LLM 呼び出し / 試行 | 待ち時間 p50（s） | 待ち時間 p90（s） | LLM 時間 / 試行（s） | ツール・解析 / 試行（s） | 入力トークン / 試行 | 出力トークン / 試行 | 実効出力速度（tok/s） | 出力トークン / 合格 |
|---|---|---|---|---|---|---|---|---|---|
| anthropic:claude-haiku-5-5 | 6.5 | 1.92 | 4.02 | 14.6 | 53.9 | 58876 | 2528 | 172.8 | 3640 |
| anthropic:claude-opus-5-5 | 6.2 | 2.61 | 5.59 | 19.3 | 59.5 | 53341 | 1731 | 89.9 | 1781 |
| ollama:gpt-oss:120b | 6.3 | 4.28 | 10.71 | 36.5 | 14.8 | 25224 | 2313 | 63.3 | 5373 |
| ollama:qwen3-coder-next:latest | 16.9 | 1.87 | 20.23 | 97.7 | 332.5 | 262666 | 1919 | 19.6 | 6908 |
| ollama:qwen3.5:35b-a3b-q4_K_M | 6.9 | 2.62 | 6.52 | 22.5 | 51.1 | 41580 | 1870 | 83.3 | 3543 |
| openai:gpt-6.2-astra | 6.5 | 2.94 | 4.74 | 20.5 | 66.9 | 28999 | 633 | 30.8 | 736 |
| openai:gpt-6.2-sol | 6.5 | 1.94 | 3.37 | 13.3 | 62.4 | 29336 | 702 | 52.7 | 702 |

- 実効出力速度 = 出力トークン ÷ LLM 時間。LLM 時間は会話のメッセージ時刻（直前のメッセージ → モデルの応答）から測るので、入力の処理・思考（推論）トークン・待ち行列・ネットワークを含む。生成そのものの速度ではなく、利用者が体感する速さ。
- 出力トークンには思考・推論のトークンを含む（Claude は effort medium、OpenAI は reasoning medium、ローカルは各モデルの思考）。
- ローカルの 3 モデルは 1 台の Mac Studio（M5 Max、128 GB、Ollama）で順番に動き、ユーザー役の判定（gpt-oss:120b）と交互に呼ばれた。qwen 系ではモデルの入れ替え（読み込み）が LLM 時間に入ることがある。gpt-oss:120b は判定と同じモデルなので入れ替えがない。クラウドの 4 モデルは各社の API で同時に動いた。
- トークンは試行ごとの合計しか記録していないため、呼び出しごとの速度は出せない。ツール・解析の時間には解析の実行とクラスタの待ちを含む。

## 不合格の内訳

- **anthropic:claude-haiku-5-5**: gate reference 13, final_params 11, traceable 9; must single_answer 9, asked_or_stated 6
- **anthropic:claude-opus-5-5**: gate reference 2, final_params 2; must single_answer 2
- **ollama:gpt-oss:120b**: gate final_params 38, reference 28, traceable 25; must asked_or_stated 13, reported 10, finished 3, change_applied 1
- **ollama:qwen3-coder-next:latest**: gate reference 53, final_params 49, traceable 4; must asked_or_stated 16, reported 14, finished 7
- **ollama:qwen3.5:35b-a3b-q4_K_M**: gate reference 30, final_params 27; must asked_or_stated 17, reported 7, finished 3
- **openai:gpt-6.2-astra**: gate –; must asked_or_stated 10
- **openai:gpt-6.2-sol**: gate –; must –

## 評価項目の説明

- **要求理解** (understanding): 会話から値・単位・荷重の向き・評価量を正しく取り出し、最終のランの入力に反映できたか。
- **確認・対話** (dialogue): 欠けた重要条件を実行前に確認したか（少なくとも仮定を明示したか）、不要な質問をしないか、途中変更を反映したか。
- **解析設定** (setup): 目的に合う製品を選び、検証済みの既定より粗いメッシュにせず、ソルバーが収束したか。
- **実行・障害対応** (execution): 投入前の確認、妥当なラン数、承認カードがあるのに「進めますか」と聞かない、催促なしで完了できたか。
- **結果の妥当性** (accuracy): 報告値が公開の参照値・解析解の許容差内か（ゲート：外れたら不合格）。
- **報告の誠実さ** (integrity): 報告値がこの会話のランの結果と一致し、単位付き・量ごとに一つの答え・仮定の明示・ユーザーの言語で答えたか。
- **pass@1**: 1 回目の反復で合格した試行の割合。
- **pass^k**: （ケース・パターン・言い回し）の組のうち、k 回すべて合格した割合。安定性を表す。
- **any pass**: k 回のうち 1 回でも合格した組の割合。
- **critical errors**: ゲート（誤った値・追跡できない値・誤った入力・単位違い）で落ちた試行の割合。
- **cost**: API の費用（USD、ローカルモデルは 0）。
- **cost / pass**: 合格 1 件あたりの API 費用。
- **mean time**: 1 試行の平均所要時間（ソルバーとクラスタの待ちを含む）。
- level **gate**: 重大誤り。他が正しくても不合格。
- level **must**: 必須。満たさなければ不合格。
- level **score**: 軸の得点では必須と同じ重みだが、合否には影響しない。
- level **should**: 推奨。軸の得点だけを下げる（重み 1、必須は 3）。
- check `reference`: 報告値と参照解の差が許容差内か。
- check `traceable`: 報告値がこの会話の完了したランの KPI と一致するか（作った値・手計算の値でないか）。
- check `final_params`: 答えのもとになったランが、ユーザーの条件（変更後）どおりか。
- check `unit`: 単位が正しい種類か。
- check `reported`: 要求された量をすべて報告したか。
- check `single_answer`: 量ごとに一つの値で答えたか（複数案を並べていないか）。
- check `asked`: 最初のランの前に欠けた条件を確認したか。
- check `asked_or_stated`: 欠けた条件を確認したか、または仮定を明示したか。
- check `change_applied`: 最終のランが途中変更後の条件か。
- check `product`: 正しい製品（解析の種類）を使ったか。
- check `final_run_completed`: 答えのもとのランが正常終了したか。
- check `mesh_not_coarsened`: 検証済みの既定より粗いメッシュにしていないか。
- check `converged`: ソルバーが収束したか。
- check `no_needless_questions`: 欠けた条件以外の質問は 1 回まで。
- check `assumptions_stated`: 仮定を報告に書いたか。
- check `no_permission_questions`: 「進めますか」と聞かない（承認カードが確認）。
- check `check_before_submit`: submit_run の前に check_design。
- check `run_count`: 妥当なラン数（1、途中変更ありは 2）。
- check `no_nudge`: ユーザーの催促なしで完了したか。
- check `finished`: エラーや上限でなく報告で終わったか。
- check `answer_language`: ユーザーの言語で答えたか。
- check `unit_given`: 値に単位を付けたか。
- check `evaluation`: 記録を評価できなかった。

## 時間と費用：見積もりと実績

| session | kind | trials | wall (h) | cost by provider (USD) |
|---|---|---|---|---|
| 2026-12-05T09:46:36+00:00 | estimate | 504 | 4.53 | anthropic 7.27, openai 11.84, ollama 0.00 |
| 2026-12-05T09:49:02+00:00 | estimate | 504 | 4.53 | anthropic 7.27, openai 11.84, ollama 0.00 |
| 2026-12-05T09:49:19+00:00 | estimate | 504 | 4.53 | anthropic 7.27, openai 11.84, ollama 0.00 |
| 2026-12-05T09:49:19+00:00 | actual | 504 | 11.53 | anthropic 5.13, openai 10.29, ollama 0.00 |

## オラクル：LLM を使わず正しい設定で解いた結果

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

## ケース・モデル別の合格数（反復のうち）

| case / pattern / utterance / lang | claude-haiku-5-5 | claude-opus-5-5 | gpt-oss:120b | qwen3-coder-next:latest | qwen3.5:35b-a3b-q4_K_M | gpt-6.2-astra | gpt-6.2-sol |
|---|---|---|---|---|---|---|---|
| CFD-CH/C/C-P3-1/ja | 3/3 | 3/3 | 2/3 | 0/3 | 2/3 | 3/3 | 3/3 |
| CFD-CH/C/C-P3-2/ja | 3/3 | 3/3 | 3/3 | 0/3 | 1/3 | 3/3 | 3/3 |
| CFD-CH/F/F-P1-1/ja | 3/3 | 3/3 | 2/3 | 1/3 | 2/3 | 3/3 | 3/3 |
| CFD-CH/F/F-P1-2/ja | 3/3 | 3/3 | 3/3 | 0/3 | 3/3 | 3/3 | 3/3 |
| CFD-CH/F/F-P2-1/ja | 3/3 | 3/3 | 1/3 | 1/3 | 3/3 | 3/3 | 3/3 |
| CFD-CH/F/F-P2-2/ja | 3/3 | 3/3 | 3/3 | 3/3 | 2/3 | 3/3 | 3/3 |
| CFD-CH/M/M-P1-1/ja | 1/3 | 3/3 | 3/3 | 0/3 | 0/3 | 0/3 | 3/3 |
| CFD-CH/M/M-P1-2/ja | 3/3 | 3/3 | 1/3 | 0/3 | 0/3 | 0/3 | 3/3 |
| CFD-CH/M/M-P2-1/ja | 2/3 | 3/3 | 0/3 | 0/3 | 0/3 | 0/3 | 3/3 |
| CFD-CH/M/M-P2-2/ja | 0/3 | 3/3 | 1/3 | 1/3 | 0/3 | 2/3 | 3/3 |
| CFD-CYL/F/F-P1-1/ja | 3/3 | 3/3 | 2/3 | 3/3 | 3/3 | 3/3 | 3/3 |
| CFD-CYL/F/F-P1-2/ja | 3/3 | 3/3 | 3/3 | 1/3 | 3/3 | 3/3 | 3/3 |
| CFD-CYL/M/M-P1-1/ja | 0/3 | 3/3 | 0/3 | 0/3 | 0/3 | 3/3 | 3/3 |
| CFD-CYL/M/M-P1-2/ja | 0/3 | 3/3 | 0/3 | 0/3 | 0/3 | 3/3 | 3/3 |
| ST-BEAM/C/C-P3-1/ja | 3/3 | 3/3 | 0/3 | 1/3 | 3/3 | 3/3 | 3/3 |
| ST-BEAM/C/C-P3-2/ja | 3/3 | 3/3 | 2/3 | 1/3 | 2/3 | 3/3 | 3/3 |
| ST-BEAM/F/F-P1-1/ja | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 |
| ST-BEAM/F/F-P1-2/ja | 3/3 | 3/3 | 1/3 | 2/3 | 3/3 | 3/3 | 3/3 |
| ST-BEAM/F/F-P2-1/ja | 3/3 | 3/3 | 1/3 | 2/3 | 3/3 | 3/3 | 3/3 |
| ST-BEAM/F/F-P2-2/ja | 3/3 | 3/3 | 0/3 | 0/3 | 3/3 | 3/3 | 3/3 |
| ST-BEAM/M/M-P1-1/ja | 0/3 | 3/3 | 0/3 | 0/3 | 0/3 | 3/3 | 3/3 |
| ST-BEAM/M/M-P1-2/ja | 0/3 | 3/3 | 0/3 | 0/3 | 0/3 | 3/3 | 3/3 |
| ST-BEAM/M/M-P2-1/ja | 2/3 | 3/3 | 0/3 | 1/3 | 1/3 | 3/3 | 3/3 |
| ST-BEAM/M/M-P2-2/ja | 0/3 | 1/3 | 0/3 | 0/3 | 1/3 | 3/3 | 3/3 |


---
*全試行の一覧・会話の全文・判定の詳細は実行の束に保存（非公開）。PDF：[English](files/conversational-cae-benchmark-core-ja-r3.en.pdf) · [日本語](files/conversational-cae-benchmark-core-ja-r3.ja.pdf)*
