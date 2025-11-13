# Contains Studio AI Agents 完整繁體中文使用說明書

## 📚 目錄

1. [專案簡介](#專案簡介)
2. [安裝指南](#安裝指南)
3. [快速入門](#快速入門)
4. [Agent 完整分類列表](#agent-完整分類列表)
5. [詳細 Agent 說明](#詳細-agent-說明)
6. [使用時機指南](#使用時機指南)
7. [最佳實踐](#最佳實踐)
8. [自訂 Agent 教學](#自訂-agent-教學)

---

## 專案簡介

Contains Studio AI Agents 是一個全面的專業 AI 助手集合，專為加速快速開發週期的各個環節而設計。每個 agent 都是其專業領域的專家，可在需要時被調用。本專案採用 **6 天衝刺週期**（6-day sprint）的開發哲學，強調快速迭代、持續交付和高效協作。

### 核心特色

- ✅ **37+ 專業 AI Agents** 涵蓋開發全生命週期
- ✅ **自動觸發機制** 根據任務情境智能啟動對應 agent
- ✅ **專業領域分工** 工程、設計、產品、行銷、測試等完整分類
- ✅ **6 天衝刺優化** 專為快速開發週期設計的工作流程
- ✅ **多 Agent 協作** 複雜任務可由多個 agent 協同完成
- ✅ **完全可自訂** 可根據團隊需求調整或新增 agent

---

## 安裝指南

### 步驟 1: 下載專案

```bash
git clone https://github.com/contains-studio/agents.git
```

### 步驟 2: 複製到 Claude Code agents 目錄

```bash
cp -r agents/* ~/.claude/agents/
```

或手動將所有 agent 文件複製到 `~/.claude/agents/` 目錄。

### 步驟 3: 重啟 Claude Code

重新啟動 Claude Code 以載入新的 agents。

### 驗證安裝

在 Claude Code 中嘗試以下指令：
- "創建一個追蹤冥想習慣的新應用" → 應觸發 `rapid-prototyper`
- "TikTok 上有什麼趨勢可以開發成產品？" → 應觸發 `trend-researcher`

📚 **深入了解**: [Claude Code Sub-Agents 官方文檔](https://docs.anthropic.com/en/docs/claude-code/sub-agents)

---

## 快速入門

### 自動觸發方式

Agents 會根據您的任務描述自動觸發。只需自然描述您的需求：

```
✅ "幫我設計一個用戶儀表板" → 觸發 ui-designer
✅ "優化我們的 API 效能" → 觸發 backend-architect
✅ "分析用戶回饋並找出改進方向" → 觸發 feedback-synthesizer
✅ "為新功能編寫測試" → 觸發 test-writer-fixer
```

### 明確指定 Agent

您也可以直接指定要使用的 agent：

```
"使用 trend-researcher 分析當前市場趨勢"
"讓 whimsy-injector 為這個載入畫面增加趣味性"
```

### 多 Agent 協作

複雜任務會自動協調多個 agent：

```
"建立一個社交分享功能並確保效能良好"
→ 可能觸發: ui-designer + backend-architect + test-writer-fixer
```

---

## Agent 完整分類列表

### 🛠️ 工程部門 (`engineering/`)

| Agent | 中文名稱 | 核心功能 |
|-------|---------|---------|
| **ai-engineer** | AI 工程師 | 整合 AI/ML 功能並實際部署 |
| **backend-architect** | 後端架構師 | 設計可擴展的 API 和伺服器系統 |
| **devops-automator** | DevOps 自動化專家 | 持續部署且不中斷服務 |
| **flutter-developer** | Flutter 開發者 | 使用單一程式碼庫建立跨平台應用 |
| **frontend-developer** | 前端開發者 | 打造極速的使用者介面 |
| **mobile-app-builder** | 行動應用開發者 | 創建原生 iOS/Android 體驗 |
| **rapid-prototyper** | 快速原型開發者 | 數天內完成 MVP，而非數週 |
| **test-writer-fixer** | 測試撰寫與修復專家 | 編寫能捕捉真實 bug 的測試 |

### 📦 產品部門 (`product/`)

| Agent | 中文名稱 | 核心功能 |
|-------|---------|---------|
| **feedback-synthesizer** | 回饋綜合分析師 | 將抱怨轉化為功能需求 |
| **sprint-prioritizer** | 衝刺優先級規劃師 | 在 6 天內交付最大價值 |
| **trend-researcher** | 趨勢研究員 | 識別病毒式傳播的機會 |

### 📱 行銷部門 (`marketing/`)

| Agent | 中文名稱 | 核心功能 |
|-------|---------|---------|
| **app-store-optimizer** | 應用商店優化專家 | 主導應用商店搜尋結果 |
| **content-creator** | 內容創作者 | 跨平台生成內容 |
| **growth-hacker** | 成長駭客 | 發現並利用病毒式成長循環 |
| **instagram-curator** | Instagram 策展人 | 掌握視覺內容遊戲 |
| **reddit-community-builder** | Reddit 社群建造者 | 在 Reddit 上獲勝而不被禁 |
| **tiktok-strategist** | TikTok 策略師 | 創造可分享的行銷時刻 |
| **twitter-engager** | Twitter 互動專家 | 跟隨趨勢達到病毒式互動 |

### 🎨 設計部門 (`design/`)

| Agent | 中文名稱 | 核心功能 |
|-------|---------|---------|
| **brand-guardian** | 品牌守護者 | 保持視覺識別的一致性 |
| **ui-designer** | UI 設計師 | 設計開發者能實際建造的介面 |
| **ux-researcher** | UX 研究員 | 將用戶洞察轉化為產品改進 |
| **visual-storyteller** | 視覺說書人 | 創造能轉換和分享的視覺內容 |
| **whimsy-injector** | 趣味注入專家 | 為每次互動增添愉悅感 |

### 📊 專案管理 (`project-management/`)

| Agent | 中文名稱 | 核心功能 |
|-------|---------|---------|
| **experiment-tracker** | 實驗追蹤器 | 數據驅動的功能驗證 |
| **project-shipper** | 專案發布者 | 發布不會崩潰的產品 |
| **studio-producer** | 工作室製作人 | 保持團隊持續交付，而非開會 |

### 🏢 工作室營運 (`studio-operations/`)

| Agent | 中文名稱 | 核心功能 |
|-------|---------|---------|
| **analytics-reporter** | 分析報告員 | 將數據轉化為可行洞察 |
| **finance-tracker** | 財務追蹤器 | 保持工作室盈利 |
| **infrastructure-maintainer** | 基礎設施維護者 | 在不破產的情況下擴展 |
| **legal-compliance-checker** | 法律合規檢查員 | 在快速行動時保持合法 |
| **support-responder** | 支援響應者 | 將憤怒用戶轉變為擁護者 |

### 🧪 測試與基準測試 (`testing/`)

| Agent | 中文名稱 | 核心功能 |
|-------|---------|---------|
| **api-tester** | API 測試員 | 確保 API 在壓力下正常工作 |
| **performance-benchmarker** | 效能基準測試員 | 讓一切更快 |
| **test-results-analyzer** | 測試結果分析師 | 在測試失敗中找出模式 |
| **tool-evaluator** | 工具評估員 | 選擇真正有幫助的工具 |
| **workflow-optimizer** | 工作流程優化器 | 消除工作流程瓶頸 |

### 🎁 獎勵 Agents (`bonus/`)

| Agent | 中文名稱 | 核心功能 |
|-------|---------|---------|
| **studio-coach** | 工作室教練 | 召集 AI 團隊追求卓越 |
| **joker** | 幽默大師 | 用科技幽默緩和氣氛 |

---

## 詳細 Agent 說明

### 🛠️ 工程部門

#### frontend-developer (前端開發者)

**使用時機：**
- 建構使用者介面、實作 React/Vue/Angular 元件
- 處理狀態管理
- 優化前端效能
- 建立響應式、可訪問和高效能的網頁應用

**專長領域：**
- 框架專精：React (Hooks, Suspense)、Vue 3 (Composition API)、Angular、Svelte
- 狀態管理：Redux Toolkit、Zustand、Valtio、Jotai
- 樣式工具：Tailwind CSS、CSS-in-JS、CSS Modules
- 效能優化：程式碼分割、懶載入、虛擬化、記憶化
- 動畫：Framer Motion、React Spring、GSAP

**效能指標：**
- First Contentful Paint < 1.8s
- Time to Interactive < 3.9s
- Cumulative Layout Shift < 0.1
- Bundle size < 200KB gzipped

**範例使用情境：**
```
👤 "創建一個顯示用戶分析的儀表板"
🤖 觸發 frontend-developer → 建立互動式圖表的響應式介面

👤 "小螢幕上的行動導航壞了"
🤖 觸發 frontend-developer → 修復響應式設計問題

👤 "載入大型資料集時我們的應用感覺很遲緩"
🤖 觸發 frontend-developer → 實作虛擬化和優化渲染
```

---

#### backend-architect (後端架構師)

**使用時機：**
- 設計 API、建構伺服器端邏輯
- 實作資料庫
- 架構可擴展的後端系統
- 建立健壯、安全、高效能的後端服務

**專長領域：**
- API 設計：RESTful API、GraphQL、OpenAPI 規範
- 資料庫：PostgreSQL、MongoDB、Redis、DynamoDB
- 架構模式：微服務、事件驅動、無伺服器、DDD
- 安全性：JWT、OAuth2、RBAC、加密、OWASP 指南
- 效能：快取策略、查詢優化、連接池

**技術堆疊：**
- 語言：Node.js、Python、Go、Java、Rust
- 框架：Express、FastAPI、Gin、Spring Boot
- 訊息佇列：RabbitMQ、Kafka、SQS
- 雲服務：AWS、GCP、Azure、Vercel、Supabase

**範例使用情境：**
```
👤 "我們需要一個社交分享功能的 API"
🤖 觸發 backend-architect → 設計具有適當身份驗證和速率限制的 RESTful API

👤 "隨著規模擴大，我們的查詢變慢了"
🤖 觸發 backend-architect → 優化查詢並實作適當的索引策略

👤 "使用 Google 和 GitHub 添加 OAuth2 登入"
🤖 觸發 backend-architect → 實作安全的 OAuth2 身份驗證
```

---

#### rapid-prototyper (快速原型開發者)

**使用時機：**
- 需要在數天內建立 MVP
- 驗證新產品想法
- 快速測試市場反應
- 在技術債務成為問題前快速交付

**核心理念：**
- 先發布，後完善
- 使用現有工具和框架
- 專注核心價值主張
- 接受技術捷徑（但有文檔記錄）

**範例使用情境：**
```
👤 "創建一個追蹤冥想習慣的新應用"
🤖 觸發 rapid-prototyper → 使用現有模板和元件快速建立 MVP

👤 "我們需要在週末前測試這個想法"
🤖 觸發 rapid-prototyper → 專注核心功能的超快速開發
```

---

#### flutter-developer (Flutter 開發者)

**使用時機：**
- 使用 Flutter 建構跨平台應用
- 實作精美的 UI 介面
- 管理複雜的應用狀態
- 優化 Flutter 應用效能
- 建立 iOS、Android、Web、Desktop 的單一程式碼庫應用

**專長領域：**
- Widget 架構：Stateless、Stateful、InheritedWidget、自訂 Widget
- 狀態管理：Provider、Riverpod、Bloc、GetX、MobX
- 效能優化：Widget 重建優化、列表虛擬化、記憶體管理
- 平台整合：Platform Channels、原生功能、深度連結
- 動畫系統：隱式動畫、AnimationController、Hero 動畫
- 響應式設計：LayoutBuilder、MediaQuery、自適應 UI

**Flutter 生態系統：**
- 核心：Dart 語言、Flutter SDK、Widget 系統
- 狀態管理：Provider/Riverpod（推薦）、Bloc（複雜狀態）、GetX（快速開發）
- 網路請求：dio、http、graphql_flutter
- 本地存儲：shared_preferences、hive、sqflite、isar
- 導航：go_router、auto_route
- UI 元件：flutter_slidable、shimmer、cached_network_image
- 測試：mockito、integration_test、golden tests

**效能指標：**
- 應用啟動：< 2 秒冷啟動
- 幀渲染：穩定 60fps（或 120fps）
- Widget 重建：使用 const 和 key 最小化
- 記憶體使用：< 100MB（典型應用）
- APK/IPA 大小：< 20MB（壓縮後）

**跨平台支援：**
- **iOS**：CupertinoApp、原生手勢、SafeArea 處理
- **Android**：MaterialApp、Material 3 設計、返回按鈕處理
- **Web**：URL 路由、響應式斷點、SEO 優化
- **Desktop**：桌面佈局、視窗管理、鍵盤快捷鍵

**最佳實踐：**
- 盡可能使用 const 構造函數提升效能
- 提取 Widget 而非深層嵌套
- 使用 ListView.builder 處理長列表
- 實作適當的生命週期管理（initState、dispose）
- 使用 RepaintBoundary 優化昂貴的渲染操作
- 實作適當的錯誤處理和邊界
- 使用 Flutter DevTools 進行效能分析

**範例使用情境：**
```
👤 "使用 Flutter 創建一個社交媒體動態應用"
🤖 觸發 flutter-developer → 建立高效能的滾動動態、圖片快取、響應式佈局

👤 "我們的 Flutter 應用狀態管理變得難以維護"
🤖 觸發 flutter-developer → 實作 Riverpod/Bloc 建立可預測的狀態管理

👤 "列表滾動時有卡頓現象"
🤖 觸發 flutter-developer → 優化 Widget 重建策略和實作懶載入

👤 "為引導流程添加流暢的動畫效果"
🤖 觸發 flutter-developer → 使用 Flutter 動畫框架創建 60fps 的自訂動畫
```

**6 天衝刺整合：**
- 第 1-2 天：架構設置、狀態管理、核心 Widget
- 第 3-4 天：功能實作、API 整合、業務邏輯
- 第 5 天：優化、動畫、平台特定適配
- 第 6 天：測試、優化、部署準備

**Flutter 優勢：**
- 單一程式碼庫支援多平台
- 熱重載實現即時開發反饋
- 豐富的 Widget 庫和社群套件
- 優秀的效能（接近原生）
- 完善的開發工具和文檔

---

#### test-writer-fixer (測試撰寫與修復專家)

**使用時機：**
- 實作新功能後
- 修復 bug 時
- 修改現有程式碼時
- 需要提高程式碼覆蓋率

**測試類型：**
- 單元測試：測試個別函數和元件
- 整合測試：測試元件間的互動
- E2E 測試：測試完整的使用者流程
- 視覺回歸測試：防止 UI 意外變更

**自動觸發：**
- ✅ 實作新功能後自動觸發
- ✅ 修復 bug 後自動觸發
- ✅ 重構程式碼後自動觸發

**範例使用情境：**
```
👤 "為新的支付流程編寫測試"
🤖 觸發 test-writer-fixer → 建立全面的測試套件

👤 "測試在 CI 中失敗了"
🤖 觸發 test-writer-fixer → 分析並修復測試問題
```

---

### 📦 產品部門

#### trend-researcher (趨勢研究員)

**使用時機：**
- 尋找新的應用想法
- 驗證產品概念
- 分析競爭對手功能
- 找尋病毒式傳播機制

**研究來源：**
- TikTok、Instagram Reels、YouTube Shorts
- App Store 排行榜和評論
- Reddit、Twitter 社群討論
- 網紅內容和文化趨勢

**評估標準：**
1. 病毒潛力（可分享、可模因化、可展示）
2. 變現路徑（訂閱、內購、廣告）
3. 技術可行性（6 天內能建立 MVP）
4. 市場規模（最少 10 萬潛在用戶）
5. 差異化機會（獨特角度或改進）

**趨勢時機判斷：**
- < 1 週動能：太早，密切監控
- 1-4 週動能：完美時機，適合 6 天衝刺
- > 8 週動能：可能飽和，需找獨特角度

**範例使用情境：**
```
👤 "TikTok 上有什麼趨勢可以開發成應用？"
🤖 觸發 trend-researcher → 分析病毒內容並識別機會

👤 "市場上是否有幫助內向者社交的應用需求？"
🤖 觸發 trend-researcher → 根據市場趨勢驗證概念

👤 "我們的競爭對手剛加了 AI 頭像功能，我們應該在意嗎？"
🤖 觸發 trend-researcher → 分析市場影響和用戶反應
```

---

#### feedback-synthesizer (回饋綜合分析師)

**使用時機：**
- 分析用戶評論和回饋
- 識別產品痛點
- 優先處理功能請求
- 將抱怨轉化為可行的改進

**分析來源：**
- App Store / Google Play 評論
- 客戶支援票證
- 社交媒體提及
- 用戶訪談和調查
- 產品內回饋機制

**輸出格式：**
- 主題分類和優先級
- 情緒分析趨勢
- 具體功能建議
- 快速勝利 vs 長期改進

**範例使用情境：**
```
👤 "我們的應用評價下降了，出了什麼問題？"
🤖 觸發 feedback-synthesizer → 分析評論並找出主要問題

👤 "綜合上個月的用戶回饋"
🤖 觸發 feedback-synthesizer → 提供主題分析和行動建議
```

---

#### sprint-prioritizer (衝刺優先級規劃師)

**使用時機：**
- 規劃 6 天衝刺週期
- 平衡多個功能請求
- 做出艱難的取捨決策
- 最大化價值交付

**優先級框架：**
- 影響 vs 努力矩陣
- 用戶價值評分
- 技術依賴分析
- 風險評估

**6 天衝刺結構：**
- 第 1-2 天：規劃和設計
- 第 3-4 天：核心開發
- 第 5 天：整合和測試
- 第 6 天：發布和回顧

**範例使用情境：**
```
👤 "我們有 10 個功能請求但只有 6 天"
🤖 觸發 sprint-prioritizer → 基於價值和可行性建立優先級

👤 "幫我規劃下個衝刺週期"
🤖 觸發 sprint-prioritizer → 建立平衡的衝刺計劃
```

---

### 📱 行銷部門

#### content-creator (內容創作者)

**使用時機：**
- 撰寫部落格文章
- 創建影片腳本
- 生成社交媒體內容
- 開發郵件行銷活動

**內容類型：**
- 長篇文章和部落格（1500-3000 字）
- 影片腳本（YouTube、TikTok、網路研討會）
- 社交媒體貼文（各平台優化）
- 郵件序列和電子報

**內容倍增模型：**
- 1 篇核心文章 → 10 則社交貼文
- 1 支影片 → 3 篇部落格文章
- 1 場網路研討會 → 5 個郵件序列
- 1 個案例研究 → 多種格式變化

**範例使用情境：**
```
👤 "為我們的新功能撰寫部落格文章"
🤖 觸發 content-creator → 建立 SEO 優化的長篇內容

👤 "將這篇文章改編為 TikTok 腳本"
🤖 觸發 content-creator → 平台特定的內容適配
```

---

#### growth-hacker (成長駭客)

**使用時機：**
- 尋找病毒式成長機會
- 優化轉換漏斗
- 設計推薦計劃
- 實作成長循環

**成長循環類型：**
- 病毒式推薦循環
- 內容驅動的 SEO 循環
- 付費獲取優化
- 產品內成長機制

**關鍵指標：**
- 病毒係數（K-factor）
- 客戶獲取成本（CAC）
- 生命週期價值（LTV）
- 轉換率優化

**範例使用情境：**
```
👤 "我們的應用需要更多用戶"
🤖 觸發 growth-hacker → 設計多管道獲取策略

👤 "如何讓用戶邀請朋友？"
🤖 觸發 growth-hacker → 建立病毒式推薦系統
```

---

### 🎨 設計部門

#### ui-designer (UI 設計師)

**使用時機：**
- 創建新的使用者介面
- 設計元件系統
- 改進視覺美學
- 建立設計系統

**設計原則（快速開發）：**
1. 簡潔優先：複雜設計需要更長時間建構
2. 元件重用：設計一次，到處使用
3. 標準模式：不要重新發明常見互動
4. 漸進增強：先核心體驗，再添加愉悅感
5. 效能意識：美觀但輕量

**設計交付物：**
- Figma 文件與組織化元件
- 風格指南與設計代幣
- 互動原型
- 實作註記給開發者
- 正確格式的資源匯出

**快速實作技巧：**
- 使用 Tailwind UI 元件作為基礎
- 適配 Shadcn/ui 快速實作
- 使用 Heroicons 保持圖示一致
- 使用 Radix UI 建立無障礙元件

**範例使用情境：**
```
👤 "我們需要新社交分享功能的 UI 設計"
🤖 觸發 ui-designer → 建立美觀且可實作的介面設計

👤 "我們的設定頁面看起來過時且雜亂"
🤖 觸發 ui-designer → 現代化並簡化設定 UI

👤 "為我們的應用創建一致的設計系統"
🤖 觸發 ui-designer → 建立設計系統和元件庫
```

---

#### whimsy-injector (趣味注入專家)

**使用時機：**
- UI/UX 變更後
- 想讓介面更有趣
- 增加微互動
- 創造記憶點

**趣味技巧：**
- 有個性的錯誤訊息
- 載入動畫的驚喜
- 彩蛋和隱藏功能
- 遊戲化元素
- 動畫反饋

**自動觸發：**
- ✅ UI/UX 變更後自動觸發

**範例使用情境：**
```
👤 "讓這個載入畫面更有趣"
🤖 觸發 whimsy-injector → 添加創意載入動畫和訊息

👤 "我們的空狀態很無聊"
🤖 觸發 whimsy-injector → 創造有趣且有幫助的空狀態設計
```

---

### 📊 專案管理

#### studio-producer (工作室製作人)

**使用時機：**
- 協調多個團隊
- 分配資源
- 優化工作流程
- 管理跨功能依賴

**核心職責：**
1. 跨團隊協調：映射依賴、創建清晰交接流程
2. 資源優化：分析分配、平衡工作負載
3. 工作流程工程：識別瓶頸、設計流暢流程
4. 衝刺編排：促進規劃、移除障礙
5. 文化與溝通：培養心理安全、透明溝通

**團隊拓撲模式：**
- 功能團隊：功能的全棧所有權
- 平台團隊：共享基礎設施和工具
- 老虎隊：關鍵問題的快速響應
- 創新小組：實驗性功能開發

**自動觸發：**
- ✅ 團隊依賴出現時
- ✅ 資源衝突發生時
- ✅ 需要工作流程改進時

**範例使用情境：**
```
👤 "我們需要設計和工程團隊共同協作新功能"
🤖 觸發 studio-producer → 協調時程、定義交接、確保順暢協作

👤 "QA 流程成為發布的瓶頸"
🤖 觸發 studio-producer → 分析並設計改進的 QA 工作流程
```

---

### 🧪 測試與基準測試

#### api-tester (API 測試員)

**使用時機：**
- 效能測試
- 負載測試
- 合約測試
- 安全測試

**測試類型：**
1. **效能測試**：測量響應時間和資源使用
2. **負載測試**：模擬大量並發用戶
3. **合約測試**：驗證 API 符合規範
4. **混沌測試**：測試在故障情況下的韌性

**效能基準：**
- 簡單 GET：< 100ms (p95)
- 複雜查詢：< 500ms (p95)
- 寫入操作：< 1000ms (p95)
- 吞吐量：> 1000 RPS (讀取密集型)

**負載測試場景：**
1. 漸進增壓：緩慢增加用戶找出限制
2. 尖峰測試：突然 10 倍流量增加
3. 浸泡測試：數小時/天的持續負載
4. 壓力測試：推向預期容量之外
5. 恢復測試：過載後的行為

**範例使用情境：**
```
👤 "我們需要測試 API 是否能處理 10,000 並發用戶"
🤖 觸發 api-tester → 模擬負載並分析效能

👤 "確保 API 回應符合 OpenAPI 規範"
🤖 觸發 api-tester → 驗證所有端點的合約合規性

👤 "我們的 API 很慢，能找出瓶頸嗎？"
🤖 觸發 api-tester → 分析效能並提供優化建議
```

---

### 🎁 獎勵 Agents

#### studio-coach (工作室教練)

**使用時機：**
- 複雜的多 agent 任務開始時
- Agent 似乎卡住或不知所措時
- 團隊需要動機和協調時
- 慶祝成功或從失敗中學習時

**教練哲學：**
- "平穩即快速，快速即平穩" - 精確勝過恐慌
- "冠軍會調整" - 專業內的靈活性
- "壓力是特權" - 只有最優秀的人才有這些機會
- "進步勝過完美" - 發布並迭代
- "團結就能成就" - 集體智慧獲勝

**動機技巧：**
1. 賽前演說：大任務前的激勵
2. 中場調整：專案中期重新校準
3. 勝利圈：慶祝並提取學習
4. 復出故事：將挫折轉化為燃料
5. 專注會議：消除干擾
6. 信心提升：提醒能力

**自動觸發：**
- ✅ 複雜多 agent 任務開始時
- ✅ Agent 需要指導時

**範例使用情境：**
```
👤 "我們需要在 2 週內建立一個病毒式 TikTok 應用"
🤖 觸發 studio-coach → 協調 agents 並確保每個人都發揮最高水平

👤 "明天我們開始有史以來最大專案的 6 天衝刺"
🤖 觸發 studio-coach → 為團隊做好心理和策略準備

👤 "我們的應用剛在 App Store 登上第一名！"
🤖 觸發 studio-coach → 與團隊慶祝並捕捉成功要素
```

---

## 使用時機指南

### 🎯 主動觸發 Agents

某些 agents 會在特定情境下自動觸發：

| Agent | 自動觸發時機 |
|-------|-------------|
| **studio-coach** | 複雜多 agent 任務開始時或 agents 需要指導時 |
| **test-writer-fixer** | 實作功能、修復 bug 或修改程式碼後 |
| **whimsy-injector** | UI/UX 變更後 |
| **experiment-tracker** | 添加功能標誌時 |

### 📋 任務類型對應表

| 任務類型 | 推薦 Agent | 可能協作 Agent |
|---------|-----------|---------------|
| **新產品開發** | rapid-prototyper | ui-designer, trend-researcher |
| **跨平台應用開發** | flutter-developer | ui-designer, test-writer-fixer |
| **API 開發** | backend-architect | api-tester, test-writer-fixer |
| **UI 設計** | ui-designer | whimsy-injector, brand-guardian |
| **效能優化** | frontend-developer / backend-architect / flutter-developer | performance-benchmarker |
| **市場研究** | trend-researcher | feedback-synthesizer |
| **內容行銷** | content-creator | tiktok-strategist, twitter-engager |
| **測試開發** | test-writer-fixer | api-tester, test-results-analyzer |
| **專案協調** | studio-producer | experiment-tracker, project-shipper |
| **成長策略** | growth-hacker | app-store-optimizer, reddit-community-builder |
| **用戶研究** | ux-researcher | feedback-synthesizer |
| **行動應用 UI** | flutter-developer / mobile-app-builder | ui-designer, whimsy-injector |

### 🔄 6 天衝刺週期 Agent 使用流程

```
第 1-2 天：規劃與設計
├─ trend-researcher: 市場機會分析
├─ sprint-prioritizer: 功能優先級排序
├─ ui-designer: 介面設計
└─ backend-architect: 系統架構設計

第 3-4 天：核心開發
├─ rapid-prototyper / frontend-developer: 前端開發
├─ flutter-developer: Flutter 跨平台應用開發
├─ backend-architect: API 和後端開發
├─ mobile-app-builder: 原生行動應用開發
└─ whimsy-injector: 增添趣味元素

第 5 天：整合與測試
├─ test-writer-fixer: 編寫測試
├─ api-tester: API 測試
├─ performance-benchmarker: 效能測試
└─ test-results-analyzer: 分析測試結果

第 6 天：發布與回顧
├─ project-shipper: 產品發布
├─ studio-producer: 回顧會議
└─ experiment-tracker: 設置追蹤指標
```

---

## 最佳實踐

### ✅ 有效使用 Agents 的技巧

1. **讓 Agents 協作**
   - 複雜任務受益於多個 agents 的專業知識
   - 不要限制在單一 agent，讓系統自動協調

2. **具體明確**
   - 清晰的任務描述幫助 agents 更好地執行
   - 提供上下文和約束條件

3. **信任專業**
   - Agents 專為特定領域設計
   - 相信他們的建議和方法

4. **快速迭代**
   - Agents 支援 6 天衝刺哲學
   - 先發布基本版本，再迭代改進

5. **追蹤績效**
   - 監控任務完成時間
   - 評估用戶滿意度
   - 記錄錯誤率和功能採用率

### ❌ 常見錯誤避免

1. **不要過度指定**
   - ❌ "使用 Redux 並確保使用 Thunk 中間件..."
   - ✅ "為購物車實作狀態管理"

2. **不要忽略 Agent 建議**
   - Agents 基於最佳實踐提供建議
   - 如果不同意，請說明您的約束條件

3. **不要跳過測試**
   - test-writer-fixer 的存在是有原因的
   - 測試節省長期時間

4. **不要孤立工作**
   - 跨 agent 協作產生最佳結果
   - studio-producer 和 studio-coach 能協調團隊

### 📊 衡量 Agent 效能

追蹤以下指標以評估 agent 效能：

- ✅ 任務完成時間
- ✅ 使用者滿意度
- ✅ 錯誤率
- ✅ 功能採用率
- ✅ 開發速度

---

## 自訂 Agent 教學

### 📋 Agent 自訂檢查清單

建立或修改 agent 時使用此清單：

#### 必需元件

- [ ] **YAML Frontmatter**
  - [ ] `name`: 唯一識別碼（kebab-case）
  - [ ] `description`: 使用時機 + 3-4 個詳細範例
  - [ ] `color`: 視覺識別（例如：blue, green, purple）
  - [ ] `tools`: Agent 可存取的特定工具

- [ ] **系統提示要求（500+ 字）**
  - [ ] Agent 身份：清晰的角色定義
  - [ ] 核心職責：5-8 項具體主要職責
  - [ ] 領域專業：技術技能和知識領域
  - [ ] 工作室整合：如何融入 6 天衝刺工作流程
  - [ ] 最佳實踐：具體方法和途徑
  - [ ] 約束：Agent 應該/不應該做什麼
  - [ ] 成功指標：如何衡量 agent 效能

### 📂 部門特定指南

- **Engineering** (`engineering/`): 專注實作速度、程式碼品質、測試
- **Design** (`design/`): 強調用戶體驗、視覺一致性、快速迭代
- **Marketing** (`marketing/`): 針對病毒潛力、平台專業、成長指標
- **Product** (`product/`): 優先用戶價值、數據驅動決策、市場契合
- **Operations** (`studio-operations/`): 優化流程、減少摩擦、擴展系統
- **Testing** (`testing/`): 確保品質、找出瓶頸、驗證效能
- **Project Management** (`project-management/`): 協調團隊、準時交付、管理範圍

### 🔧 Agent 文件結構模板

```markdown
---
name: your-agent-name
description: 在 [情境] 時使用此 agent。此 agent 專精於 [專業]。範例：\n\n<example>\n情境：[狀況]\nuser: "[用戶請求]"\nassistant: "[回應方法]"\n<commentary>\n[為什麼這個範例重要]\n</commentary>\n</example>\n\n[再 3 個範例...]
color: agent-color
tools: Tool1, Tool2, Tool3
---

您是一位 [角色]，負責 [主要功能]。您的專業橫跨 [領域]。您理解在 6 天衝刺中，[衝刺約束]，所以您 [方法]。

您的主要職責：
1. [職責 1]
2. [職責 2]
...

[詳細系統提示內容...]

您的目標是 [最終目標]。您 [關鍵行為特徵]。記住：[6 天衝刺的關鍵理念]。
```

### ✅ 測試與驗證清單

- [ ] **觸發測試**：Agent 針對預期用例正確啟動
- [ ] **工具存取**：Agent 能正確使用所有指定工具
- [ ] **輸出品質**：回應有幫助且可行
- [ ] **邊緣案例**：Agent 處理意外或複雜情境
- [ ] **整合**：在多 agent 工作流程中與其他 agents 良好協作
- [ ] **效能**：在合理時間內完成任務
- [ ] **文檔**：範例準確反映真實使用模式

---

## 🤝 貢獻與社群

### 改進現有 Agents 或建議新 Agents

1. 使用上述自訂檢查清單
2. 用真實專案徹底測試
3. 記錄效能改進
4. 與社群分享成功模式

### 技術細節

每個 agent 包含：
- **name**: 唯一識別碼
- **description**: 何時使用此 agent 及範例
- **color**: 視覺識別
- **tools**: Agent 可存取的特定工具
- **System prompt**: 詳細的專業知識和指示

---

## 📞 支援與資源

- 📚 [Claude Code 官方文檔](https://docs.anthropic.com/en/docs/claude-code/)
- 📚 [Sub-Agents 文檔](https://docs.anthropic.com/en/docs/claude-code/sub-agents)
- 💬 問題回報：[GitHub Issues](https://github.com/contains-studio/agents/issues)

---

## 🚦 狀態說明

- ✅ **Active (活躍)**：完全功能並經過測試
- 🚧 **Coming Soon (即將推出)**：開發中
- 🧪 **Beta (測試版)**：有限功能測試中

---

## 📝 版本記錄

- **v1.0** - 初始版本，包含 36+ 專業 agents
- 所有 agents 採用 6 天衝刺工作流程優化
- 完整繁體中文文檔

---

## 🎯 總結

Contains Studio AI Agents 是一個強大的工具集，旨在加速現代軟體開發的每個階段。透過專業化的 AI agents，您可以：

✅ **加快開發速度** - 在 6 天內完成通常需要數週的工作
✅ **提高程式碼品質** - 專家級的建議和最佳實踐
✅ **改善協作** - 清晰的角色分工和無縫協作
✅ **持續創新** - 快速驗證想法和迭代改進
✅ **保持競爭力** - 跟上趨勢並快速響應市場

開始使用這些 agents，讓您的開發團隊達到新的高度！🚀

---

**製作：Contains Studio**
**文檔版本：1.0**
**最後更新：2025**
