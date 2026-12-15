# 資料端操作手冊（Cup Stacking，Entry Level）

這份是組內用的操作手冊，給負責**資料端**（GlowsAI：收資料、rollout、驗證）的人照著做。指令都已經填好參數，原則上複製貼上即可。官方完整說明在 `docs/` 其他檔案，本手冊在每節標出對應出處。

- 任務：Cup Stacking（`HCIS-CupStacking-SingleArm-v0`）
- 驗證軸：Object Poses（VB-POSE），spec 在 `my_specs/object_pose.ttl`
- Policy：先用 ACT 當 baseline
- 標記「⚠️ 未實測」的步驟是依官方文件整理，還沒在 GlowsAI 上跑過，第一次做時請留意輸出

## 0. 分工、命名與固定條件

### 分工

| | 資料端 | 模型端 |
|---|---|---|
| 機器 | GlowsAI | 實驗室工作站 |
| 工作 | 收資料、`verify`、rollout、`compare`、coverage 圖 | 訓練、調超參數、模型比較 |
| 交接 | 資料集上傳到 HF org 後在群組說一聲 | checkpoint 上傳到 HF org 後在群組說一聲 |

### 命名（全部放在 HF org `physicalai26-123` 底下）

| 東西 | 命名 | 例子 |
|---|---|---|
| 資料集 | `cup_r<輪次>` | `cup_r0_smoke`、`cup_r1`、`cup_r2` |
| 模型 | `<policy>_cup_r<輪次>` | `act_cup_r1`、`diffusion_cup_r2` |
| rollout log（commit 進 repo） | `results/rollout/<模型名>.jsonl` | `results/rollout/act_cup_r1.jsonl` |

### 固定條件（不同輪才能互相比較）

- rollout 一律 `--seed 42 --eval_rounds 50`
- spec 一律用 `my_specs/object_pose.ttl`；要改值時另存新檔（例如 `object_pose_v2.ttl`），並記在 `experiments.md`
- 每輪結果都填進 repo 根目錄的 `experiments.md`

### 不能做的事

- **不要推到課程 repo**（`upstream`）。只推 `origin`（`Aulala/physical-ai26-course-project`）
- **token 不要寫進任何檔案或 commit**
- **不要用 `kill -9` 停止收資料**，資料集會壞掉；一律用 Ctrl+C
- 收資料一定要加 `--use_lerobot_recorder`，不然資料不能訓練也不能驗證

## 1. GlowsAI 開機與檢查

出處：`docs/getting_started.md` §3.1、GlowsAI 設定投影片（作業 PDF 4.2 節的連結）

1. 開 RTX 4090 或 L40S 的 instance，照投影片用 TurboVNC 連上桌面
2. VNC 桌面的終端機切成 `glows` 使用者：

   ```bash
   su - glows
   ```

3. 提示字元前面如果有 `(env_isaaclab)` 之類的 conda 環境，先退出：

   ```bash
   conda deactivate
   ```

4. **檢查驅動版本**（最重要）：

   ```bash
   nvidia-smi
   ```

   右上角 `Driver Version` 要是 **580.x，且至少 580.65.06**。570.x、595.x 或更新的版本都會讓 Isaac Sim 崩潰（工作站就是驅動 610 跑不起來）。版本不對就換一台 instance。

## 2. 第一次安裝（每台新 instance 做一次）

### 2.1 程式碼

```bash
git clone https://github.com/Aulala/physical-ai26-course-project
cd physical-ai26-course-project
git remote add upstream https://github.com/HCIS-Lab/physical-ai26-course-project
git remote -v    # origin = fork（推這裡），upstream = 課程 repo（只抓更新）
```

commit 前設定自己的身分（不想公開信箱就用 GitHub 的 noreply 位址，在 GitHub → Settings → Emails 找得到）：

```bash
git config user.name "<你的 GitHub 帳號>"
git config user.email "<你的 noreply 位址>"
```

### 2.2 訓練／驗證環境（host 上）

