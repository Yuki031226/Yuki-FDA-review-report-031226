 「智慧醫材審查指引與清單生成系統 (SmartMed Review 2.0)」 的深度技術規格書。本規格書保留了您原有的所有先進功能（如 20 位畫家風格、WOW 創新功能），並根據您提供的《醫療器材許可證核發與登錄及年度申報準則》PDF 內容，新增了核心的「送審清單智慧分類（Smart Submission Triage）」功能。
智慧醫材審查指引與清單生成系統 (SmartMed Review 2.0)
技術規格與設計文件 (Technical Specification)
版本： 2.0
文件性質： 系統架構與功能規格說明書
語系： 繁體中文 / 英文雙語設計
目標用戶： 醫療器材審查機關（如 TFDA, FDA）、醫材廠商法規事務 (RA) 專員、第三方驗證機構。
1. 系統願景與設計理念 (System Vision)
SmartMed Review 2.0 旨在將枯燥的醫療器材法規（如附件所示之核發與登錄準則）轉化為動態、智慧且具備視覺化能力的審查工作台。系統不僅能自動生成指引，更能直接針對廠商的「送審文件清單」進行智慧分類與校閱，大幅降低審查員在行政程序上的負擔，確保送審資料嚴格符合《醫療器材管理法》第 25 至 29 條之規定。
2. 核心架構與功能模組 (Core Modules)
2.1 基礎功能 (Legacy Features)
系統保留並優化 1.0 版之功能：
多模型切換： 支援 GPT-4o, Claude 3.5 Sonnet, Llama 3 等頂尖大型語言模型 (LLM)。
中英雙語切換： 全介面支援繁體中文與英文。
深淺主題模式： 針對長時間閱讀文件設計的低色溫黑暗模式。
20 位畫家藝術風格： 透過 Prompt Engineering，讓 AI 生成的指引文本具備特定大師的敘事風格（如達文西的精密、梵谷的感性、林布蘭的光影對比），用於提升指引的前言教育性與閱讀趣味性。
動態 Prompt 編輯器： 開放 System Prompt 給進階用戶，允許針對特定醫材類別（如骨科植入物、IVD 體外診斷試劑）微調 AI 邏輯。
2.2 創新功能 (WOW AI Features)
WOW 1: Mermaid 視覺化審查流程圖： AI 剖析法規層級，自動生成 Mermaid 代碼並渲染成流程圖，標示出 Class I/II/III 的審查路徑。
WOW 2: 國際法規智能對照： 將 TFDA 的《醫療器材分類分級管理辦法》自動對照至美國 FDA Product Code 或歐盟 MDR 分類。
WOW 3: 模擬退件風險評估： 根據指引內容，預測廠商最容易漏件的項目（例如：未附出產國許可製售證明 CFS、或委託製造合約未符準則第 25 條）。
3. 全新功能：送審清單智慧分類 (Smart Submission Triage)
這是本系統的核心更新，位於獨立的 「送審管理 (Submission Triage)」 分頁。
3.1 使用者輸入規格 (Input Specification)
系統提供雙軌輸入機制：
廠商送審清單 (Manufacturer's Submission List)：
支援上傳格式：.txt, .csv, .md, .json。
支援直接粘貼文本：例如廠商提供的 Excel 目錄或 PDF 掃描後的文字內容。
審查指引/法規依據 (Review Instructions)：
預設載入：本規格書隨附之《醫療器材許可證核發與登錄及年度申報準則》。
自定義輸入：使用者可上傳特定醫材（如：冠狀動脈支架、AI 輔助診斷軟體 SaMD）的專屬審查基準。
3.2 AI 智慧分類邏輯 (The Triage Engine)
系統將透過語義分析 (RAG + Zero-shot Classification)，將送審清單中的每一項目與法規要求進行比對，自動歸類為以下三類（以繁體中文呈現）：
A. 必要項目 (Required Items)
定義： 根據法規強制要求，若缺件則直接予以駁回或通知補正之項目。
對照準則實例：
準則第 3 條：醫療器材商名稱、地址。
準則第 6 條：第二等級以上醫材之附表二、附表三資料。
準則第 17 條：展延申請需附原許可證、CFS、授權書等。
準則第 25 條：委託製造之核准證明文件。
B. 非必要項目 (Not Required Items)
定義： 根據特定情境（如國內製造、單純外銷）可豁免或無需檢附之項目。
對照準則實例：
準則第 17 條：國內製造者免附 CFS 與國外原廠授權書。
準則第 5 條、第 6 條：專供外銷醫材得免核定標籤、說明書或包裝。
準則第 14 條：符合特定變更情形（如僅字體更改）得自行變更，不需申請核准。
C. 選用/建議項目 (Optional Items)
定義： 非強制，但有助於加速審查或符合優先審查條件之項目。
對照準則實例：
準則第 9 條：申請優先審查所需之佐證文件（如用於治療危及生命疾病之證明）。
準則第 12 條：安全監視或上市後研究計畫書（雖有時為強制，但在初步認定階段可視為加速審查的選用加分項）。
3.3 結果編輯與匯出 (Export Specification)
互動式編輯： 用戶可在系統界面上直接勾選、修改 AI 分類結果，手動調整分類歸屬。
多格式匯出： 分類完成後，可匯出為結構化的 .txt, .md, .csv, .json 檔案，方便併入公文或審查報告中。
4. 預設審查基準：基於《醫療器材許可證核發與登錄準則》
系統將內建以下邏輯作為分類引擎的 Base Knowledge（擷取自 PDF 附件）：
申請類型	必要項目 (Required)	非必要/豁免項目 (Not Required)
第一等級醫材 (準則第 5 條)	附表一文件、資料、規費。	得免核定成分、材料、結構、規格、標籤、說明書。
第二/三等級醫材 (準則第 6 條)	附表二及附表三資料。	專供外銷者得免核定成分、材料、規格等事項。
優先審查 (準則第 9 條)	臨床試驗驗證資料、緊急醫療需求證明。	無。
許可證展延 (準則第 17 條)	原許可證、QMS 證明文件。	國內製造者免附 CFS、免附授權書。
登錄制度 (準則第 20 條)	登錄系統之基本資料、滅菌狀態、QMS 情形。	經公告免取得製造許可之品項。
5. 技術規格明細 (Technical Details)
5.1 資料處理流程 (Data Pipeline)
Parsing 層： 使用 Pandas 處理 CSV/JSON，使用 LangChain 的 Document Loader 處理 Markdown 與 Text。
Comparison 層：
利用 Vector Database (ChromaDB) 儲存準則 PDF 的向量索引。
AI 接收廠商送審項目的 Embedding，在向量庫中檢索對應的法規條文。
Reasoning 層：
AI 判斷該項目屬於「必要」、「非必要」或「選用」。
輸出 JSON 格式結果，包含 [項目名稱]、[推薦分類]、[引用法規條號]、[推薦理由]。
5.2 畫家風格實作 (Painter Personas Implementation)
系統將預設 Prompt 包裝在風格容器中。例如選擇 「達文西 (Leonardo da Vinci)」：
"你是一位追求精密比例與人體解剖完美的審查員。在分析這份醫材指引時，請強調產品結構與生物力學的設計美學，並使用古典科學筆觸來描述審查標準。"
5.3 檔案匯出結構範例 (JSON Example)
code
JSON
{
  "submission_triage": {
    "required": [
      {"item": "ISO 13485 Certificate", "reference": "Article 17, Clause 4", "reason": "Mandatory QMS documentation for license extension."},
      {"item": "Power of Attorney", "reference": "Article 2, Clause 2", "reason": "Required for imported medical devices."}
    ],
    "not_required": [
      {"item": "Certificate of Free Sale (CFS)", "reason": "Exempted because the manufacturer is located domestically (Article 17)."}
    ],
    "optional": [
      {"item": "Fast-track Application Evidence", "reference": "Article 9", "reason": "Recommended for life-threatening condition treatments."}
    ]
  }
}
6. 使用者介面設計 (UI/UX Design)
6.1 分頁架構
Tab 1: 智慧指引生成 (Guidance Generator)
功能：PDF 上傳、畫家風格選擇、Markdown 生成。
WOW Features 展現區：Mermaid 圖表、風險預測、國際對照。
Tab 2: 送審清單智慧分類 (Submission Triage)
功能：廠商清單上傳區（左）、分類結果編輯區（中）、導出設定區（右）。
分類色塊：必要（紅色）、非必要（灰色）、選用（藍色）。
7. 結論
SmartMed Review 2.0 將法規文件從靜態的文字，進化為具備 「理解、比對、預測」 能力的智慧工具。透過新增的「送審清單智慧分類」功能，系統能根據《醫療器材許可證核發與登錄及年度申報準則》精準導航審查流程，確保每一份醫材申請都能在合規的前提下，以最高效率通過審查。
