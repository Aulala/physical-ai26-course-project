# 實驗紀錄

每輪做完就填一列。報告第 4 章的數據、第 7 章的連結都從這裡取，最後才補會很痛苦。

- 資料集與模型都在 HF org `physicalai26-123`
- rollout 固定 `--seed 42 --eval_rounds 50`（不同就在備註寫明）
- commit hash 取法見 `docs/team_runbook.md` §4.6

## 資料集

| 資料集 | 收集方式 | 任務設定改動 | 嘗試數 / 成功筆數 | spec | coverage（blue / pink） | HF commit | 日期 | 負責 |
|---|---|---|---|---|---|---|---|---|
| `cup_r0_smoke` | 狀態機 | 無（預設） | 5 / | — | — | | | |
| `cup_r1` | 狀態機 | 無（預設） | / | `object_pose.ttl` | /16、/16 | | | |
| `cup_r2` | 狀態機 | pose_ranges 放寬到評估範圍（runbook §5） | / | `object_pose.ttl` | /16、/16 | | | |

## 模型

| 模型 | 訓練資料 | policy 與關鍵超參數 | 訓練步數 | 最終 loss | W&B 連結 | HF commit | 負責 |
|---|---|---|---|---|---|---|---|
| `act_cup_r1` | `cup_r1` | ACT，chunk_size=100，n_action_steps=100 | | | | | |
| `act_cup_r2` | `cup_r2` | ACT，同上 | | | | | |

## Rollout

| 模型 | rollout log（`results/rollout/`） | 成功率 | in-distribution 比例 | 區內成功率 | 區外成功率 | 觀察 |
|---|---|---|---|---|---|---|
| `act_cup_r1` | `act_cup_r1.jsonl` | /50 | | | | |
| `act_cup_r2` | `act_cup_r2.jsonl` | /50 | | | | |

## 決策紀錄

每次改 spec、改任務設定、換超參數時記一筆，報告要寫「為什麼這樣改」。

| 日期 | 決策 | 理由／證據 |
|---|---|---|
| | spec v1：區域＝評估範圍、4 × 4 格（5 cm）、每格至少 3 筆 | 見 `my_specs/object_pose.ttl` 開頭註解 |
| | 第 1 輪用預設錄製範圍 | 刻意保留缺口，取得前後對照的「前」 |
