# 簡介
**Build The Earth (BTE)** 是一個世界最大的 Minecraft 專案計劃[*](https://www.guinnessworldrecords.com/world-records/734997-biggest-minecraft-project)，目標是以 1：1 的比例在 Minecraft 中重現整個地球。而 **BTE 臺灣** 就是負責還原臺灣的團隊。

延伸閱讀：[老王賣瓜]()
# 核心
## 地圖系統
要達到還原地球的目標，首要問題是如何將「地**球**」攤平到 Minecraft 世界中，這就如同繪製一張地圖一般，需要透過投影法，展開弧形的地球表面。建立起座標系統的對應後便能將地形、道路等資料匯入到遊戲中。
### 地圖投影
展開弧面必然伴隨形狀或面積的變形，選擇一個適合BTE的投影法很重要，BTE採用的是類 Dymaxion 的正形投影，以形狀與面積變形較小的 Dymaxion 地圖為基底。
![image](https://github.com/user-attachments/assets/c4195f35-f727-4b42-b292-864212fb550c)
## 建築高度
Minecraft 的建築範圍是有限的，高度方向的座標範圍限制：在 1.17 以前是 0 ~ 255；後來變更為 -64 ~ 319。兩者對於還原地球這個目標來說都完全是不夠的，因此需要透過一些手段來解決這個問題。
### CubicChunks (CC)
CC 是一個改變 Minecraft 地圖資料儲存方式的 1.12 模組，能使 Minecraft 有近乎無限的建築高度。缺點是開發速度極慢。
### 資料包 (DataPack)
