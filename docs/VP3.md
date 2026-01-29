# VP3 (The Sentinel) 構建與初始化規畫書 [2026-01-26]

## 1. 核心定位
* **代號**：The Sentinel (本地守衛 / CIO)
* **載體**：Mac Mini (M4 Chip)
* **作業環境**：macOS Native
* **核心組件**：Clawdbot + Local Antigravity + Raycast/Terminal
* **職責**：24/7 系統監測、GUI 自動化、高敏感數據處理、VP2 斷線備援 (Failover)。

## 2. 初始部署目標 (Source: GitHub)
請執行代理權限，將核心骨幹下載至本地：
* **目標項目**：Clawdbot (Open Source Agent OS)
* **GitHub URL**：https://github.com/clawdbot/clawdbot.git
* **存放路徑**：`~/VP3/Core/Clawdbot`

## 3. MVP1 定義：The Bridge (中介者)
**核心目標**：建立 iPhone 與 IDE AI (Antigravity) 之間的通訊橋樑。
**運作流程**：
1. **User (iPhone)**：透過手機發送指令給 VP3 (Clawdbot)。
2. **VP3 (Middleware)**：將指令轉發至 IDE 監聽代碼或文件 (e.g. `bridge/to-ide.md`)。
3. **IDE Agent (Antigravity)**：讀取指令，執行開發任務，並撰寫回覆 (e.g. `bridge/from-ide.md`)。
4. **VP3 (Middleware)**：讀取回覆並推播回 User 手機。
**價值**：實現遠端遙控 IDE 進行開發決策的「雙向迴路」。

### 下載與初始化指令 (Antigravity 執行)：
1. **Clone 項目**：
   `git clone https://github.com/clawdbot/clawdbot.git ~/VP3/Core/Clawdbot`
2. **環境診斷**：
   - 檢查 Python 3.10+ 或 Node.js 運行環境。
   - 掃描 `README.md` 中的依賴需求。
3. **依賴安裝**：
   - 自動執行 `pip install` 或 `npm install`。
   - 針對 M4 晶片 (ARM 構架) 優化依賴選型。

## 3. 守衛任務配置 (Task Manifest)
完成下載後，請依照以下邏輯進行配置：

### A. 自動化監測 (Sentinel Logic)
* **量化交易監控**：部署 Python 腳本監控 XAUUSD/DXY 波動，異常時透過 Telegram 報警。
* **系統健康檢查**：每 4 小時檢查一次 Mac Mini 負載與網路連線狀態。

### B. GUI 控制與自動化
* **權限授權**：配置 macOS Accessibility 與 Screen Recording 權限。
* **能力模塊**：整合 Open Interpreter Computer API，確保能透過「看著螢幕」完成 VP2 無法觸及的 GUI 操作。

### C. 隱私護城河
* **數據區隔**：所有加密金鑰、未公開策略文件僅能存在於此本地環境，嚴禁上傳雲端。

## 4. 戰略合夥人指令 (Final Executive Order)
> 「請接管此文件，完成下載後，對專案代碼進行第一性原理拆解。請向我回報該系統的『核心運作邏輯』以及『如何在不犧牲安全性的情況下，將你的 GUI 操作權限最大化』。完成後，將此項目的 Super Blueprint 存入本地長期記憶。」

---
*Status: Pending Execution*
*Created by: VP1 (Strategic Brain)*