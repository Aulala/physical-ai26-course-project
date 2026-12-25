# 實驗紀錄

每輪做完就填一列。報告第 4 章的數據、第 7 章的連結都從這裡取，最後才補會很痛苦。

- 資料集與模型都在 HF org `physicalai26-123`
- rollout 固定 `--seed 42 --eval_rounds 50`（不同就在備註寫明）
- commit hash 取法見 `docs/team_runbook.md` §4.6

## 資料集

| 資料集 | 收集方式 | 任務設定改動 | 嘗試數 / 成功筆數 | spec | coverage（blue / pink） | HF commit | 日期 | 負責 |
|---|---|---|---|---|---|---|---|---|
| `cup_r0_smoke` | 狀態機 | 無（預設） | 5 / | — | — | | | |
| `cup_stacking_v1`（第 1 輪） | 狀態機 | 無（預設） | / 50 | `object_pose.ttl` | 5/16、2/16 | `1d19bda8` | 2026-12-18 | Yxy-92 |
| `cup_stacking_v2` | 狀態機 | 無（預設） | / 24 | `object_pose.ttl` | 3/16、2/16 | `9b7285e3` | 2026-12-18 | Yxy-92 |
| `cup_r2`（v1＋v2＋2 筆，只加量的對照） | 狀態機 | 無（預設） | / 76 | `object_pose.ttl` | 5/16、2/16 | `3c66291d` | 2026-12-22 | Yxy-92 |
| `cup_r2_wide`（煙霧測試，未用於訓練） | 狀態機 | 煙霧測試：blue x、y ±0.08，pink x、y −0.03～0.08 | 5 / 5 | `object_pose.ttl` | 0/16、0/16 | `66afc3f9` | 2026-12-23 | Yxy-92 |
| `cup_r2_wide_171`（**第 2 輪**；test5 4 筆＋batch1_45 26 筆＋12-25 補收 141 筆） | 狀態機 | `pose_ranges` 放寬到評估範圍（`bd3cdb8`） | 274 / 171 | `object_pose.ttl` | 14/16、16/16 | `26edf805` | 2026-12-25 | Yxy-92、Aulala |
| `cup_r2_wide_batch2_c`、`batch3`、`batch4`、`batch5`（未用於訓練） | 狀態機 | 名稱有 wide，實際是預設範圍 | / 139 | — | — | | 2026-12-25 | Yxy-92 |

## 模型

| 模型 | 訓練資料 | policy 與關鍵超參數 | 訓練步數 | 最終 loss | W&B 連結 | HF commit | 負責 |
|---|---|---|---|---|---|---|---|
| `act_cup_stacking_v1` | `cup_stacking_v1` | ACT，chunk_size=100，n_action_steps=100，batch_size=8 | 50,000 | 0.039 | [0pz54hgc](https://wandb.ai/aulala-national-ilan-university/lerobot/runs/0pz54hgc) | `fee17253` | Aulala |
| `diffusion_cup_stacking_v1` | `cup_stacking_v1` | Diffusion，預設參數，batch_size=8 | 50,000 | 0.004 | [16fvr1e9](https://wandb.ai/aulala-national-ilan-university/lerobot/runs/16fvr1e9) | `be91f441` | Aulala |
| `act_cup_r2_wide_171` | `cup_r2_wide_171` | ACT，同第 1 輪 | 50,000 | 0.041 | [zkjqsz8h](https://wandb.ai/aulala-national-ilan-university/lerobot/runs/zkjqsz8h) | `9ed94daa` | Aulala |
| `diffusion_cup_r2_wide_171` | `cup_r2_wide_171` | Diffusion，同第 1 輪 | 50,000 | 0.003 | [vlqada68](https://wandb.ai/aulala-national-ilan-university/lerobot/runs/vlqada68) | `5091982a` | Aulala |

## Rollout

| 模型 | rollout log（`results/rollout/`） | 成功率 | in-distribution 比例 | 區內成功率 | 區外成功率 | 觀察 |
|---|---|---|---|---|---|---|
| `act_cup_stacking_v1` | `20261223-005150.jsonl`（在 HF `cup_r2_wide_handoff`，尚未放進 `results/rollout/`） | 1/50（2%） | 1/50（2%） | 0/1 | 1/49 | 幾乎所有起點都在資料覆蓋外；區內只有 1 回合，不足以排除模型本身的問題 |
| `diffusion_cup_stacking_v1` | `20261225-063403.jsonl`（在 HF 該模型 repo 的 `eval_logs/`） | 1/50（2%） | 1/50（2%） | 0/1 | 1/49 | 12-25 重跑的結果；先前回報的 35/50 沒有 log，作廢。和 ACT 一樣只有第 28 回合（從 0 起算）成功 |
| `act_cup_r2_wide_171` | `20261225-120248.jsonl`（在 Aulala 本機，尚未上傳） | **7/50（14%）** | 41/50（82%） | 7/41（17%） | 0/9 | 起點、指令、評估檔與第 1 輪逐回合相同；`--num_envs 4`（第 1 輪 ACT 為 1） |
| `diffusion_cup_r2_wide_171` | `20261225-120344.jsonl`（在 Aulala 本機，尚未上傳） | **22/50（44%）** | 41/50（82%） | 21/41（51%） | 1/9（11%） | 起點、指令、評估檔與第 1 輪逐回合相同；`--num_envs 4`。區外 9 回合的藍杯都在左上角 |

判讀第 2 輪結果時的限制：

- 第 2 輪的資料量（50 → 171 筆）和位置範圍同時改變，不能把進步全歸因於覆蓋率。要分開需另做「只加量」的對照
- 兩輪步數相同（50,000），但資料變多，每筆資料看過的次數較少：第 1 輪約 13.5 epoch，第 2 輪約 3.9 epoch
- 95% 信賴區間（Wilson，n=50）：ACT 7%～26%，Diffusion 31%～58%

## 決策紀錄

每次改 spec、改任務設定、換超參數時記一筆，報告要寫「為什麼這樣改」。

| 日期 | 決策 | 理由／證據 |
|---|---|---|
| | spec v1：區域＝評估範圍、4 × 4 格（5 cm）、每格至少 3 筆 | 見 `my_specs/object_pose.ttl` 開頭註解 |
| | 第 1 輪用預設錄製範圍 | 刻意保留缺口，取得前後對照的「前」 |
| 2026-12-23 | 第 2 輪 `pose_ranges` 放寬到評估範圍：blue x −0.15～0.05、y −0.14～0.06；pink x −0.07～0.13、y −0.05～0.15 | 第 1 輪 ACT 的 50 個評估起點只有 1 個在資料覆蓋內。煙霧測試用的較窄範圍只包含其中 6 個，新範圍包含全部 50 個。邊角位置的狀態機成功率尚未實測，正式收之前先收 5～10 筆確認 |
| 2026-12-23 | spec 維持 4 × 4 格、每格至少 3 筆，不因資料不足而放寬 | 放寬成 2 × 2 格、每格 1 筆時，5 筆資料也會顯示通過，看不出缺口 |
| 2026-12-25 | 接受藍杯 14/16，不補左上角兩格（x 8.80～8.90、y 6.53～6.58），也不改 spec | 針對這兩格另外測試收集，成功 0 筆，視為狀態機的限制（原因未查）。coverage 因此仍是未通過，報告照實寫 |
| 2026-12-25 | 第 2 輪訓練沿用第 1 輪的步數與批次大小 | 只改資料，兩輪才能比較 |
