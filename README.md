# Backend Modules Portfolio — 後端模組作品集

這是一份**可重複使用的企業級後端模組作品集入口**。各模組皆可獨立實驗、啟動或整合，聚焦於處理企業系統中常見的文件、安全、整合、設定、排程與高併發需求。

多數模組採用 **DDD、Clean Architecture 或 Hexagonal Architecture / Ports & Adapters**，並以 Java、Spring Boot、REST API、關聯式資料庫與容器化技術建置；重點不只在功能實作，也包含架構文件、維運手冊、測試指引與實際整合範例。

這些模組介於 SDK 與微服務之間，可根據導入者的需求動態調整。

## 作品集定位

本作品集展現以下工程能力：

- 建立可插拔、可替換與低耦合的模組化架構
- 將企業規則、驗證機制與框架技術維持清楚邊界
- 處理大量資料、非同步任務與分散式高併發情境
- 提供可配置、可維運且支援熱更新的企業功能
- 補足測試、API 文件、部署範例與維護文件
- 將資安、稽核、憑證與敏感資料防護納入系統設計

## 模組導覽

| 模組 | 模組名 | 核心定位 | 技術亮點 | 導覽分類 |
| --- | --- | --- | --- | --- |
| [pdf-module](https://github.com/nick54785478/pdf-module) | PDF 文件處理與簽章 | 提供企業級 PDF 產製、內容分析與安全防護能力，涵蓋文件產出、內容擷取及簽章保護等情境 | OpenPDF、Apache PDFBox、Eclipse BIRT；浮水印、AES 權限保護、PKCS#7 / PAdES 簽章、文字與圖片解析 | 文件與試算表處理 |
| [excel-module](https://github.com/nick54785478/excel-module) | Excel 匯入匯出與 BOM 處理 | 支援大量試算表資料匯入匯出，並處理製造業 BOM 等複雜資料情境 | FastExcel、Apache POI、JXLS；百萬級串流、平行分片、動態公式、規則檢核與錯誤回標 | 文件與試算表處理 |
| [customized-validation-module](https://github.com/nick54785478/customized-validation-module) | Excel 範本與資料驗證 | 將 Excel 範本及資料檢核規則外部化，支援批次資料驗證與精確錯誤定位 | 雙層範本防腐、SpEL 動態規則、REST／MinIO／S3／批次串流、精確錯誤儲存格回報 | 文件與試算表處理 |
| [kms-module](https://github.com/nick54785478/kms-module) | 金鑰管理與密碼學服務 | 集中管理企業金鑰與密碼學操作，支援多種加密、簽章及金鑰生命週期需求 | OpenBao、Google Tink、AES-GCM、數位簽章、HMAC、BYOK、金鑰輪換、多後端路由與防竄改稽核 | 資料保護與資安 |
| [dlp-module](https://github.com/nick54785478/dlp-module) | 敏感資料偵測與外洩防護 | 在地端辨識文件與內容中的敏感資訊，提供遮罩、阻斷與稽核能力 | 確定性規則、敏感詞典、EDM、文件掃描；ONNX NER 與 Ollama 本地 AI；遮罩、阻斷與零明文稽核 | 資料保護與資安 |
| [declarative-httpclient-module](https://github.com/nick54785478/declarative-httpclient-module) | 宣告式 HTTP 用戶端整合 | 統一外部 HTTP API 的呼叫方式與共通處理，降低服務整合時的重複程式碼 | RestClient、WebClient、Spring HTTP Interfaces；認證、動態 Header、重試、TraceId、日誌與統一錯誤策略 | 外部系統整合與可觀測性 |
| [outbound-api-recording-module](https://github.com/nick54785478/outbound-api-recording-module) | 外部 API 呼叫稽核與監控 | 記錄外部 API 呼叫結果、檢核業務回應，協助追蹤失敗與後續告警 | OpenFeign、AOP 攔截、業務回應檢核、JPA 稽核紀錄、非同步結案與告警 Hook | 外部系統整合與可觀測性 |
| [file-transmission-module](https://github.com/nick54785478/file-transmission-module) | 安全檔案傳輸 | 整合多種檔案傳輸協定，並處理任務可靠性、失敗補償與憑證保護 | FTP、FTPS、SFTP、同步／非同步任務、零落盤傳輸、2PC 暫存更名、Saga 補償與憑證加密 | 外部系統整合與可觀測性 |
| [setting-module](https://github.com/nick54785478/setting-module) | 動態設定與租戶管理 | 提供可由管理介面維護的功能設定、動態表單及多租戶個人化能力 | Angular＋PrimeNG 管理介面、功能設定、動態表單、租戶語系、多租戶隔離與個人化欄位 | 系統設定、語系與排程 |
| [locale-management-module](https://github.com/nick54785478/locale-management-module) | 多語系訊息管理 | 集中管理多語系訊息，支援 API 回應翻譯、快取及文案熱更新 | 動態語系、Caffeine／Redis 快取、全域例外與成功回應攔截、熱更新文案 | 系統設定、語系與排程 |
| [schedules-management-module](https://github.com/nick54785478/schedules-management-module) | 動態排程與批次監控 | 管理動態排程及批次執行狀態，支援叢集故障轉移與長任務追蹤 | Quartz JDBCJobStore、Cron／單次任務、分散式鎖、斷點續跑、執行歷程與引擎離線降級 | 系統設定、語系與排程 |
| [redis-mvp](https://github.com/nick54785478/redis-mvp) | Redis 高併發與秒殺範例 | 展示秒殺場景中的高併發防護、庫存控制及非同步資料落庫 | Lettuce、Redisson、Redis Stream；AOP 限流、分散式鎖、原子庫存遞減與非同步落庫 | 分散式效能與快取 |

## 共通設計主軸

### 架構與邊界

- 分層架構：Presentation、Application、Domain／Core、Infrastructure 與 Configuration
- 高內聚低耦合：透過 Port、Adapter、Strategy、Factory 與 ACL 隔離框架及外部系統
- 設定與規則外部化：透過資料庫、設定檔或管理介面控制易變內容
- 商業邏輯優先：盡量讓應用層與領域層不直接依賴中介軟體或持久化框架

### 可靠性與資安

- 長任務追蹤、逾時護欄、重試與補償機制
- 分散式鎖、限流、原子操作與並發防護
- 數位簽章、加密憑證、金鑰輪換、敏感資料遮罩與稽核紀錄
- 防 ReDoS、ZIP Bomb、大檔、憑證洩漏及錯誤資訊外洩等防禦措施

### 測試與可維護性

- 單元、整合、BDD／Gherkin、MockMvc、容器化與端對端情境測試
- Swagger／OpenAPI、Postman Collection 或專屬 API 操作手冊
- 架構設計、演算法、維運流程、升級指南與故障排查文件
- 可熱切換的技術實作，例如 HTTP 引擎、快取引擎、Excel 引擎與加密後端

## 建議閱讀順序

1. 從用途相近的模組開始：文件處理、外部整合、資安或設定管理。
2. 閱讀每個模組的 README，確認架構、快速啟動與核心 API。
3. 查看模組內的 `doc/design/` 了解架構取捨，再查看 `doc/test/` 或測試指引驗證實際情境。
4. 將本作品集視為可重複使用的參考實作，而非單一可部署的完整應用程式；各模組的資料庫、服務執行埠與前置元件可能彼此獨立。

## 技術範圍

- **語言與框架**：Java 17／21／22、Spring Boot、Spring MVC、Spring Data JPA、Angular、TypeScript
- **資料與快取**：MySQL、MSSQL、H2、Redis、Caffeine、Spring Data JPA
- **整合與通訊**：RestClient、WebClient、OpenFeign、HTTP Interfaces、FTP／FTPS／SFTP
- **文件與規則**：OpenPDF、Apache PDFBox、BIRT、FastExcel、Apache POI、JXLS、SpEL、EasyRules
- **資安與分散式**：OpenBao、Google Tink、ONNX、Ollama、Quartz、Redisson、Redis Stream
- **文件與品質**：OpenAPI／Swagger、JUnit、Mockito、MockMvc、Maven、Docker／Docker Compose

## 備註

各模組的實作版本、啟動方式與測試資料可能持續演進。優先以各模組 README 內的文件索引與 Quick Start 為最新操作參考。
