# `04_Equivariant_Flip_Ablation` 實驗結果報告（Stage 1 初篩：5 Epochs）

- **執行環境**：Colab Tesla T4（16GB）
- **資料集**：`yolo_mild`（`dataset_yolo_mild.zip`, `BG_ALPHA=0.45`, `PADDING=0.15`）
- **核心變因**：**對稱標籤置換增強（`E5_equiv_flip`, `p=0.5`）**——訓練期以 50% 機率水平翻轉影像並同步對調左右對稱標籤（`c1 ↔ c3`、`c2 ↔ c4`，其餘類別不變）；推論期不翻轉。
- **固定控制變因**：`StratifiedGroupKFold (Fold 0)`（21 位訓練駕駛 / 5 位驗證駕駛）| `ResNet-50` | `224×224` | `bs=128` | `AdamW(wd=1e-2)` + 分層 LR（`5e-5 / 2e-4`）+ Cosine LR | `Dropout=0.4` | `LS=0.05` | 訓練 5 epochs | 驗證指標固定為**無平滑 Multi-class LogLoss**。

---

## 1. 三組對稱翻轉實驗總覽與 `02` / `03` 同資料源對照

### 1.1 `ResNet-50 + None`（純骨幹對照）

| 實驗編號 | 策略設定 | Best Ep | 本地 Val LogLoss ↓ | 本地 Val Acc ↑ | `c9` Recall ↑ | Kaggle Private ↓ | Kaggle Public ↓ |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `02: Exp3_gkf_50` *(基準)* | Adam, 無翻轉（`yoloSlim`） | 2 / 5 | **`0.26476`** | `91.26%` | — | `0.39414` | **`0.45222`** |
| **`E4a_r50_flip`** | AdamW + Drop0.4 + LS0.05 + **`equiv_flip`** | **5 / 5** | `0.32430` | **`91.81%`** | `59.22%` | **`0.37686`** | `0.46801` |

### 1.2 `ResNet-50 + SE`（通道注意力對照）

| 實驗編號 | 策略設定 | Best Ep | 本地 Val LogLoss ↓ | 本地 Val Acc ↑ | `c9` Recall ↑ | Kaggle Private ↓ | Kaggle Public ↓ |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `02: Exp4_gkf_50_se` *(基準)* | Adam, 無翻轉（`yoloSlim`） | 3 / 5 | `0.38294` | `89.24%` | — | **`0.31813`** | **`0.36930`** |
| `03: E3a_se_wheel` *(對照)* | AdamW + Drop0.4 + LS0.05 + `wheel_erase` | 4 / 5 | **`0.28591`** | **`93.34%`** | `65.94%` | `0.34430` | `0.47517` |
| **`E4b_se_flip`** | AdamW + Drop0.4 + LS0.05 + **`equiv_flip`** | **5 / 5** | `0.29064` | `93.00%` | **`68.55%`** | `0.35939` | `0.49667` |

### 1.3 `ResNet-50 + CBAM`（雙維度注意力對照）

| 實驗編號 | 策略設定 | Best Ep | 本地 Val LogLoss ↓ | 本地 Val Acc ↑ | `c9` Recall ↑ | Kaggle Private ↓ | Kaggle Public ↓ |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `02: Exp5_gkf_50_cbam` *(基準)* | Adam, 無翻轉（`yoloSlim`） | 1 / 5 | `0.53118` | `87.27%` | — | `0.43630` | `0.54874` |
| `03: E3c_cbam_wheel` *(對照)* | AdamW + Drop0.4 + LS0.05 + `wheel_erase` | 5 / 5 | **`0.35071`** | **`91.16%`** | **`69.63%`** | **`0.39381`** | **`0.47155`** |
| **`E4c_cbam_flip`** | AdamW + Drop0.4 + LS0.05 + **`equiv_flip`** | **5 / 5** | `0.37371` | `89.69%` | `52.28%` | `0.41175` | `0.51059` |

> 註：`E4a`–`E4c` 單組 5 epochs 耗時約 `16.5–18.3 分鐘`（三組共 ~52 分鐘）。

---

## 2. 核心發現與跨實驗分析

1. **三組全部於 Epoch 5 / 5 才達最佳點（明顯尚未充分收斂）**：
   - 與 `02`（常在 Epoch 1–3 就過擬合）不同，加入 `E5_equiv_flip` 後，`E4a`、`E4b`、`E4c` **三組的 `best_epoch` 全數落在最後一輪（Epoch 5）**。
   - 原因：50% 水平翻轉使訓練構圖多樣性倍增（一半樣本方向盤在右、一半在左），大幅延緩過擬合速度，但也代表 **5 epochs 對翻轉增強明顯不足**，需要續訓至 `10–15 epochs` 才能發揮完整潛力。

2. **`E4b_se_flip` 取得本階段最佳綜合表現，並推升 `c9` Recall**：
   - 在三組翻轉實驗中，**`E4b_se_flip`** 以本地 Val LogLoss **`0.29064`**、Val Acc **`93.00%`**（較 `02` 同源 SE 基準大升 `+3.76%`）、`c9` Recall **`68.55%`**、Kaggle Private **`0.35939`** 居冠。
   - 在純骨幹與 CBAM 上，翻轉均改善了 Kaggle Private（`E4a`: `0.39414 → 0.37686`；`E4c`: `0.43630 → 0.41175`）並大幅壓低 CBAM 本地 Val Loss（`-0.157`）。

3. **橫向比較 `03`（`wheel_erase`）vs. `04`（`equiv_flip`）**：
   - 在相同 5 epochs 預算下，**`wheel_erase`（`E3a` / `E3c`）在 SE 與 CBAM 的本地 LogLoss、Val Acc 與 Kaggle Private/Public 上皆小幅領先 `equiv_flip`（`E4b` / `E4c`）**。
   - 原因有二：(a) 固定單側機位下，翻轉後的影像與真實測試集（方向盤永遠在右側）存在左右透視分布差異，在 5 epochs 內反而分散部分容量；(b) 與 `03` 相同，本次尚未加入 `Mixup` 與推論端 **Temperature Scaling ($T^*$)**，導致高本地 Acc（`93.00%`）尚未完全轉化為低 Kaggle LogLoss。

---

## 3. 後續行動建議（Stage 2 續訓與 `05` 混合設計）

1. **Stage 2 續訓驗證（確認 `equiv_flip` 真正上限）**：
   - 因 `E4b_se_flip` 在 Epoch 5 仍在持續下降且已達 `93.00%` Acc / `68.55%` `c9` Recall，建議載入 `E4b_se_flip_yolo_mild_ckpt.pt` 續訓 **`+5~8 epochs`** 並做 Temperature Scaling，確認收斂後的真實 Kaggle 分數。
2. **`05` 混合與 5-Fold 集成方向（綜合 `02`、`03`、`04` 實證）**：
   - **主力模型**：**`ResNet-50 + SE`**（穩定度、收斂速度與 Kaggle Private 全面勝過 CBAM），可選搭配 `E3c_cbam_wheel` 做異質注意力集成。
   - **主力增強組合**：以 `03` 最強的 **`wheel_erase (p=0.30)`** 搭配 **`Mixup(0.2)` + 輕量翻轉（`p=0.25–0.30`，降低單側透視偏移）+ 推論端 Temperature Scaling ($T^*$)**。
   - **最終衝刺**：套用上述配方跑完 **5-Fold `StratifiedGroupKFold`** 並做 **`raw` + `yolo_mild` 雙流機率融合**，目標超越先前 `Reg5` 紀錄（Private `0.25414` / Public `0.34589`）。