```bash
make install-gen     # 第一次要一段時間；缺 uv 或 ffmpeg 會印出安裝指令
make launch-gen      # 提示字元出現 (general)
hf auth login        # 貼上自己的 fine-grained token；問 "Add token as git credential?" 回答 n
echo 'export HF_USER=physicalai26-123' >> ~/.bashrc
source ~/.bashrc
hf auth whoami       # orgs 那一列要有 physicalai26-123
```

### 2.3 模擬器環境

官方文件寫明 GlowsAI 這類機器建議用 container（`docs/getting_started.md` §3.4）。⚠️ 未實測

```bash
make launch-isaaclab-glowsai-4090    # L40S 改成 make launch-isaaclab-glowsai-l40s
```

第一次會 build image，要等一段時間。成功後終端機會進到 container 裡，repo 掛在 `/workspace/physicalai`。

container 的注意事項：

- **container 關掉就清空**，只有 repo 資料夾裡的東西會留下（`datasets/`、`outputs/` 都在 repo 裡，所以資料不會不見）
- 每次進 container 都要重設：`export HF_USER=physicalai26-123`
- **上傳和驗證回到 host 的 `(general)` 做**，不要在 container 裡登入 HF
- 離開 container 後如果 `datasets/` 或 `outputs/` 出現權限錯誤，在 host 執行 `make fix-perms`

備案：如果 container 有問題，改用 host 安裝（`make install-sim`，約 20 GB，再 `make launch-sim`，提示字元會是 `(simulator)`）。host 安裝時 HF_USER 會從 `~/.bashrc` 讀到。

## 3. 第 0 輪：煙霧測試（只確認流程跑得通）

建議跟模型端約同一個時段做，收完立刻讓對方試訓練。

**在 container（或 `(simulator)`）裡：**

```bash
export HF_USER=physicalai26-123
python scripts/datagen/generate.py \
    --task HCIS-CupStacking-SingleArm-v0 \
    --num_demos 5 \
    --device cuda --enable_cameras --headless \
    --record --use_lerobot_recorder \
    --lerobot_dataset_repo_id ${HF_USER}/cup_r0_smoke
```

- 第一次啟動 Isaac Sim 會編譯 shader，要等幾分鐘，不是當機
- 每次嘗試會印 `[Data Usage] <n>/5 success` 或 `fail`；只有成功的會存下來

**回到 host 的 `(general)`：**

```bash
# 確認有物件位置欄位（印出兩個 object_position.* 才對；空的代表漏了 --use_lerobot_recorder）
uv run python -c "import json; f=json.load(open('datasets/${HF_USER}/cup_r0_smoke/meta/info.json'))['features']; print([k for k in f if k.startswith('object_position.')])"

# 上傳（--private：先設私有，交報告前再公開）
hf upload ${HF_USER}/cup_r0_smoke datasets/${HF_USER}/cup_r0_smoke --repo-type dataset --private
```

上傳完在群組說一聲。到這裡沒有錯誤，就可以進第 1 輪。

## 4. 每一輪的固定流程

出處：`docs/data_collection.md` §2、`docs/data_verification.md` §2、`docs/rollout.md` §2–3

以下用第 `N` 輪、資料集 `cup_rN` 為例，指令裡的 `N` 換成實際輪次。

### 4.1 收資料（container）

```bash
export HF_USER=physicalai26-123
python scripts/datagen/generate.py \
    --task HCIS-CupStacking-SingleArm-v0 \
    --num_demos 150 \
    --device cuda --enable_cameras --headless \
    --record --use_lerobot_recorder \
    --lerobot_dataset_repo_id ${HF_USER}/cup_rN
```

- `--num_demos` 是**嘗試次數**，不是成功筆數；結束時看實際成功幾筆，不夠就加 `--resume` 再跑一次補上
- 中途要停用 Ctrl+C
- GPU 夠的話可以加 `--num_envs 4` 平行收，比較快

### 4.2 覆蓋檢查（host 的 `(general)`）

**這一步不需要模型**，收完就能做，模型端訓練的同時就可以先看缺口。

```bash
uv run python scripts/store.py ingest --dataset datasets/${HF_USER}/cup_rN --task HCIS-CupStacking-SingleArm-v0
uv run python scripts/store.py verify --store stores/cup_rN --spec my_specs/object_pose.ttl
```

