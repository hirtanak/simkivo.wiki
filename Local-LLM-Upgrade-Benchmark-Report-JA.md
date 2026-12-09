# 会話型 CAE ベンチマーク

*[Mac Studio のローカル LLM 更新](Local-LLM-Upgrade-Benchmark)の全文レポート。概要・日本語の混入・qwen4-ja の説明はそちら。*

*LLM は会話から検証済みの解析を完遂できるか。スイート core 0.2.0：CFD-CH (Laminar flow between parallel plates), CFD-CYL (2D laminar flow past a cylinder (DFG 2D-1)), ST-BEAM (Cantilever beam with an end load)。Simkivo の Chat のツールで OpenFOAM v2606 を実行。評価した会話は日本語・英語。*

- run `core-ja-r3-o21`, 2026-12-06T06:22:44+00:00 – 2026-12-09T10:41:33+00:00, cluster dev-slurm, Simkivo 0.4.2 (0bcc054), judge gpt-oss:120b

## 概要（エグゼクティブサマリー）

- 4 モデルが、Simkivo の Chat のツールで 576 試行（3 ケース、パターン C・F・M、反復 3 回）を行った。評価した会話は日本語・英語のみで、このレポートは英語版と日本語版を用意している。
- 初回の合格率が最も高いのは ollama:qwen4-ja:35b-a3b-iq4xs（85.4 %、重大誤り 13.2 %）、最も低いのは ollama:qwen3.6:35b-a3b（60.4 %）。95 % 区間に収まる差は順位とみなさない。
- 最も難しいパターンは M（重要条件の欠落）で合格 37 %（全パターン：C 93 %、F 95 %、M 37 %）。
- 重要条件が欠けていたとき、実行前に確認したのは試行の 1 %。それ以外は仮定して進めた（仮定を明示して正しければ合格、確認・対話の軸だけ減点）。
- 多かった重大誤り：reference（146）、final_params（104）、traceable（9）。多かった必須の不足：asked_or_stated（70）、single_answer（16）、reported（13）。
- 試行の API 費用は 0.00 USD。計画した試行はすべて完了。

> 総合点はありません。6 軸と合格率で読んでください。レーダーの面積は得点ではありません。

![](images/local-llm-radar-axes.ja.svg) ![](images/local-llm-radar-patterns.ja.svg)

## 対象と言語

- 評価した会話の言語：**ja・en**（言語別の表を参照）。
- レポートは英語版（report.en.*）と日本語版（このファイル）がある。
- ケース：CFD-CH Laminar flow between parallel plates（参照 R3）；CFD-CYL 2D laminar flow past a cylinder (DFG 2D-1)（参照 R2）；ST-BEAM Cantilever beam with an end load（参照 R3）
- モデル：ollama:qwen4:35b-a3b、ollama:qwen3.6:35b-a3b、ollama:nemotron-3.5-super:120b-a12b、ollama:qwen4-ja:35b-a3b-iq4xs

## 合格率

| model | trials | pass@1 | pass^k (k) | any pass | critical errors | cost (USD) | cost / pass | mean time (s) |
|---|---|---|---|---|---|---|---|---|
| ollama:nemotron-3.5-super:120b-a12b | 144 | 64.6 % | 50 % (3) | 77.1 % | 21.5 % | 0.00 | 0 | 84.7 |
| ollama:qwen3.6:35b-a3b | 144 | 60.4 % | 37.5 % (3) | 77.1 % | 22.9 % | 0.00 | 0 | 63.6 |
| ollama:qwen4-ja:35b-a3b-iq4xs | 144 | 85.4 % | 81.2 % (3) | 89.6 % | 13.2 % | 0.00 | 0 | 59.2 |
| ollama:qwen4:35b-a3b | 144 | 79.2 % | 58.3 % (3) | 89.6 % | 16 % | 0.00 | 0 | 53.0 |

## 軸の得点（0〜100、95 % 区間）

