# Backend Modules Portfolio — 我的企業級後端模組作品集入口

這裡是我的**企業級後端模組作品集總覽入口**，集中整理並導覽各個可重複使用的後端功能積木（模組）專案。

在開發企業系統時，許多功能（如報表產出、Excel 匯入匯出、資料加密、外部系統串接、定時排程等）幾乎每個專案都會用到。本作品集將這些常見需求整理成 **17 個可獨立運作、也能隨時整合進現有系統的標準化模組**，協助團隊減少重複造輪子、提升系統穩定度與資安防護。

> **給技術團隊的快速補充**：這些模組介於「函式庫（SDK）」與「獨立微服務」之間，可依導入規模彈性調整。多數模組採用 DDD、Clean Architecture 或 Hexagonal Architecture 設計，以 Java / Spring Boot 為核心建置，並附有架構設計文件、API 說明與測試指引。

---

## 這個作品集解決什麼問題？

本作品集展現以下系統設計與工程實踐能力：

- **像積木一樣即插即用**：每個模組皆獨立封裝、低耦合，可依專案需求自由挑選導入，也能隨時抽換底層工具而不影響主系統。
- **規則好調整、減少改程式**：將容易變動的業務規則、表單欄位、多國語言文案與排程設定抽離至後台或設定檔，支援即時更新。
- **扛得住大量資料與高流量**：針對百萬筆報表處理、大檔案傳輸與瞬間高流量（如搶購活動），內建效能優化與穩定性保護機制。
- **把資安與稽核做在系統裡**：涵蓋資料加密、金鑰管理、敏感個資防外洩、數位簽章與完整操作紀錄，符合企業稽核需求。
- **好交接、好維護**：不只寫出能動的功能，也補足架構說明、維運手冊、API 文件與自動化測試，降低後續接手門檻。

---

## 模組導覽

以下將 17 個模組依**企業常見業務場景**分為五大類，點擊模組連結即可查看各專案的詳細說明與程式碼：

### 1. 文件與試算表處理
> 處理企業日常最頻繁的報表產出、合約防偽與大量 Excel 資料匯入匯出。