- 報告最後一行 `RESULT: coverage spec met` 或 `NOT met`
- 每一行 `VIOLATION` 是一個筆數不夠的格子，附有該格的 x、y 範圍
- 熱度圖在 `stores/cup_rN/figures/object_pose__blue_cup.png`、`object_pose__pink_cup.png`（紅格＝不夠，綠格＝夠；**+y 在上方**），報告第 4 章要用

### 4.3 上傳資料集

```bash
hf upload ${HF_USER}/cup_rN datasets/${HF_USER}/cup_rN --repo-type dataset --private
```

在群組說：「`cup_rN` 上傳好了，共 X 筆，coverage 藍杯 a/16、粉杯 b/16」。

### 4.4 Rollout（模型端說 checkpoint 好了之後）

host 的 `(general)` 下載 checkpoint：

```bash
hf download ${HF_USER}/act_cup_rN --repo-type model --local-dir checkpoints/act_cup_rN
```

container 裡跑評估：

```bash
export HF_USER=physicalai26-123
python scripts/rollout.py \
    --task=eval/cup_stacking_eval.py \
    --policy_type=lerobot-act \
    --policy_checkpoint_path=checkpoints/act_cup_rN \
    --device=cuda --enable_cameras --headless \
    --seed=42 \
    --eval_rounds=50
```

- `--policy_checkpoint_path` 要指到有 `config.json` 和 `model.safetensors` 的那層資料夾；下載後先 `ls checkpoints/act_cup_rN` 確認
- 結束時會印最終成功率，記下來
- 每次 rollout 會自動寫一份 log 到 `outputs/rollout/<時間戳>.jsonl`
- 報告要 rollout 截圖：另外不加 `--headless`、`--eval_rounds=3` 在 VNC 桌面跑一次，截幾張圖

### 4.5 Compare（host 的 `(general)`）

```bash
uv run python scripts/store.py compare --store stores/cup_rN --spec my_specs/object_pose.ttl \
    --rollout-log outputs/rollout/<時間戳>.jsonl
```

重點看這幾行（範例與解讀見 `docs/object_pose.md` §5）：

| 行 | 意思 |
|---|---|
| `In distribution ... success a/b in distribution vs c/d outside` | 資料有覆蓋 vs 沒覆蓋的位置，成功率各是多少。**外面明顯比較低，代表是缺資料、不是模型問題**，這是報告最重要的證據 |
| `Record more episodes here` | 建議下一輪補收的格子 |
| `Grow your area` | rollout 有跑到 spec 區域外，建議怎麼擴大區域 |

圖在 `stores/cup_rN/figures/compare/`。

### 4.6 保存與紀錄

```bash
mkdir -p results/rollout
cp outputs/rollout/<時間戳>.jsonl results/rollout/act_cup_rN.jsonl
git add results/rollout/act_cup_rN.jsonl
git commit -m "results: rollout log act_cup_rN"
git push origin main
```

（`outputs/` 不進 git，所以要複製到 `results/` 才會保存。）

最後把這輪的資料集、checkpoint、成功率、coverage 填進 `experiments.md`。HF 上的 commit hash 可以在 repo 頁面的 **Files and versions → History** 看到，或用：

```bash
uv run python -c "from huggingface_hub import HfApi; print(HfApi().dataset_info('physicalai26-123/cup_rN').sha)"
```

## 5. 各輪的設定

### 第 1 輪：用預設設定收（刻意保留缺口）

直接照 §4 做，**不改任何設定**。

為什麼不先放寬：預設錄製範圍比評估範圍小很多，第 1 輪 rollout 一定會有很多 episode 落在資料沒覆蓋的地方。`compare` 會顯示「覆蓋區內成功率高、區外低」，這就是報告要的**前後對照**的「前」。

用合成資料實測（120 筆，假設都成功）預期會看到：

| 物件 | 預設錄製範圍 | 評估範圍（spec 區域） | 預期 coverage |
|---|---|---|---|
| blue_cup | x 8.90–9.00，y 6.47–6.57 | x 8.80–9.00，y 6.38–6.58 | 約 6/16 格 |
| pink_cup | x 9.09–9.12，y 6.45–6.48 | x 9.00–9.20，y 6.38–6.58 | 約 2/16 格 |

