# 全專案實驗結果總比較（依資料源分類：`raw` / `yolo` / `yolo_slim`）

- **驗證指標**：統一為**無平滑 Multi-class LogLoss**；尚未執行之實驗保留列位並留空。

---

## 0. 各指標目前最佳紀錄速查

| 評估指標 | 最佳實驗組 | 資料源 | 最佳數值 |
| :--- | :--- | :---: | :---: |
| **Kaggle Private LogLoss ↓（全場最佳）** | `ens_raw45se_raw30cbam_yoloslim25se`（06 混合） | `raw + yolo_slim` | **`0.22612`** |
| **Kaggle Public LogLoss ↓（全場最佳）** | `ens_raw45se_raw30cbam_yoloslim25se`（06 混合） | `raw + yolo_slim` | **`0.25908`** |
| **Kaggle Private LogLoss ↓（單模最佳）** | `Exp4_gkf_50_se`（R50+SE） | `raw` | **`0.28336`** |
| **Kaggle Public LogLoss ↓（單模最佳）** | `Exp5_gkf_50_cbam`（R50+CBAM） | `raw` | **`0.35885`** |
| **本地 Val LogLoss ↓** *(無洩漏)* | `E3a_se_wheel`（R50+SE + `wheel_erase`） | `raw` | **`0.24825`** |
| **本地 Val Acc ↑** *(無洩漏)* | `E3a_se_wheel`（R50+SE + `wheel_erase`） | `raw` | **`94.53%`** |
| **重點類別 `c9` Recall ↑** | `E3a_se_wheel`（R50+SE + `wheel_erase`） | `raw` | **`74.19%`** |

---

## 1. `raw`（原始圖片，`dataset/`）

| 階段 | 實驗組 | 模型 / 策略 | Best Ep | Val LogLoss ↓ | Val Acc ↑ | `c9` Recall ↑ | Kaggle Private ↓ | Kaggle Public ↓ |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **00** | **Proposal** | Simple CNN (未切分) | | | | | `2.94071` | `3.03181` |
| **02** | `Exp1_rand_18` | R18 / Random (洩漏對照) | | `0.01950` | `99.60%` | | `0.33517` | `0.37826` |
| **02** | `Exp2_gkf_18` | R18 / GKF Fold 0 | | `0.35860` | `87.25%` | | `0.36128` | `0.42424` |
| **02** | `Exp3_gkf_50` | R50 / GKF Fold 0 | | `0.25930` | `91.04%` | | `0.29455` | `0.36906` |
| **02** | `Exp4_gkf_50_se` | R50+SE / GKF Fold 0 | | `0.29600` | `91.22%` | | **`0.28336`** | `0.42086` |
| **02** | `Exp5_gkf_50_cbam` | R50+CBAM / GKF Fold 0 | | `0.36470` | `88.84%` | | `0.33607` | **`0.35885`** |
| **02** | `Exp6_gkf_50_cbam_ls` | R50+CBAM+LS 0.1 / GKF | | `0.43360` | `89.27%` | | `0.35451` | `0.36498` |
| **03** | `E3a_se_wheel` | R50+SE + `wheel_erase` | 8 / 8 | **`0.24825`** | **`94.53%`** | **`74.19%`** | `0.30754` | `0.37820` |
| **03** | `E3b_cbam_head` | R50+CBAM + `head_prior` | | | | | | |
| **03** | `E3c_cbam_wheel` | R50+CBAM + `wheel_erase` | 9 / 10 | `0.30597` | `92.96%` | `72.23%` | `0.37289` | `0.39999` |
| **03** | `E3d_cbam_both` | R50+CBAM + `head+wheel` | | | | | | |
| **04** | `E4a_r50_flip` | R50 + `equiv_flip` | 5 / 5 | `0.34148` | `91.55%` | `58.79%` | `0.34071` | `0.41921` |
| **04** | `E4b_se_flip` | R50+SE + `equiv_flip` | 4 / 5 | `0.28871` | `93.65%` | `67.68%` | `0.31991` | `0.38197` |
| **04** | `E4c_cbam_flip` | R50+CBAM + `equiv_flip` | 4 / 5 | `0.39573` | `90.54%` | `55.10%` | `0.41075` | `0.48782` |

