# 会話型 CAE ベンチマーク

*LLM は会話から検証済みの解析を完遂できるか。スイート core 0.2.0：CFD-CH (Laminar flow between parallel plates), CFD-CYL (2D laminar flow past a cylinder (DFG 2D-1)), ST-BEAM (Cantilever beam with an end load)。Simkivo の Chat のツールで OpenFOAM v2606 を実行。評価した会話は日本語・英語。*

- run `core-ja-r3`, 2026-12-05T09:46:36+00:00 – 2026-12-09T10:41:28+00:00, cluster dev-slurm, Simkivo 0.4.2 (0bcc054), judge gpt-oss:120b

## 概要（エグゼクティブサマリー）

- 7 モデルが、Simkivo の Chat のツールで 936 試行（3 ケース、パターン C・F・M、反復 3 回）を行った。評価した会話は日本語・英語のみで、このレポートは英語版と日本語版を用意している。
- 初回の合格率が最も高いのは anthropic:claude-opus-5-5（100 %、重大誤り 1.4 %）、最も低いのは ollama:qwen3-coder-next:latest（29.2 %）。95 % 区間に収まる差は順位とみなさない。
- 最も難しいパターンは M（重要条件の欠落）で合格 47 %（全パターン：C 77 %、F 88 %、M 47 %）。
- 重要条件が欠けていたとき、実行前に確認したのは試行の 5 %。それ以外は仮定して進めた（仮定を明示して正しければ合格、確認・対話の軸だけ減点）。
- 多かった重大誤り：final_params（220）、reference（197）、traceable（91）。多かった必須の不足：asked_or_stated（116）、reported（55）、single_answer（23）。
- 試行の API 費用は 30.23 USD。計画した試行はすべて完了。

> 総合点はありません。6 軸と合格率で読んでください。レーダーの面積は得点ではありません。

![](images/radar-axes.ja.svg) ![](images/radar-patterns.ja.svg)

## 対象と言語

- 評価した会話の言語：**ja・en**（言語別の表を参照）。
- レポートは英語版（report.en.*）と日本語版（このファイル）がある。
- ケース：CFD-CH Laminar flow between parallel plates（参照 R3）；CFD-CYL 2D laminar flow past a cylinder (DFG 2D-1)（参照 R2）；ST-BEAM Cantilever beam with an end load（参照 R3）
- モデル：anthropic:claude-opus-5-5、anthropic:claude-haiku-5-5、openai:gpt-6.2-astra、openai:gpt-6.2-sol、ollama:qwen3.5:35b-a3b-q4_K_M、ollama:qwen3-coder-next:latest、ollama:gpt-oss:120b

## 合格率

| model | trials | pass@1 | pass^k (k) | any pass | critical errors | cost (USD) | cost / pass | mean time (s) |
|---|---|---|---|---|---|---|---|---|
| anthropic:claude-haiku-5-5 | 144 | 60.4 % | 58.3 % (3) | 77.1 % | 25.7 % | 0.35 | 0.0037 | 63.9 |
| anthropic:claude-opus-5-5 | 144 | 100 % | 95.8 % (3) | 100 % | 1.4 % | 9.75 | 0.0691 | 78.0 |
| ollama:gpt-oss:120b | 144 | 43.8 % | 25 % (3) | 60.4 % | 53.5 % | 0.00 | 0 | 49.0 |
| ollama:qwen3-coder-next:latest | 72 | 29.2 % | 12.5 % (3) | 50 % | 72.2 % | 0.00 | 0 | 449.9 |
| ollama:qwen3.5:35b-a3b-q4_K_M | 144 | 43.8 % | 33.3 % (3) | 66.7 % | 41.7 % | 0.00 | 0 | 68.4 |
| openai:gpt-6.2-astra | 144 | 85.4 % | 83.3 % (3) | 85.4 % | 0 % | 15.99 | 0.1311 | 88.2 |
| openai:gpt-6.2-sol | 144 | 93.8 % | 91.7 % (3) | 95.8 % | 2.1 % | 4.14 | 0.0307 | 71.9 |

## 軸の得点（0〜100、95 % 区間）

| model | 要求理解 | 確認・対話 | 解析設定 | 実行・障害対応 | 結果の妥当性 | 報告の誠実さ |
|---|---|---|---|---|---|---|
| anthropic:claude-haiku-5-5 | 79.2 [68.8–88.2] | 79.5 [71.7–86.6] | 100 [100.0–100.0] | 97.6 [95.6–99.2] | 86.8 [78.5–94.1] | 90.2 [85.5–94.6] |
| anthropic:claude-opus-5-5 | 98.6 [95.8–100.0] | 81.8 [75.6–88.1] | 100 [100.0–100.0] | 100 [100.0–100.0] | 98.6 [95.8–100.0] | 99.7 [99.0–100.0] |
| ollama:gpt-oss:120b | 46.5 [34.7–58.3] | 72.2 [62.8–81.2] | 100 [100.0–100.0] | 90.1 [87.4–92.5] | 71.4 [60.4–82.8] | 82.1 [76.9–86.8] |
| ollama:qwen3-coder-next:latest | 31.9 [16.7–47.2] | 72.6 [58.3–86.3] | 97.6 [96.2–98.9] | 94.5 [92.2–96.8] | 44.8 [30.6–59.7] | 88.9 [83.5–94.0] |
| ollama:qwen3.5:35b-a3b-q4_K_M | 58.7 [46.5–70.8] | 71.6 [62.3–80.9] | 100 [100.0–100.0] | 95 [92.6–97.1] | 66.7 [54.9–78.1] | 92.7 [89.8–95.4] |
| openai:gpt-6.2-astra | 100 [100.0–100.0] | 80.1 [70.5–88.4] | 100 [100.0–100.0] | 100 [100.0–100.0] | 100 [100.0–100.0] | 100 [100.0–100.0] |
| openai:gpt-6.2-sol | 97.9 [93.8–100.0] | 81.2 [74.4–87.8] | 100 [100.0–100.0] | 97.7 [94.0–99.9] | 100 [100.0–100.0] | 98.2 [94.5–100.0] |

