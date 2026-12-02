# G~L 自然發音 × 交通工具

給國小／國中英文老師用的**互動式自然發音網頁教材**。單一 HTML 檔，離線也能用，支援瀏覽器語音合成與老師真人錄音。

## 內容

- **46 個交通相關單字**，全部 G / H / I / J / K / L 開頭（保留 `jet`（客機）、`helicopter`（直升機）、`kite`（風箏）、`lorry`（貨車）；其餘改為新的 G 開頭單字）
  - `Gg /dʒ/`：jet, girl, go, good, green, grape, goat, gorilla, gift
  - `Hh /h/`：helicopter, hat, hand, head, happy, hello, horse, house, hot, hippo
  - `Ii /aɪ/`：ice, ice cream, igloo, iguana, in, ink, insect
  - `Jj /dʒ/`：jam, jar, juice, jump, jacket
  - `Kk /k/`：key, kid, king, kangaroo, koala, kite
  - `Ll /l/`：leaf, leg, like, lemon, lamp, lion, look, love, lorry
- **📇 單字卡**：點卡片唸單字、0.45× 超慢速、🎙 老師錄音、✅ 標記已學會（存在本機）
- **📖 字母音對照表**：26 個字母的「字母名 vs 字母音」對照
  - 字母名：G→/dʒ/、H→/h/、I→/aɪ/、J→/dʒ/、K→/k/、L→/l/
  - 字母音：**C 雖然是 /k/，拼讀時要念「cuh／可阿」**，不是「see／西」
  - 每格有 🔈 只念音、🎙 錄音，以及該字母的其他念法（多音字對照）
- **🔤 逐音**（自然發音三步驟）：① 開頭字母名 → ② 該單字的實際首音 → ③ 慢速整字 + 正常整字
- **🎧 聽音選字**：10 題、4 選 1，支援鍵盤 1~4 作答，計分與最佳紀錄
- **🖼 看圖配對**：圖文配對遊戲，計步數

## 線上使用

<網址會在啟用 GitHub Pages 後出現在 README 這裡>

直接開啟 `index.html` 也可以離線使用。

## 給老師的說明

### 發音設定
右上角可切換：

- **發音音色**：美式 / 英式，或指定特定語音
- **速度**：0.4×（超慢）～ 1.15×（快）
- **口音**：🇺🇸 美式 / 🇬🇧 英式

### 如果沒有聲音
1. 先按右上 **🔈 試聽**，再看 **🔊 狀態** 顯示什麼
2. 「找不到英文語音」→ 改用 Chrome / Edge，並安裝語音套件
   - Windows：設定 → 時間與語言 → 語音 → 新增 English (United States)
   - Mac：系統設定 → 輔助使用 → 旁白 → 系統語音下載 English
3. 仍沒聲音 → 直接用 **🎙 錄音**（麥克風錄一次，之後都用你的真人聲音）

> 錄音存在瀏覽器的 localStorage，只在**你這台電腦**上，不會上傳到 GitHub。

### 建議教學流程
1. 先讀該字母組單字卡（點卡片聽示範）
2. 用 **🔤 逐音** 拆解：字母名 → 首音 → 整字
3. 玩 **🎧 聽音選字** 做聽力檢核
4. 玩 **🖼 看圖配對** 收尾複習
5. 有時間就錄該字母的「音」，之後全班都用你的聲音

## 技術說明

- 純靜態、單一 HTML 檔，無框架、無外部依賴、無網路請求
- 發音用 Web Speech API（`speechSynthesis`），採佇列式播放避免 Chrome 截音與卡頓
- 錄音用 `MediaRecorder` + `localStorage`
- 支援離線：`file://` 直接開啟即可

## 授權

供教學使用，歡迎修改與分享。