---

## 2. `yolo`（強前景解耦，`dataset_yolo/`, `BG_ALPHA=0.20`, `PADDING=0.10`）

| 階段 | 實驗組 | 模型 / 策略 | Best Ep | Val LogLoss ↓ | Val Acc ↑ | `c9` Recall ↑ | Kaggle Private ↓ | Kaggle Public ↓ |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **02** | `Exp1_rand_18` | R18 / Random | | | | | | |
| **02** | `Exp2_gkf_18` | R18 / GKF Fold 0 | 2 / 5 | `0.29282` | `90.22%` | | **`0.35591`** | `0.50575` |
| **02** | `Exp3_gkf_50` | R50 / GKF Fold 0 | 3 / 5 | `0.32898` | `91.20%` | | `0.36577` | `0.45564` |
| **02** | `Exp4_gkf_50_se` | R50+SE / GKF Fold 0 | 2 / 5 | **`0.27667`** | **`92.22%`** | | `0.37979` | `0.45217` |
| **02** | `Exp5_gkf_50_cbam` | R50+CBAM / GKF Fold 0 | 4 / 5 | `0.42947` | `89.95%` | | `0.43972` | `0.47415` |
| **02** | `Exp6_gkf_50_cbam_ls` | R50+CBAM+LS 0.1 / GKF | 3 / 5 | `0.47798` | `87.72%` | | `0.40017` | **`0.38380`** |
| **03** | `E3a_se_wheel` | R50+SE + `wheel_erase` | | | | | | |
| **03** | `E3b_cbam_head` | R50+CBAM + `head_prior` | | | | | | |
| **03** | `E3c_cbam_wheel` | R50+CBAM + `wheel_erase` | | | | | | |
| **03** | `E3d_cbam_both` | R50+CBAM + `head+wheel` | | | | | | |
| **04** | `E4a_r50_flip` | R50 + `equiv_flip` | | | | | | |
| **04** | `E4b_se_flip` | R50+SE + `equiv_flip` | | | | | | |
| **04** | `E4c_cbam_flip` | R50+CBAM + `equiv_flip` | | | | | | |

---

## 3. `yolo_slim`（溫和前景解耦，`dataset_yolo_mild/`, `BG_ALPHA=0.45`, `PADDING=0.15`）

| 階段 | 實驗組 | 模型 / 策略 | Best Ep | Val LogLoss ↓ | Val Acc ↑ | `c9` Recall ↑ | Kaggle Private ↓ | Kaggle Public ↓ |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **02** | `Exp1_rand_18` | R18 / Random | | | | | | |
| **02** | `Exp2_gkf_18` | R18 / GKF Fold 0 | | | | | | |
| **02** | `Exp3_gkf_50` | R50 / GKF Fold 0 | 2 / 5 | **`0.26476`** | `91.26%` | | `0.39414` | `0.45222` |
| **02** | `Exp4_gkf_50_se` | R50+SE / GKF Fold 0 | 3 / 5 | `0.38294` | `89.24%` | | **`0.31813`** | **`0.36930`** |
| **02** | `Exp5_gkf_50_cbam` | R50+CBAM / GKF Fold 0 | 1 / 5 | `0.53118` | `87.27%` | | `0.43630` | `0.54874` |
| **02** | `Exp6_gkf_50_cbam_ls` | R50+CBAM+LS 0.1 / GKF | | | | | | |
| **03** | `E3a_se_wheel` | R50+SE + `wheel_erase` | 4 / 5 | `0.28591` | `93.34%` | `65.94%` | `0.34430` | `0.47517` |
| **03** | `E3b_cbam_head` | R50+CBAM + `head_prior` | 5 / 5 | `0.40976` | `88.74%` | `48.16%` | `0.40543` | `0.57006` |
| **03** | `E3c_cbam_wheel` | R50+CBAM + `wheel_erase` | 5 / 5 | `0.35071` | `91.16%` | `69.63%` | `0.39381` | `0.47155` |
| **03** | `E3d_cbam_both` | R50+CBAM + `head+wheel` | 4 / 5 | `0.42847` | `88.40%` | `62.04%` | `0.45842` | `0.55739` |
| **04** | `E4a_r50_flip` | R50 + `equiv_flip` | 5 / 5 | `0.32430` | `91.81%` | `59.22%` | `0.37686` | `0.46801` |
| **04** | `E4b_se_flip` | R50+SE + `equiv_flip` | 6 / 13 | `0.27336` | **`93.65%`** | **`73.10%`** | `0.35939`* | `0.49667`* |
| **04** | `E4c_cbam_flip` | R50+CBAM + `equiv_flip` | 5 / 5 | `0.37371` | `89.69%` | `52.28%` | `0.41175` | `0.51059` |