### 第 2 輪：放寬隨機範圍，補齊缺口

改 `packages/simulator/src/simulator/tasks/cup_stacking/cup_stacking_env_cfg.py` 裡 `randomize_objects_apart` 的 `pose_ranges`（偏移量是相對於各自的 `init_state.pos`）：

```python
                    pose_ranges={
                        "blue_cup": {
                            "x": (-0.15, 0.05),   # 8.95 + → 8.80–9.00
                            "y": (-0.14, 0.06),   # 6.52 + → 6.38–6.58
                            "z": (0.0, 0.0),
                        },
                        "pink_cup": {
                            "x": (-0.07, 0.13),   # 9.07 + → 9.00–9.20
                            "y": (-0.05, 0.15),   # 6.43 + → 6.38–6.58
                            "z": (0.0, 0.0),
                        },
                    },
```

- 改完就跟評估範圍完全一致；合成資料實測 120 筆成功示範可以覆蓋約 16/16 和 15/16 格
- 私有評估的位置不同（`docs/data_collection.md` §4：範圍比評估檔寬通常有幫助），可以考慮再各放寬 1–2 cm，但 spec 區域也要跟著改並記錄
- **先不加 `--record` 跑幾次看狀態機成功率**：範圍放寬後，手臂可能搆不到邊角，成功率太低就要調整
- 收成新的資料集 `cup_r2`（不要用 `--resume` 接在 `cup_r1` 後面，兩輪資料要分開才能比較）
- 改了任務設定要 commit，並在 `experiments.md` 註明

第 2 輪 rollout 後再 `compare` 一次，跟第 1 輪比：in-distribution 的比例和整體成功率應該都上升。這就是對照的「後」。

### 選做：燈光（V-AUG）

錄製時燈光範圍是強度 4500–5500、色溫 5300–5900 K，評估是 2500–8000、3000–6500 K，也是一個缺口。要做的話，改同一個檔案裡 `randomize_light_conditions` 的 `intensity_range` 和 `color_temperature_range`，並另外填 `specs/cup_stacking/image_augmentation.ttl`（說明見 `docs/image_augmentation.md`）。建議等 VB-POSE 的兩輪做完再考慮。

## 6. 常見錯誤

出處：`docs/data_collection.md` §6、`docs/data_verification.md` §8

| 現象 | 原因 | 處理 |
|---|---|---|
| 開頭就 `FileExistsError` | 同名資料集資料夾已存在 | 換名字，或加 `--resume` 接著收 |
| 卡在 `pink_cup` mass warning、一個 CPU 核心 100%、沒有錯誤訊息 | PhysX 跑在 CPU 上（缺 `libcuda.so` 連結） | `bash scripts/setup_brev_host.sh` 後重來 |
| `ERROR_INCOMPATIBLE_DRIVER`、`Failed to create any GPU devices`、缺 `libGLU.so.1` | 新機器缺圖形函式庫 | `bash scripts/setup_brev_host.sh` |
| 載入資料集出現 Parquet footer 錯誤 | 收資料時被強制中止 | 換新名字重收；以後一律用 Ctrl+C |
| `ingest` 說沒有 `object_position.*` 欄位 | 收資料時漏了 `--use_lerobot_recorder` | 重收 |
| `PermissionError`（`datasets/` 底下） | container 以 root 寫入 | host 執行 `make fix-perms` |
| `The dataset … changed after it entered the store` | 收了新資料但沒重新 ingest | 照提示重跑 `ingest`，再 `verify` |
| 狀態機大多失敗 | 改過任務設定或狀態機常數 | 不加 `--headless`、不加 `--record` 在 VNC 上看是哪個階段失敗 |
| Ctrl+C 停不下來 | 程式出錯卡住 | 另開終端機 `pkill -9 -f scripts/datagen/generate.py`（資料集可能要重收） |

## 7. 收工

- 該上傳的都上傳了（資料集、rollout log）
- `git status` 確認該 commit 的都 commit 並 push 到 `origin`
- **到 GlowsAI 釋放 GPU instance**，不然會一直計費
