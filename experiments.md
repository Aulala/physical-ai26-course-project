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
| `cup_r2_wide`（第 2 輪；目前只有煙霧測試） | 狀態機 | 煙霧測試：blue x、y ±0.08，pink x、y −0.03～0.08；正式收改用 runbook §5 的範圍 | 5 / 5 | `object_pose.ttl` | 0/16、0/16 | `66afc3f9` | 2026-12-23 | Yxy-92 |

## 模型

| 模型 | 訓練資料 | policy 與關鍵超參數 | 訓練步數 | 最終 loss | W&B 連結 | HF commit | 負責 |
|---|---|---|---|---|---|---|---|
| `act_cup_stacking_v1` | `cup_stacking_v1` | ACT，chunk_size=100，n_action_steps=100，batch_size=8 | 50,000 | 0.039 | [0pz54hgc](https://wandb.ai/aulala-national-ilan-university/lerobot/runs/0pz54hgc) | `fee17253` | Aulala |
| `diffusion_cup_stacking_v1` | `cup_stacking_v1` | Diffusion，預設參數，batch_size=8 | 50,000 | 0.004 | [16fvr1e9](https://wandb.ai/aulala-national-ilan-university/lerobot/runs/16fvr1e9) | `be91f441` | Aulala |
| `act_cup_r2_wide` | `cup_r2_wide` | ACT，同第 1 輪 | | | | | |

## Rollout

| 模型 | rollout log（`results/rollout/`） | 成功率 | in-distribution 比例 | 區內成功率 | 區外成功率 | 觀察 |
|---|---|---|---|---|---|---|
| `act_cup_stacking_v1` | `20261223-005150.jsonl`（在 HF `cup_r2_wide_handoff`，尚未放進 `results/rollout/`） | 1/50（2%） | 1/50（2%） | 0/1 | 1/49 | 幾乎所有起點都在資料覆蓋外；區內只有 1 回合，不足以排除模型本身的問題 |
| `diffusion_cup_stacking_v1` | 缺 log | **待核實**（回報 35/50） | | | | 回報的 ID／OOD 比例換算為 45／5 回合，與同 seed 的 ACT log（區內 1 回合）不符；找到 log 或重跑前不採用 |
| `act_cup_r2_wide` | `act_cup_r2_wide.jsonl` | /50 | | | | |

## 決策紀錄

每次改 spec、改任務設定、換超參數時記一筆，報告要寫「為什麼這樣改」。

| 日期 | 決策 | 理由／證據 |
|---|---|---|
| | spec v1：區域＝評估範圍、4 × 4 格（5 cm）、每格至少 3 筆 | 見 `my_specs/object_pose.ttl` 開頭註解 |
| | 第 1 輪用預設錄製範圍 | 刻意保留缺口，取得前後對照的「前」 |
| 2026-12-23 | 第 2 輪 `pose_ranges` 放寬到評估範圍：blue x −0.15～0.05、y −0.14～0.06；pink x −0.07～0.13、y −0.05～0.15 | 第 1 輪 ACT 的 50 個評估起點只有 1 個在資料覆蓋內。煙霧測試用的較窄範圍只包含其中 6 個，新範圍包含全部 50 個。邊角位置的狀態機成功率尚未實測，正式收之前先收 5～10 筆確認 |
| 2026-12-23 | spec 維持 4 × 4 格、每格至少 3 筆，不因資料不足而放寬 | 放寬成 2 × 2 格、每格 1 筆時，5 筆資料也會顯示通過，看不出缺口 |
