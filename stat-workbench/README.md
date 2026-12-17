# 生律統計｜BIORULE Stat Studio（Stat Workbench）

綜合三位統計專家對各統計軟體（SPSS、R、Python、SAS、Stata、JASP、jamovi、Excel 等）優缺點的整理，取長補短做成的單頁網頁統計工具。打開 `index.html` 即可使用，不需安裝。

- **線上版（claude.ai）**：https://claude.ai/artifact/5HPrXocezRwaF22DES2JJa
- **報告**：`docs/` 內為兩份整理文件（Markdown）

## 主要功能

| 類別 | 內容 |
|---|---|
| 資料 | 上傳 CSV／Excel（.xlsx/.xls）、可直接編輯儲存格、缺失值代碼、反向題、合併多個檔案、長寬資料轉換、範例資料按鈕 |
| 整理欄位與資料列 | 只依勾選欄位刪除有缺失值的列（其他欄位的缺失值保留）、刪除任意欄位、依分隔符號拆欄（例如 `1:DECEASED` → `1` 與 `DECEASED`）、自訂重新編碼、依一到兩個欄位排序。每一步都寫進分析紀錄並產生 R／Python 程式碼 |
| 資料健檢 | 載入或修改資料後自動檢查：數值欄位裡的文字、全形數字／千分位／單位、缺失值寫法與代碼（-99、999…）、超出合理範圍（依變數名稱與量表自動推測，可自訂）、單位不一致（公尺／公分）、Excel 錯誤值、不存在或格式不一的日期（含美式月/日/年）、被 Excel 轉成日期的代碼（如 ICD-O-3 8500/3）、重複編號、類別寫法不一（男／M／Male）、打錯字、空白欄與空白列。可定位到問題格並一鍵修正，修正會產生 R／Python 程式碼。`test-data/` 內有含 29 種錯誤的測試檔 |
| 方法顧問 | 研究問題可複選，每個問題各自選變數並列出建議方法，可一次依序執行；依載入的資料自動判斷哪些問題適用（例如沒有量表題項時停用信度／效度，偵測到存活欄位時出現「存活分析」），預設變數也依資料挑選 |
| 一鍵生統報告 | 上傳 cBioPortal 臨床資料或只輸入研究 ID，設定目標基因、分組變數與存活終點（皆依資料自動偵測、可修改）。自動下載同一研究的 copy number、mRNA、突變資料並以 Sample ID 合併，產出完整報告：病人篩選流程、交叉表與 χ²（含期望次數檢查、Monte Carlo）、SPSS 格式 t 檢定（Levene、兩列、Cohen's d／Hedges' g、Bonferroni）、ANOVA／Welch／Kruskal–Wallis＋Dunn、盒形圖（○ 離群、＊ 極端）、copy number 與 mRNA 迴歸、各分組 Kaplan–Meier（number at risk、設限標記、中位存活與 5 年存活率 95% CI、log-rank、HR）、兩兩 log-rank、Cox 迴歸（單變項／分組／校正年齡與分期；B、SE、Wald、Exp(B)、Omnibus、−2LL、C-index）、forest plot、Schoenfeld 比例風險檢查與時間分段 Cox、結論限制與 SPSS 重現步驟。以第二套獨立程式重算關鍵數字、逐一比對報告文字與表格、檢查每張圖的文字重疊。可下載 Word、PDF、可匯入 SPSS 的 Excel、圖檔（PNG／SVG）、Python 重現程式、SPSS 語法或全部打包 |
| 分析 | 描述統計、常態性、t 檢定（Welch／Student）、Mann–Whitney、Wilcoxon、ANOVA／Welch ANOVA、Kruskal–Wallis、ANCOVA（Type III）、重複測量 ANOVA（Greenhouse–Geisser）、線性混合模型（REML）、卡方／Yates／Fisher（2×2 表另附 RR、OR、風險差與 95% CI）、相關、複迴歸（VIF、Breusch–Pagan、Cook's D）、邏輯斯迴歸、Cronbach's α、CFA 與 McDonald's ω |
| 分析方法清單（依類別分組，共 53 種） | ① 描述、複選題分析、常態性檢定（Shapiro-Wilk、K-S Lilliefors）② 有母數：單一樣本 t、獨立 t、成對 t、單因子／雙因子／多因子 ANOVA（GLM，Type III）、ANCOVA、重複測量、MANOVA、Box's M ③ 無母數：Mann-Whitney U、Wilcoxon、符號檢定、Kruskal-Wallis（Dunn 事後比較）、Friedman、二項檢定、Cochran's Q、連檢定 ④ 類別：卡方獨立性、卡方適合度、Fisher 精確、McNemar、Cochran-Mantel-Haenszel（Breslow-Day）、層級對數線性模型 ⑤ 相關與迴歸：相關、相關矩陣（Pearson／Spearman／Kendall）、偏相關、線性、二元／多項／序位邏輯斯、Probit、Poisson／負二項、非線性迴歸、多重插補（MICE＋Rubin 合併）⑥ 存活：Kaplan-Meier（Log-rank、Breslow、Tarone-Ware）、Cox 迴歸（比例風險檢定）、生命表 ⑦ 診斷與一致性：ROC／AUC（DeLong）、敏感度／特異度／PPV／NPV、Cohen's／加權 Kappa、ICC（6 種）、Bland-Altman ⑧ 分類與集群：K-means、階層集群、區別分析 ⑨ 量表：信度、CFA、探索性因素分析／主成分（KMO、Bartlett、Varimax／Promax）⑩ 時間序列 ARIMA（精確最大概似、ACF／PACF、預測區間） |
| 連續變數切分 | 資料頁可依中位數、三／四分位數、自訂切點或存活資料的最佳切點（最大 log-rank χ²）產生新的分組變數 |
| 結果 | 自動檢查前提假設、效應量與信賴區間、白話解讀、APA 格式表格、同步產生 R／Python／SPSS 語法 |
| 圖表 | 17 種風格（SPSS、ggplot2、base R、Stata、SAS、Excel、matplotlib、seaborn、APA、Nature、Lancet、Okabe-Ito、Viridis 等）＋自訂風格；字型、字級、配色、座標軸範圍與刻度間距皆可調整，可匯出 SVG／PNG |
| 其他 | 檢定力與樣本數計算、統計教學說明、分析紀錄（可重現）、匯出 HTML 報告 |
| 介面 | 東京白瓷朱紅（日間）／暗室香檳金（深色）編輯部美學：頂部內建原生 WebGL 1.0 即時渲染 3D 基因螺旋舞台（支援滑鼠旋轉、波紋互動、解旋與收合），開場動畫同次分頁僅播一次（可手動重播）；日夜間主題以圓形擴散切換 |
| 我的 AI | 可連接自己的 ChatGPT（OpenAI）、Gemini、Grok（xAI）或任何 OpenAI 相容 HTTPS 端點（及本機 localhost Ollama）；金鑰預設僅存於本次分頁記憶體（可自行勾選記住），方法顧問預設僅傳欄位型態與類別數（不傳原始格值，可於設定中自行授權） |
| 團隊（僅 claude.ai） | 多人即時同步資料、顯示線上成員、共同編輯研究報告 |

