# `02_Baseline_and_Attention` 跨資料源實驗結果比較

固定控制變因：`GroupKFold (Fold 0)` | `img_size=224` | `batch_size=128` | `epochs=5` | `lr=2e-4` | `Adam` | `seed=42` | 驗證指標固定為**無平滑 Multi-class LogLoss**。

資料源說明：
- **`raw`**：原始圖片（`dataset/`）
- **`yolo`**：強前景解耦（`dataset_yolo/`, `BG_ALPHA=0.20`, `PADDING=0.10`）
- **`yoloSlim`**：溫和前景解耦（`dataset_yolo_mild/`, `BG_ALPHA=0.45`, `PADDING=0.15`）

---

## 1. `Exp 3`（ResNet-50 + None）

| 資料源 | Best Epoch | 本地 Val LogLoss ↓ | 本地 Val Acc ↑ | Kaggle Private ↓ | Kaggle Public ↓ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **`raw`** | — | **`0.25930`** | `91.04%` | **`0.29455`** | **`0.36906`** |
| **`yolo` (`α=0.20`)** | 3 | `0.32898` | `91.20%` | `0.36577` | `0.45564` |
| **`yoloSlim` (`α=0.45`)** | 2 | `0.26476` | **`91.26%`** | `0.39414` | `0.45222` |

> `yoloSlim` 在 ResNet-50 上將本地 Val LogLoss 由 `yolo` 的 `0.32898` 大幅壓低至 `0.26476`（幾乎追平 `raw` 的 `0.25930`），且 Val Acc 達 `91.26%` 為三者最高。

---

## 2. `Exp 4`（ResNet-50 + SE）

| 資料源 | Best Epoch | 本地 Val LogLoss ↓ | 本地 Val Acc ↑ | Kaggle Private ↓ | Kaggle Public ↓ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **`raw`** | — | `0.29600` | `91.22%` | **`0.28336`** | `0.42086` |
| **`yolo` (`α=0.20`)** | 2 | **`0.27667`** | **`92.22%`** | `0.37979` | `0.45217` |
| **`yoloSlim` (`α=0.45`)** | 3 | `0.38294` | `89.24%` | `0.31813` | **`0.36930`** |

---

## 3. `Exp 5`（ResNet-50 + CBAM）

| 資料源 | Best Epoch | 本地 Val LogLoss ↓ | 本地 Val Acc ↑ | Kaggle Private ↓ | Kaggle Public ↓ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **`raw`** | — | **`0.36470`** | `88.84%` | **`0.33607`** | **`0.35885`** |
| **`yolo` (`α=0.20`)** | 4 | `0.42947` | **`89.95%`** | `0.43972` | `0.47415` |
| **`yoloSlim` (`α=0.45`)** | 1 | `0.53118` | `87.27%` | `0.43630` | `0.54874` |

> 在 5 epochs + 無正則化條件下，`CBAM`（`Exp 5`）於第 1 epoch 即達最佳點並開始過擬合，印證後續需在 `03` 導入 `AdamW` + 分層學習率 + `Dropout` + `Label Smoothing` + `HeadPrior` 才能穩定收斂。

---

## 4. 其他基準組（`Exp 2`、`Exp 6`）

### `Exp 2`（ResNet-18 + None）
| 資料源 | Best Epoch | 本地 Val LogLoss ↓ | 本地 Val Acc ↑ | Kaggle Private ↓ | Kaggle Public ↓ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **`raw`** | — | `0.35860` | `87.25%` | `0.36128` | **`0.42424`** |
| **`yolo` (`α=0.20`)** | 2 | **`0.29282`** | **`90.22%`** | **`0.35591`** | `0.50575` |

### `Exp 6`（ResNet-50 + CBAM + Label Smoothing 0.1）
| 資料源 | Best Epoch | 本地 Val LogLoss ↓ | 本地 Val Acc ↑ | Kaggle Private ↓ | Kaggle Public ↓ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **`raw`** | — | **`0.43360*`** | **`89.27%`** | **`0.35451`** | **`0.36498`** |
| **`yolo` (`α=0.20`)** | 3 | `0.47798` | `87.72%` | `0.40017` | `0.38380` |