> `*` `E4b_se_flip` (`yolo_slim`) 之 Kaggle 分數為 5 ep 版本紀錄，13 ep 續訓權重尚未重新上傳。

---

## 4. `06` 多模型機率加權混合（Ensemble Blending）

| 階段 | 實驗組 | 混合配方 | Kaggle Private ↓ | Kaggle Public ↓ |
| :---: | :--- | :--- | :---: | :---: |
| **06** | `ens_raw75_yolo25_se` | `0.75 Exp4(raw) + 0.25 Exp4(yolo)` | `0.23962` | `0.32481` |
| **06** | `ens_raw75_yoloslim25_se` | `0.75 Exp4(raw) + 0.25 Exp4(yolo_slim)` | `0.24228` | `0.30535` |
| **06** | `ens_raw50se_raw25wheel_yoloslim25se` | `0.50 Exp4(raw) + 0.25 E3a_wheel(raw) + 0.25 Exp4(yolo_slim)` | `0.23077` | `0.27507` |
| **06** | **`ens_raw45se_raw30cbam_yoloslim25se`** | `0.45 Exp4(raw) + 0.30 Exp5_cbam(raw) + 0.25 Exp4(yolo_slim)` | **`0.22612`** | **`0.25908`** |

---

## 5. 跨資料源與跨階段關鍵結論

1. **多模型異質雙流混合大幅刷新全場紀錄**：`ens_raw45se_raw30cbam_yoloslim25se` 結合通道注意力（SE）、空間+通道注意力（CBAM）與背景解耦視角（`yolo_slim`），將 Kaggle Private 由單模最佳 `0.28336` 壓低至 **`0.22612`**（`-0.0572`），Public 由 `0.35885` 壓低至 **`0.25908`**（`-0.0998`）。
2. **`yolo` vs `yolo_slim` 雙流融合對比**：在 `0.75 + 0.25` 純 SE 雙流下，`yolo` Private 略低（`0.23962` vs `0.24228`），`yolo_slim` Public 明顯較優（`0.30535` vs `0.32481`）；且單模 `wheel_erase` 雖未超越 `02`，加入混合後仍能把純 SE 雙流從 `0.24228` 進一步壓低至 `0.23077`。
3. **單模消融結論**：`03`（`wheel_erase`）本地 Val 最佳（`0.24825` / `94.53%`），但單模線上略遜於 `02`；`04`（`equiv_flip`）因破壞固定車內機位幾何先驗，線上表現普遍弱於不翻轉。
4. **後續方向**：若執行 `05`（5-Fold 擴展），優先以 **`R50+SE`（`raw` + `yolo_slim` / `yolo`）+ `R50+CBAM`（`raw`）** 做 5-Fold 後再進 `06` 混合，預期可進一步挑戰 `0.20` 以下。
