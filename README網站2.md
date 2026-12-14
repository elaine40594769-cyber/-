# StatQuest V7.0 — 統計學闖關與學習成效分析平台

大學統計學期末專題。以中英文知識庫、遊戲化測驗、描述統計實驗及學習紀錄分析串聯學習流程。

## 使用方式
下載 `index.html`，以 Chrome、Edge、Safari 或 Firefox 開啟。建議連線使用。無需安裝套件、登入或後端。Chart.js 4.4.9 與 MathJax 3.2.2 由 jsDelivr CDN 載入；離線時圖表及數學排版可能不可用，純文字公式仍可閱讀。

## 功能及架構
| 區域 | 功能 | 程式架構 |
|---|---|---|
| Home | 進度、最高分、成就 | updateHome、renderAchievements |
| Library | 六類知識、搜尋、翻卡 | libraryData、renderLibrary、renderFlash |
| Quiz | 五關各十題，每次五題、80% 通關 | bank、makeQuiz、shuffle、finish |
| Lab | 資料驗證、描述統計、四種圖表、兩種實驗 | parse、stats、render、boxplot（獨立模組） |
| Dashboard | 真實／模擬資料、五種圖表、CSV | enrich、dashStats、renderDashboard |
| Mistakes | 錯題次數、複習、掌握標記 | recordMistake、renderMistakes、renderReviewQuiz |
| About | 動機、工具、資料來源、限制、函式庫狀態 | dependencyStatus、MathJax |

所有自訂 HTML、CSS、JavaScript 均在 index.html。showPage 管理頁面切換；LocalStorage 保存真實測驗、模擬紀錄、錯題及主題偏好。模擬紀錄不參與正式通關。錯題重測不計入正式成績。

## 資料來源
- 課堂講義：課程主題作為學習範圍，未逐頁核對講義，不宣稱直接引用特定頁碼。
- AI 輔助編寫：題庫、知識卡及解析，非官方考題。
- 使用者真實紀錄：由實際作答產生，儲存於目前瀏覽器。
- 教學模擬資料：實驗室範例與儀表板示範資料，與真實紀錄分開。

## 統計公式
| 指標 | 公式與用途 |
|---|---|
| 平均數 | 樣本 x̄=Σxᵢ/n；母體 μ=Σxᵢ/N |
| 中位數、眾數 | 排序中央值（偶數取中央兩值平均）；最高出現次數的值 |
| 全距 | 最大值−最小值 |
| 四分位數 | R-7：排序後位置 h=1+(n−1)p，線性插值；IQR=Q3−Q1 |
| 變異數 | s²=Σ(xᵢ−x̄)²/(n−1)；σ²=Σ(xᵢ−μ)²/N |
| 標準差 | s=√s²；σ=√σ² |
| 變異係數 | s/x̄×100% 或 σ/μ×100%；須確認比例尺度、非負且平均數大於零 |
| 相對次數 | f/n |
| 基本機率 | 等可能結果下 P(A)=有利結果數/全部結果數 |
| 條件機率 | P(A∣B)=P(A∩B)/P(B)，P(B)>0 |
| 相關係數 | r=Σ[(xᵢ−x̄)(yᵢ−ȳ)]/√[Σ(xᵢ−x̄)²Σ(yᵢ−ȳ)²]；相關不代表因果 |
| 整體正確率 | 累積答對數/累積答題數×100% |
| 平均答題時間 | 有效答題時間總和/有效計時題數 |

圖表：長條圖比較觀察值、單元正確率及時間；直方圖呈現等寬區間次數；盒鬚圖呈現 Q1、中位數、Q3、1.5 IQR 界限內鬚端及潛在離群值；折線圖呈現有時間順序的資料或成績；圓餅圖呈現答對答錯或錯題組成比例。

## GitHub Pages 發布
1. 登入 https://github.com/，建立新公開 repository，例如 `statquest`。
2. 在 repository 的 Code 頁面選 Add file → Upload files，上傳 index.html 和 README.md（置於根目錄）。Commit changes。
3. 開啟 Settings → Pages，Build and deployment 的 Source 選 Deploy from a branch。
4. Branch 選 main（或實際預設分支），資料夾選 /(root)，按 Save。
5. 等待部署，於 Settings → Pages 或 Actions 查看狀態，使用顯示的 Visit site 網址。通常格式為 https://你的帳號.github.io/statquest/，此為示例，並非已發布網址。
6. 使用手機及無痕視窗開啟，檢查 About 的函式庫狀態及以下清單。更新時重新上傳同名 index.html 並 commit。

## 測試結果與發布前清單
實際執行：Node.js 三段內嵌 JavaScript 語法檢查通過；50 題數量、5000 次隨機抽題與答案索引一致性測試通過；指定數據 2,4,6,8,10 的平均數6、中位數6、全距8、樣本變異數10、樣本標準差3.1622776602、母體變異數8、母體標準差2.8284271247 均通過；單筆樣本、零平均 CV、空白、連續逗號、非數字、Infinity、CRLF 測試通過。HTML 七個頁面且無重複 ID。

瀏覽器測試嘗試：Chromium 載入本機檔案回傳 ERR_BLOCKED_BY_ADMINISTRATOR，以下仍須人工驗證，未宣稱通過。
- [ ] 所有導覽、按鈕、翻卡、搜尋及主題切換
- [ ] 正式測驗計分、重複提交防護、80% 解鎖、最高分及成就
- [ ] 題庫每題答案與課堂講義人工核對（洗牌測試不等於內容審查）
- [ ] 實驗室輸入、切換母體/樣本、清除及重畫四種圖表
- [ ] 儀表板空資料、真實/模擬隔離、圖表數值及 CSV 匯出
- [ ] 錯題收錄、重測、掌握標記、重新整理後資料保存
- [ ] 清除資料確認與進度重置
- [ ] 手機、平板及桌面排版；Chart.js、MathJax 實際載入
- [ ] GitHub Pages 部署及公開網址測試

## 現場展示（約 5 分鐘）
1. 30 秒：首頁與設計動機。
2. 40 秒：知識庫搜尋 Variance、翻卡及樣本／母體公式。
3. 60 秒：正式闖關示範即時解析及成績圖。
4. 70 秒：實驗室輸入 2,4,6,8,10，切換母體與樣本，調整極端值。
5. 60 秒：儀表板查看真實紀錄，再切換明確標示的模擬紀錄，展示圖表與 CSV。
6. 40 秒：錯題複習、About、限制與未來改善。

## 限制
題庫有限，相關性無專屬測驗；學習門檻非正式教育評量。少量測驗或不同難度不可直接推論學習進步。LocalStorage 不跨裝置，清除瀏覽器資料會遺失紀錄。尚未完成真實瀏覽器及 CDN 驗證，也未部署公開網站。未來可擴充題庫、教師審閱、無障礙及跨裝置測試。