## 会話パターン別

| model | C 途中変更 | F 完全指定 | M 重要条件の欠落 |
|---|---|---|---|
| anthropic:claude-haiku-5-5 | 91.7 % | 96.7 % | 26.7 % |
| anthropic:claude-opus-5-5 | 100 % | 100 % | 95 % |
| ollama:gpt-oss:120b | 45.8 % | 66.7 % | 15 % |
| ollama:qwen3-coder-next:latest | 16.7 % | 53.3 % | 6.7 % |
| ollama:qwen3.5:35b-a3b-q4_K_M | 66.7 % | 85 % | 10 % |
| openai:gpt-6.2-astra | 100 % | 100 % | 63.3 % |
| openai:gpt-6.2-sol | 87.5 % | 100 % | 90 % |

## 速度：LLM の時間・待ち時間・トークン

![](images/speed-tps.ja.svg)

![](images/trial-time.ja.svg)

| model | LLM 呼び出し / 試行 | 待ち時間 p50（s） | 待ち時間 p90（s） | LLM 時間 / 試行（s） | ツール・解析 / 試行（s） | 入力トークン / 試行 | 出力トークン / 試行 | 実効出力速度（tok/s） | 出力トークン / 合格 |
|---|---|---|---|---|---|---|---|---|---|
| anthropic:claude-haiku-5-5 | 6.4 | 1.9 | 3.89 | 14.1 | 49.3 | 56868 | 2396 | 170.2 | 3594 |
| anthropic:claude-opus-5-5 | 6.2 | 2.69 | 5.37 | 19.1 | 58.9 | 53101 | 1709 | 89.7 | 1746 |
| ollama:gpt-oss:120b | 6.1 | 4.15 | 11.08 | 34.1 | 14.4 | 24050 | 2241 | 65.8 | 5379 |
| ollama:qwen3-coder-next:latest | 16.9 | 1.87 | 20.23 | 97.7 | 332.5 | 262666 | 1919 | 19.6 | 6908 |
| ollama:qwen3.5:35b-a3b-q4_K_M | 7 | 2.25 | 5.22 | 19.4 | 48.1 | 42733 | 1789 | 92.3 | 3528 |
| openai:gpt-6.2-astra | 6.4 | 2.95 | 4.7 | 22.3 | 65.3 | 28636 | 590 | 26.5 | 697 |
| openai:gpt-6.2-sol | 6.5 | 1.98 | 3.35 | 13.4 | 57.8 | 29097 | 656 | 48.9 | 699 |

- 実効出力速度 = 出力トークン ÷ LLM 時間。LLM 時間は会話のメッセージ時刻（直前のメッセージ → モデルの応答）から測るので、入力の処理・思考（推論）トークン・待ち行列・ネットワークを含む。生成そのものの速度ではなく、利用者が体感する速さ。
- 出力トークンには思考・推論のトークンを含む（Claude は effort medium、OpenAI は reasoning medium、ローカルは各モデルの思考）。
- ローカルの 3 モデルは 1 台の Mac Studio（M5 Max、128 GB、Ollama）で順番に動き、ユーザー役の判定（gpt-oss:120b）と交互に呼ばれた。モデルの入れ替え（読み込み）が LLM 時間に入ることがある。gpt-oss:120b は判定と同じモデルなので入れ替えがない。 クラウドの 4 モデルは各社の API で同時に動いた。
- トークンは試行ごとの合計しか記録していないため、呼び出しごとの速度は出せない。ツール・解析の時間には解析の実行とクラスタの待ちを含む。

## 不合格の内訳

- **anthropic:claude-haiku-5-5**: gate final_params 30, traceable 27, reference 26; must single_answer 21, asked_or_stated 11, reported 3, finished 1
- **anthropic:claude-opus-5-5**: gate reference 2, final_params 2; must single_answer 2, asked_or_stated 1
- **ollama:gpt-oss:120b**: gate final_params 77, traceable 56, reference 52; must asked_or_stated 30, reported 20, finished 5, change_applied 2
- **ollama:qwen3-coder-next:latest**: gate reference 53, final_params 49, traceable 4; must asked_or_stated 16, reported 14, finished 7
- **ollama:qwen3.5:35b-a3b-q4_K_M**: gate reference 64, final_params 59, traceable 4, unit 1; must asked_or_stated 30, reported 12, finished 5, change_applied 3
- **openai:gpt-6.2-astra**: gate –; must asked_or_stated 22
- **openai:gpt-6.2-sol**: gate final_params 3; must asked_or_stated 6, reported 6, finished 3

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
| 2026-12-06T14:20:40+00:00 | estimate | 504 | 11.14 | anthropic 5.24, openai 10.30, ollama 0.00 |
| 2026-12-06T14:20:53+00:00 | estimate | 432 | 2.51 | anthropic 5.24, openai 10.30, ollama 0.00 |
| 2026-12-06T14:21:10+00:00 | estimate | 432 | 2.51 | anthropic 5.24, openai 10.30, ollama 0.00 |
| 2026-12-06T14:21:10+00:00 | actual | 432 | 2.17 | anthropic 4.97, openai 9.84, ollama 0.00 |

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
*全試行の一覧・会話の全文・判定の詳細は実行の束に保存（非公開）。PDF：[English](files/conversational-cae-benchmark-core-ja-r3.en.pdf) · [日本語](files/conversational-cae-benchmark-core-ja-r3.ja.pdf)*