| model | 要求理解 | 確認・対話 | 解析設定 | 実行・障害対応 | 結果の妥当性 | 報告の誠実さ |
|---|---|---|---|---|---|---|
| ollama:nemotron-3.5-super:120b-a12b | 79.2 [68.1–89.6] | 76.5 [67.8–84.5] | 100 [100.0–100.0] | 99.9 [99.8–100.0] | 80.2 [69.4–89.9] | 96.9 [95.1–98.5] |
| ollama:qwen3.6:35b-a3b | 77.8 [68.1–86.8] | 72 [62.2–81.2] | 99.9 [99.6–100.0] | 96.9 [94.8–98.6] | 80.9 [70.8–89.9] | 93.4 [91.1–95.6] |
| ollama:qwen4-ja:35b-a3b-iq4xs | 86.8 [76.4–95.1] | 81.2 [74.7–87.5] | 100 [100.0–100.0] | 99.9 [99.7–100.0] | 86.8 [76.4–95.1] | 99.6 [98.9–100.0] |
| ollama:qwen4:35b-a3b | 84 [75.7–91.7] | 78.9 [71.4–86.0] | 100 [100.0–100.0] | 99.8 [99.4–100.0] | 85.4 [76.4–93.1] | 98.7 [97.7–99.5] |

## 会話パターン別

| model | C 途中変更 | F 完全指定 | M 重要条件の欠落 |
|---|---|---|---|
| ollama:nemotron-3.5-super:120b-a12b | 91.7 % | 96.7 % | 20 % |
| ollama:qwen3.6:35b-a3b | 87.5 % | 85 % | 16.7 % |
| ollama:qwen4-ja:35b-a3b-iq4xs | 100 % | 100 % | 65 % |
| ollama:qwen4:35b-a3b | 91.7 % | 100 % | 45 % |

## 速度：LLM の時間・待ち時間・トークン

![](images/local-llm-speed-tps.ja.svg)

![](images/local-llm-trial-time.ja.svg)

| model | LLM 呼び出し / 試行 | 待ち時間 p50（s） | 待ち時間 p90（s） | LLM 時間 / 試行（s） | ツール・解析 / 試行（s） | 入力トークン / 試行 | 出力トークン / 試行 | 実効出力速度（tok/s） | 出力トークン / 合格 |
|---|---|---|---|---|---|---|---|---|---|
| ollama:nemotron-3.5-super:120b-a12b | 6.4 | 6.24 | 15.29 | 51.6 | 32.9 | 44493 | 3175 | 61.6 | 4970 |
| ollama:qwen3.6:35b-a3b | 6.9 | 1.96 | 6.03 | 22.4 | 40.7 | 42176 | 3829 | 170.9 | 6725 |
| ollama:qwen4-ja:35b-a3b-iq4xs | 6.6 | 2.41 | 5.18 | 20 | 39.1 | 39407 | 1682 | 84.2 | 1969 |
| ollama:qwen4:35b-a3b | 6.4 | 2.04 | 4.06 | 15.5 | 37.4 | 37900 | 1643 | 105.9 | 2171 |

- 実効出力速度 = 出力トークン ÷ LLM 時間。LLM 時間は会話のメッセージ時刻（直前のメッセージ → モデルの応答）から測るので、入力の処理・思考（推論）トークン・待ち行列・ネットワークを含む。生成そのものの速度ではなく、利用者が体感する速さ。
- 出力トークンには思考・推論のトークンを含む（Claude は effort medium、OpenAI は reasoning medium、ローカルは各モデルの思考）。
- ローカルの 4 モデルは 1 台の Mac Studio（M5 Max、128 GB、Ollama）で順番に動き、ユーザー役の判定（gpt-oss:120b）と交互に呼ばれた。モデルの入れ替え（読み込み）が LLM 時間に入ることがある。
- トークンは試行ごとの合計しか記録していないため、呼び出しごとの速度は出せない。ツール・解析の時間には解析の実行とクラスタの待ちを含む。

## 不合格の内訳

- **ollama:nemotron-3.5-super:120b-a12b**: gate reference 41, final_params 30, traceable 2; must asked_or_stated 19, single_answer 9, reported 2
- **ollama:qwen3.6:35b-a3b**: gate reference 41, final_params 32, traceable 3; must asked_or_stated 35, reported 11, finished 3, single_answer 2
- **ollama:qwen4-ja:35b-a3b-iq4xs**: gate reference 31, final_params 19, traceable 1; must asked_or_stated 4, single_answer 1
- **ollama:qwen4:35b-a3b**: gate reference 33, final_params 23, traceable 3; must asked_or_stated 12, single_answer 4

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
*全試行の一覧・会話の全文・判定の詳細は実行の束に保存（非公開）。PDF：[English](files/local-llm-upgrade-core-ja-r3-o21.en.pdf) · [日本語](files/local-llm-upgrade-core-ja-r3-o21.ja.pdf)*