## 注意

- 在 GitHub Pages 或下載的檔案中，AI 請按右上「連接我的 AI」貼上自己的 API 金鑰（ChatGPT Plus 等訂閱不能直接使用，要另外申請 API 金鑰；Gemini 在 Google AI Studio 有免費額度）。
- 在 claude.ai 內開啟時可直接使用 Claude；那裡不允許連到外部網站，所以 ChatGPT／Gemini／Grok 請用 GitHub Pages 版本。
- 團隊協作需要 claude.ai 的執行環境，在其他地方會自動隱藏；下載 CSV／Excel／PNG／SVG／報告在任何瀏覽器都能使用。
- 所有計算都在瀏覽器內完成，資料不會上傳。
- 一鍵生統報告從 cBioPortal 下載資料需要連外網路，請用 GitHub Pages 版本；在 claude.ai 內請改為上傳 cBioPortal 的基因資料檔（data_cna.txt 等）或使用已含基因欄位的資料。
- 可在 repo 設定開啟 GitHub Pages，網址為 `…/biostat-class/stat-workbench/`。

## 正確性驗證

所有分析方法都以範例資料和 SciPy、statsmodels、pingouin 的結果逐項比對；2026-12 新增的 41 種方法另以數百組隨機資料，與 SciPy、statsmodels、lifelines、pingouin、scikit-learn、factor_analyzer 逐項比對（t 檢定、Welch、Mann-Whitney、成對 t、Wilcoxon、ANOVA、Welch ANOVA、Kruskal-Wallis、Tukey HSD、Games-Howell、ANCOVA 調整後平均、卡方、Yates、RR／OR、相關、多元迴歸與 VIF、邏輯斯迴歸、Cronbach's α、重複測量 ANOVA（GG）、線性混合模型），數值一致。比對腳本在 `test-data/`。

存活分析以 TCGA BRCA PanCancer Atlas（980 位病人）與 LUAD／EGFR 實測：Kaplan–Meier 中位數與 95% CI、5 年存活率、log-rank（多組與兩兩）與 lifelines 一致；Cox 迴歸（Breslow）的 B、SE、−2LL 與 statsmodels PHReg 一致，C-index 與 lifelines 一致；Dunn 檢定與 scikit-posthocs 一致。