| 模組名稱 | 解決什麼問題（白話說明） | 常見應用場景 | 技術亮點（技術參考） |
| --- | --- | --- | --- |
| **PDF 範本處理模組**<br>[pdf-module](https://github.com/nick54785478/pdf-module) | 自動產出企業 PDF 文件，並提供內容擷取、加浮水印、加密保護與數位簽章防偽能力。 | 電子合約防竄改、薪資單／帳單加密寄送、報表自動套版產出、PDF 文字與圖片解析 | OpenPDF、Apache PDFBox、Eclipse BIRT、浮水印、AES 權限保護、PKCS#7 / PAdES 簽章 |
| **Excel 範本處理模組**<br>[excel-module](https://github.com/nick54785478/excel-module) | 高速處理超大量 Excel 資料的匯入與匯出，支援公式計算、規則檢查與錯誤標記，特別針對製造業料表（BOM）設計。 | 百萬筆營運報表匯出、製造業多階層 BOM 料表匯入、錯誤資料自動標紅回報 | FastExcel、Apache POI、JXLS、百萬級串流、平行分片、動態公式與錯誤回標 |
| **Excel 範本客製驗證模組**<br>[customized-validation-module](https://github.com/nick54785478/customized-validation-module) | 將 Excel 格式與資料檢查規則外部化，不用改程式碼就能套用新範本；資料有誤時能精準指出「哪一格填錯」。 | 各部門／客戶自訂匯入格式、批次上傳防呆檢查、精確回報錯誤儲存格位置 | 雙層範本防腐、SpEL 動態規則、REST／MinIO／S3／批次串流、精確儲存格錯誤回報 |

### 2. 資料保護與資安
> 保護企業敏感機密與客戶個資，降低資料外洩與竄改風險。

| 模組名稱 | 解決什麼問題（白話說明） | 常見應用場景 | 技術亮點（技術參考） |
| --- | --- | --- | --- |
| **金鑰管理與密碼學服務**<br>[kms-module](https://github.com/nick54785478/kms-module) | 企業的「數位保險箱」，集中管理資料加密金鑰，支援定期更換金鑰、數位簽章與防竄改稽核紀錄。 | 敏感欄位加密、法規要求的定期金鑰輪換、客戶自帶金鑰（BYOK）、稽核追蹤 | OpenBao、Google Tink、AES-GCM、數位簽章、HMAC、BYOK、金鑰輪換、多後端路由 |
| **資料外洩防護模組**<br>[dlp-module](https://github.com/nick54785478/dlp-module) | 企業的「資料安檢門」，完全在公司內部掃描文件與文字，自動抓出個資或機密並進行遮罩或阻斷，資料不上雲端。 | 偵測身分證／信用卡／機密詞彙、外寄或上傳前自動打碼攔截、不留明文的合規稽核 | 確定性規則、敏感詞典、EDM、文件掃描、ONNX NER、Ollama 本地 AI、零明文稽核 |

### 3. 系統整合、訊息通訊與檔案服務
> 讓系統間的非同步事件傳遞、跨雲檔案存取與傳輸，以及與外部廠商、銀行或第三方服務的對接更穩定、好追蹤、不怕漏資料。

| 模組名稱 | 解決什麼問題（白話說明） | 常見應用場景 | 技術亮點（技術參考） |
| --- | --- | --- | --- |
| **AMQP 1.0 訊息通訊模組**<br>[amqp-module](https://github.com/nick54785478/amqp-module) | 微服務間的「跨平台訊息總機」，讓不同系統透過非同步事件溝通且不被單一廠商綁定（免改程式即可切換 RabbitMQ、ActiveMQ Artemis 或 Azure Service Bus），並確保訊息不遺失、緊急補償優先處理、異常自動重試或隔離。 | 微服務事件驅動整合（EDA）、跨系統交易與失敗自動補償（如轉帳 SAGA 退款）、多雲／多環境切換不同訊息佇列服務 | Spring Boot 4.2、AMQP 1.0（Qpid ProtonJ2）、跨 Broker 免改碼切換、`AFTER_COMMIT` 防幽靈事件、Priority 0–9 優先級、退避重試與原生 DLQ、SAGA 範例 |
| **事件驅動郵件服務模組**<br>[mail-service](https://github.com/nick54785478/mail-service) | 企業的「智慧郵件總控中心」，將驗證碼急件、一般通知與行銷電子報分道處理（急件永遠優先插隊），確保不漏信、不重複轟炸，並具備各系統配額控管、防收件人洗爆與異常一鍵停權機制。 | 登入驗證碼急件寄送、訂單／帳單交易通知、數萬封電子報批次削峰發送、多系統共用寄信中心與配額治理 | Apache Kafka（KRaft）、Transactional Outbox + MySQL `SKIP LOCKED` 優先級插隊、Redis Lua 雙維度限流、消費端 `INSERT IGNORE` 冪等、API Key 與 Kill Switch 治理、DLT 告警 |
| **外部 API 標準化模組**<br>[declarative-httpclient-module](https://github.com/nick54785478/declarative-httpclient-module) | 統一系統呼叫外部服務（如金流、物流）的方式，自動處理身分驗證、失敗重試、日誌紀錄與錯誤追蹤。 | 串接多間外部合作夥伴 API、網路瞬斷自動重試、跨系統快速查錯 | RestClient、WebClient、Spring HTTP Interfaces、動態 Header、重試、TraceId |
| **外部 API 呼叫稽核與監控模組**<br>[outbound-api-recording-module](https://github.com/nick54785478/outbound-api-recording-module) | 系統對外連線的「黑盒子紀錄器」，自動記錄每次呼叫結果並檢查回應內容，發生異常時即時發送告警。 | 跨系統對帳與責任釐清、外部服務異常即時通知、追蹤失敗交易的後續處理狀態 | OpenFeign、AOP 攔截、業務回應檢核、JPA 稽核紀錄、非同步結案與告警 Hook |
| **安全檔案傳輸模組**<br>[file-transmission-module](https://github.com/nick54785478/file-transmission-module) | 安全且可靠地在公司與外部系統間傳送檔案，避免傳到一半檔案毀損、支援失敗自動補救，且連線帳密全程加密。 | 銀行／供應商每日批次對帳檔交換、大檔案安全傳輸、中斷自動補償 | FTP／FTPS／SFTP、同步／非同步任務、零落盤傳輸、2PC 暫存更名、Saga 補償、憑證加密 |
| **通用 S3 物件儲存模組**<br>[s3-module](https://github.com/nick54785478/s3-module) | 企業的「跨雲檔案中心」，免改程式即可切換 RustFS、MinIO、AWS S3 等儲存空間；支援前端直傳不卡後端、雙桶隔離避免棄單污染正式空間，以及超大檔案分段上傳合併，並內建防越權與異常對帳補償。 | 網頁／App 圖片附件直傳、公開表單附件隔離防垃圾檔、百 MB～TB 級影音或備份檔分段上傳、地端與雲端物件儲存自由切換 | Spring Boot 4.2、AWS SDK v2、RustFS／MinIO／AWS S3 一鍵切換、Hexagonal + CQRS + TCC / Saga、Presigned URL、兩段式雙桶搬遷、Multipart 分段上傳 |

### 4. 系統設定、多語系與排程
> 讓系統具備高度彈性，維運與營運人員無需頻繁依賴工程師改程式。

| 模組名稱 | 解決什麼問題（白話說明） | 常見應用場景 | 技術亮點（技術參考） |
| --- | --- | --- | --- |
| **動態配置模組**<br>[setting-module](https://github.com/nick54785478/setting-module) | 提供視覺化管理後台，可直接在畫面上調整功能開關、自訂表單欄位，並支援不同客戶（多租戶）擁有各自設定。 | SaaS 平台依不同客戶客製欄位與功能、營運人員免寫程式動態調整表單 | Angular＋PrimeNG 管理介面、功能設定、動態表單、租戶語系、多租戶隔離與個人化欄位 |
| **多語系管理模組**<br>[locale-management-module](https://github.com/nick54785478/locale-management-module) | 集中管理系統的多國語言文字與提示訊息，修改文案後可「即時生效」，不需重新啟動系統。 | 跨國系統切換多國語言、隨時修正系統提示字眼與錯誤訊息 | 動態語系、Caffeine／Redis 快取、全域例外與成功回應攔截、熱更新文案 |
| **排程管理模組**<br>[schedulers-management-module](https://github.com/nick54785478/schedules-management-module) | 企業的「自動化排程與監控台」，管理定時任務並追蹤執行進度，即使主機故障也能自動接手並從斷點繼續跑。 | 每日定時結帳／寄報表、長時批次任務追蹤、多台主機容錯接手 | Quartz JDBCJobStore、Cron／單次任務、分散式鎖、斷點續跑、執行歷程與離線降級 |

### 5. 高流量、分散式發號與效能處理
> 確保系統在瞬間湧入大量使用者、大批次請求或高併發搶號時，依然穩定流暢、零重號且不壓垮自家或外部服務。

| 模組名稱 | 解決什麼問題（白話說明） | 常見應用場景 | 技術亮點（技術參考） |
| --- | --- | --- | --- |
| **分散式取號與多租戶序號模組**<br>[id-generating-module](https://github.com/nick54785478/id-generating-module) | 企業的「統一發號中台」，解決高併發搶號時的重號、死鎖與跨客戶串號問題；支援一鍵切換資料庫強一致或 Redis 極速模式，甚至在同一系統中讓「發票嚴格連號、訂單高併發發號」混合共存，且主機故障時可自動切換不中斷。 | 法規嚴格連號（發票／會計憑證）、電商高併發訂單號、SaaS 多租戶獨立起編（不外洩租戶代號）、微服務全域唯一主鍵與 8D 問題單編號 | Spring Boot 4.2、Snowflake 64-bit（Redis 動態租約＋失效熔斷）、MySQL 防死鎖行鎖、Redis Sentinel + Lua 原子計數、`IDGEN_MODE` 混合路由（DB／Redis／Hybrid）、`X-Tenant-Id` 隔離 |
| **分散式流量調節模組**<br>[token-bucket-module](https://github.com/nick54785478/token-bucket-module) | 系統的「流量調節器」，像銀行抽號碼牌一樣控制處理速度：對內防止瞬間流量壓垮系統、對外控制呼叫外部 API 的速率避免打爆廠商；超量時可排隊不漏單，並支援免重啟即時調速。 | 突發流量限流保護、大批次呼叫有限流規則的外部 API（先收單再平穩送出）、多台主機同步調速與異常自癒 | Token Bucket、Pull 消費模式、`@FlowControl` AOP、Quartz 動態排程同步、MSSQL 行級鎖與 CAS 補水、JDBC Batch 削峰、死信隔離 |
| **Redis應用最小化範例**<br>[redis-mvp](https://github.com/nick54785478/redis-mvp) | 展示電商搶購等高流量情境的防護設計，避免系統被瞬間流量塞爆，確保庫存絕不超賣並平順完成資料寫入。 | 限量商品秒殺搶購、活動領券流量管制、高流量下確保扣庫存精準無誤 | Lettuce、Redisson、Redis Stream、AOP 限流、分散式鎖、原子庫存遞減與非同步落庫 |

---

## 共通設計原則

所有模組皆遵循一致的工程標準，兼顧**商業彈性**與**長期維護品質**：

- **清晰的架構邊界（好擴充、好替換）**
  將商業邏輯與底層技術分開管理（分層架構、Port / Adapter 與 Strategy 模式）。未來若想更換資料庫、快取或底層套件（如 Excel 引擎、HTTP 用戶端、加密後端），都能平滑切換而不必重寫核心邏輯。
- **企業級可靠性與資安防禦（穩運作、防外洩）**
  內建長任務逾時保護、自動重試、失敗補償、分散式鎖與流量限制；並針對常見資安風險（如惡意超大檔、壓縮炸彈、憑證外洩、錯誤訊息暴露敏感細節等）設計防護機制。
- **完整的測試與文件（好上手、好交接）**
  各模組搭配單元測試、整合測試、情境測試（BDD）與容器化測試，並提供 Swagger / OpenAPI 介面文件、架構取捨說明與故障排查手冊。

---

## 建議閱讀方式

- **如果您是非技術背景（主管、PM、客戶、人資）**：
  建議直接瀏覽上方的 **[模組導覽](#模組導覽)**，透過「解決什麼問題」與「常見應用場景」快速了解各作品的實際價值。
- **如果您是技術背景（工程師、架構師）**：
  1. 從與您需求相近的分類挑選模組，點進該模組的 `README` 查看架構圖、快速啟動與核心 API。
  2. 查看模組內的 `doc/design/` 了解設計取捨，並參考 `doc/test/` 驗證實際測試情境。
  3. 請將本作品集視為「可重複使用的參考實作」而非單一完整應用程式，各模組的資料庫、執行埠與前置元件皆可獨立運作。

---

## 技術棧總覽（技術人員參考）

- **語言與框架**：Java 17／21／22、Spring Boot、Spring MVC、Spring Data JPA、Angular、TypeScript
- **資料、儲存與快取**：MySQL、MSSQL、H2、Redis（含 Sentinel）、Caffeine、Spring Data JPA、AWS S3／MinIO／RustFS（AWS SDK v2）
- **整合與通訊**：RestClient、WebClient、OpenFeign、HTTP Interfaces、AMQP 1.0（RabbitMQ 4.x／ActiveMQ Artemis／Qpid ProtonJ2）、Apache Kafka（KRaft）、FTP／FTPS／SFTP
- **文件與規則**：OpenPDF、Apache PDFBox、BIRT、FastExcel、Apache POI、JXLS、SpEL、EasyRules、Thymeleaf
- **資安與分散式**：OpenBao、Google Tink、ONNX、Ollama、Quartz、Redisson、Redis Stream、Transactional Outbox、Snowflake 雪花演算法
- **文件與品質**：OpenAPI／Swagger、JUnit、Mockito、MockMvc、Maven、Docker／Docker Compose

---

## 備註

各模組的實作版本、啟動方式與測試資料可能持續演進，實際操作請優先以各模組 `README` 內的文件索引與 Quick Start 為準。
