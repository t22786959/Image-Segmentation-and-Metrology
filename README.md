
### 📌 核心任務

目標對圖像中的動物進行Image Segmentation與雙眼keypoint偵測，對偵測到的動物進行雙眼距離測量和動物右眼間的距離測量。

<img src="demo/1.jpg" width="400">

### 📌 主要架構

整個流程結合了兩個模型，是一個兩階段的偵測與分割任務，確保先鎖定動物個體，再精準定位keypoints。

#### 階段一：動物偵測與實例分割 (使用 Mask R-CNN)

1.  將圖片輸入預訓練的 Mask R-CNN 模型
2.  過濾掉不是動物的物件
3.  最後輸出每一隻動物儲存其Bounding Box和Segmentation Mask

#### 階段二：眼睛關鍵點偵測 (使用 Keypoint R-CNN)

1.  利用上階段得到的物件框將圖片裁切成僅包含該動物的局部圖片
2.  將裁剪後的局部圖片輸入 Keypoint R-CNN 模型進行推論
3.  最後輸出keypoints並提取左眼和右眼的座標

<img src="demo/2.png" width="400" style="display:block; margin:0;">
<img src="demo/3.png" width="400" style="display:block; margin:0;">

### 📌 採用的 AI 模型與評估

| 步驟 | 模型名稱 | 類別 | 選擇原因 |
| :--- | :--- | :--- | :--- |
| **Segmentation** | **Mask R-CNN (ResNet50-FPN)** | 實例分割 (Instance Segmentation) | 1. 可以同時完成物件偵測和像素級分割。<br>2. 預訓練在 COCO 資料集上，效果好 |
| **keypoints** | **Keypoint R-CNN (ResNet50-FPN)** | 關鍵點偵測 (Keypoint Detection) | 1. keypoint包含了左眼與右眼，不需額外偵測演算法。<br>2. 小缺點他是基於人類影像做訓練，但效果還是比傳統CV方式好 |

#### 評估標準：信心度 (Score)

* **Segmentation**：僅保留 $Score > 0.5$ 的偵測結果
* **keypoints(眼睛)**：僅保留 $Visibility > 0.3$ 的眼睛關鍵點

### 📌 採用的AI套件
本次採用 torchvision，因其提供 Mask R-CNN、Keypoint R-CNN 的預訓練模型，環境安裝穩定、幾乎無套件衝突。
| 套件 | 主要功能 | 優點 | 缺點 | 
|------|---------|------|------|
| **torchvision** | 模型快速測試 | 快速開發、少套件衝突 | 模型種類相對較少（如動畫類） | 
| **OpenMMLab** | 進階 CV 任務 | 模型豐富、效果強 | 與 CUDA／PyTorch 版本相依度高 | 


### 📌 測量方法與公式

所有測量均使用**像素距離 (Pixel Distance)**，計算兩個偵測到的關鍵點 (眼睛) 之間的歐氏距離。

#### 1. 雙眼距離 (Binocular Distance)

這是每隻動物**左眼**和**右眼**之間的像素距離。

* **公式**：歐幾里得距離 (Euclidean Distance)
    $$
    d_{\text{binocular}} = \sqrt{(x_{R} - x_{L})^2 + (y_{R} - y_{L})^2}
    $$
    其中 $(x_{L}, y_{L})$ 和 $(x_{R}, y_{R})$ 分別為左眼和右眼的像素座標。

#### 2. 動物間距離 (Inter-Animal Distance)

這是任意兩隻動物 $\text{Animal}_i$ 和 $\text{Animal}_j$ 的**右眼**之間的像素距離。

* **公式**：歐幾里得距離 (Euclidean Distance)
    $$
    d_{\text{inter}} = \sqrt{(x_{R,j} - x_{R,i})^2 + (y_{R,j} - y_{R,i})^2}
    $$
    其中 $(x_{R,i}, y_{R,i})$ 和 $(x_{R,j}, y_{R,j})$ 分別為 $\text{Animal}_i$ 和 $\text{Animal}_j$ 右眼的像素座標。

### 📌 驗證機制 

COCO資料集並沒有眼睛的標籤資料，因此主要採用視覺化驗證。

1.  **分割與關鍵點視覺化**：
    * 分割輪廓：將 Mask R-CNN 輸出的動物輪廓(Mask)疊加於原圖上，驗證偵測範圍是否正確。
    * 眼睛位置：將 Keypoint R-CNN 輸出的眼睛Keypoint標記在原圖上，驗證關鍵點的準確性。
2.  **距離線段視覺化**：
    * 在圖像上直接繪製連接兩眼的線段，並標註計算出的像素距離。使用肉眼可以直觀判斷距離數值與視覺長度是否匹配。

### 📌 Visualization
<img src="demo/4.png" width="400" style="display:block; margin:0;">
<img src="demo/5.png" width="400" style="display:block; margin:0;">
<img src="demo/7.png" width="400" style="display:block; margin:0;">
<img src="demo/6.png" width="400" style="display:block; margin:0;">