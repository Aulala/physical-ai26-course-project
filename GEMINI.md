# 專案背景（給 AI 助理讀）

這是兩人小組做 TAICA Physical AI 期末專題「Robot Learning from Evaluation Feedback」的 fork。回答問題或寫指令前，請先依照這份說明的設定，不要用通用的預設值。

## 專題在做什麼

在 Isaac Sim 模擬的 NYCU 教室裡，讓 Franka 手臂學會抓放任務：

收示範資料 → 用 LeRobot 訓練模仿學習 policy → rollout 評估成功率 → 用 ontology 工具（OWL／RDF／SHACL／SPARQL）檢查資料覆蓋 → 依缺口補資料 → 下一輪

評分重點是**用評估結果當回饋、有證據地改進**（前後對照），不是只看成功率。

## 我們的設定

| 項目 | 設定 |
|---|---|
| 層級 | Entry Level（有時間再做 Advanced） |
| 任務 | Cup Stacking，task id `HCIS-CupStacking-SingleArm-v0`，評估檔 `eval/cup_stacking_eval.py` |
| 驗證軸 | Object Poses（VB-POSE），spec 在 `my_specs/object_pose.ttl` |
| Policy | ACT 當 baseline（`--policy.type=act`、rollout 用 `--policy_type=lerobot-act`） |
| 收資料方式 | 狀態機為主（`scripts/datagen/generate.py`） |
| 繳交 | 英文 PDF 報告，含參考文獻與附錄不超過 15 頁；**不需要影片** |

## 分工與機器

| | 資料端 | 模型端 |
|---|---|---|
| 機器 | GlowsAI（有 Isaac Sim，驅動必須是 580.x） | 實驗室工作站（驅動 610，**跑不了 Isaac Sim**，只能訓練） |
| 工作 | 收資料、verify、rollout、compare、coverage 圖 | 訓練、調參、模型比較、報告整合 |

兩邊透過 Hugging Face org 交換資料集與 checkpoint。資料端的完整步驟在 `docs/team_runbook.md`。

## 固定約定

- **HF_USER 一律是 `physicalai26-123`**（org 名稱，不是個人帳號），資料集與模型都放在 org 底下
- 命名：資料集 `cup_r<輪次>`，模型 `<policy>_cup_r<輪次>`（例：`cup_r1`、`act_cup_r1`）
- rollout 固定 `--seed 42 --eval_rounds 50`，不同輪才能比較
- 每輪結果填進 `experiments.md`；rollout log 複製到 `results/rollout/` 並 commit
- Git：只 push `origin`（`Aulala/physical-ai26-course-project`），**絕不 push `upstream`**（課程 repo）
- 資料集、checkpoint、`outputs/`、`stores/` 不進 git，走 Hugging Face
- token 不寫進任何檔案

## 兩個環境

| 環境 | 開啟方式 | 用途 |
|---|---|---|
| general（`.venv`） | `make launch-gen`，提示字元 `(general)` | 訓練、`scripts/store.py`（ingest／verify／compare）、`hf` 上傳下載 |
| simulator（`.venv-sim` 或 Isaac Lab container） | `make launch-sim` 或 `make launch-isaaclab-glowsai-4090` | 收資料、rollout |

## 已知事實（不要再重新推導）

- 課程助教發過 hotfix（阻尼統一為 10、固定 seed 下每個 episode 的隨機化一致），本 fork 已包含（commit `60e3e6e`）
- **錄製設定的杯子隨機範圍比評估檔小很多**：錄製 blue x 8.90–9.00、y 6.47–6.57，pink x 9.09–9.12、y 6.45–6.48；評估 blue x 8.80–9.00、pink x 9.00–9.20、兩者 y 6.38–6.58。第 1 輪刻意用預設收（產生缺口與對照），第 2 輪放寬到評估範圍（設定值見 `docs/team_runbook.md` §5）
- 錄製燈光（4500–5500、5300–5900 K）也比評估（2500–8000、3000–6500 K）窄，屬選做的 V-AUG
- ACT／Diffusion 會忽略指令文字，所以 S-PROP（顏色指稱）對它們沒有意義
- `make test` 有 1 個上游測試失敗（`test_rollout_writes_log_after_each_reset`），是 hotfix 改了 rollout.py 但測試沒更新，不影響使用，不用修

## 回答時請注意

- 指令要能在上面兩個環境之一直接執行，並說明在哪個環境跑
- 不確定的事情直接說不確定，並指出可以去查 `docs/` 哪一份文件
- 官方說明在 `docs/`：`data_collection.md`、`data_verification.md`、`object_pose.md`、`rollout.md`、`lerobot_training.md`、`getting_started.md`
