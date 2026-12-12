# JoviMap Muse 接手驗收報告

- **日期**：2026-12-12（美東時間）
- **驗收者**：Muse（正式身分）
- **驗收範圍**：正式環境唯讀驗收（GET only）；不提交新影片、不觸發分析、不呼叫 Google Places、不建立排程、不修改 GitHub 程式碼、Cloudflare 或憑證
- **部署版本**：`jonesandjay123/jovi-food-atlas` main commit `1ced87b`（本地已 `git pull` 核對，HEAD 一致，工作樹乾淨）
- **依據文件**：`docs/MUSE-SOP.md`、`docs/AGENT-API.md`、`docs/MUSE-REHEARSAL.md`、`docs/HANDOFF-NEXT-SESSION.md`（2026-12-12 最新交接），以及 repo `AGENTS.md` 的授權紀錄
- **驗收方法**：`User-Agent: JoviMap-agent-muse/1.0`，`Accept: application/json`，不帶 Origin、Cookie，不跟隨 redirect，10 秒逾時，不重試。憑證由 Secure Vault 以 `custom_header:CF-Access-Client-Secret` 注入（連接器 `custom.jovimap`，Client ID `ee0756c88323f03a52000cb97e3d648e.access` 為非秘密值）。本報告不含憑證、Secret、Cookie 值或完整認證 headers。實測程式：`~/workspace/custom-connectors/custom.jovimap/bin/agent_accept.py`（依既有 `agent_probe.py`／`agent_videos.py` 的同一規則撰寫）。原始回應證據：`~/workspace/jovimap/acceptance-2026-12-12/01-ping.json` 至 `05-task-boundary-7hyMIR_ICp8.json`。

## A. 正式 API 實測結果

### A.1 身分確認：GET /api/agent/ping

- 發送時間：2026-12-12T22:20:33Z
- HTTP 狀態：**200**
- 回應：`{"ok": true, "service": "jovimap", "agent": "muse", "authenticated": true}`
- 判定：**通過**。身分正確辨識為 `muse`，符合 SOP §1 的開場檢查（200、ok 與 authenticated 皆 true、service 為 jovimap、agent 為 muse）。無 `cf-access-aud` header，符合成功穿越 Worker 的特徵。

### A.2 任務列表與額度：GET /api/agent/tasks?limit=50

- 發送時間：2026-12-12T22:20:36Z
- HTTP 狀態：**200**
- 任務數：**1 筆**（`page.has_more: false`，無需翻頁）

| 欄位 | 值 |
|---|---|
| task id | `7e09a68e-0878-4172-ac6f-8edbb0e9d191` |
| video_id | `cjrHF6NSgzA` |
| source_url | `https://www.youtube.com/watch?v=cjrHF6NSgzA` |
| status | `succeeded`，`error: null` |
| created_at | 1796868436（2026-12-10 02:07:16 UTC／2026-12-09 21:07:16 EST） |
| started_at | 1796868478（02:07:58 UTC） |
| updated_at | 1796868483（02:08:03 UTC，建任務後 47 秒完成） |
| 影片標題 | 下班直衝香港✈️兩天爆吃15間香港美食🇭🇰 在地人內行行程跟觀光客果然不一樣！！！！飛香港看這篇！！！ |
| 頻道 | 韓勾ㄟ金針菇 찐쩐꾸 |
| published_at | 2026-01-25T11:30:35Z |
| duration_seconds | 1055（17 分 35 秒） |
| mention_count | 5 |

- 上限（`limits`，全站共用）：`max_videos_per_request: 3`、`daily_analysis_limit: 1`、`max_concurrent_analyses: 1`、`queue_capacity: 20`、`max_duration_seconds: 3600`、`quota_window_seconds: 86400`
- 額度與佇列現況（`usage`，全站共用）：`pending: 0`、`running: 0`、`analyses_in_window: 0`、`analyses_remaining: 1`
- 判定：**通過**。列表只含 Muse 提交過的影片；無未結案任務，今日額度完整可用。注意額度為滾動 24 小時，紐約午夜不歸零；12/10 的分析已不在窗口內。

### A.3 提交收據：GET /api/agent/submissions?limit=50

- 發送時間：2026-12-12T22:20:37Z
- HTTP 狀態：**200**
- 收據數：**1 份**（`page.has_more: false`）

| 欄位 | 值 |
|---|---|
| request_id | `5a785755-314f-4518-af02-34857825d6ef` |
| created_at | 1796868829（2026-12-10 02:13:49 UTC／2026-12-09 21:13:49 EST） |
| items[0] | position 0，video_id `cjrHF6NSgzA`，task_id `7e09a68e-0878-4172-ac6f-8edbb0e9d191`，outcome `existing` |

- 判定：**通過**。收據與 2026-12-10 的原始提交紀錄逐字相符（同一 request_id、同一 task_id、outcome `existing`）。在沒有先前對話記憶的情況下，僅憑 GET 就找回提交收據與任務，跨 session 恢復工作驗證通過。時間軸亦一致：任務建於 02:07:16 UTC、Muse 的收據記於 02:13:49 UTC，`existing` 表示影片在 Muse 提交前已存在且已分析完成，而非新建。

### A.4 單筆任務與分析結果：GET /api/agent/tasks/7e09a68e-0878-4172-ac6f-8edbb0e9d191

- 發送時間：2026-12-12T22:20:50Z
- HTTP 狀態：**200**
- `status: succeeded`，`error: null`；`review_status: unreviewed_model_output`，`cache_hit: false`，`mention_count: 5`
- 候選（`analysis.mentions`，依原始索引順序；全部為模型原始輸出，未經人工核實）：

| # | 店名 | 類別 | 區域線索 | 關係 | confidence | 模型原始 start–end（秒） | timecodes 狀態 |
|---|---|---|---|---|---|---|---|
| 1 | 皇家太平洋酒店 | 飯店 | 香港 | visited | 0.9 | 39–49 | unreliable |
| 2 | SoftThunder | 烘焙坊 | 堅尼地城 | ate | 0.9 | 196–235 | unreliable |
| 3 | 龍點心 | 港式飲茶 | — | ate | 0.9 | 1150–1280 | out_of_range |
| 4 | 明華餅家 | 傳統餅家 | — | purchased | 0.9 | 1320–1430 | out_of_range |
| 5 | 橋底辣蟹 | 海鮮餐館 | — | ate | 0.9 | 1490–1580 | out_of_range |

- `timecodes` 全部 `start_seconds: null`，**可跳轉時間碼為 0 個**。其中第 3–5 筆的模型原始秒數（1150、1320、1490）已超過片長 1055 秒，防護正確標示為 `out_of_range`，未提供錯誤跳轉；第 1–2 筆標示為 `unreliable`，同樣不可使用。依 SOP §5 與 AGENT-API §3.2，`mentions` 的原始秒數一律不得用來拼跳轉連結。
- 背景招牌（`relationship: background_only`）：**0 筆**。5 筆皆為主要候選。
- 判定：**通過，但有重要限制**。結果可讀、狀態正確、時間碼防護如設計運作；但這是 v1 格式的舊分析（見 HANDOFF 0c 節），時間碼全部不可用，早報不得附任何跳轉連結。

### A.5 邊界對照：GET /api/agent/tasks/7hyMIR_ICp8

- 發送時間：2026-12-12T22:20:50Z
- HTTP 狀態：**404**，`{"error": "not_found"}`
- 說明：以 owner 影片的 video_id 作為 task id 查詢，得到 404。此為負向對照，無法區分「不存在」與「非本人任務」兩種原因；由於 Agent API 不提供查詢他人任務的途徑，本次無法取得 owner 任務的真實 UUID 來做決定性的外人任務隔離測試。正面證據是 A.2 的任務列表僅含 Muse 自己的提交，與範圍設計一致。

### A.6 判定總表

| 驗收項 | 結果 |
|---|---|
| 身分正確辨識為 muse | ✅ 通過（ping 200，agent: muse，authenticated: true） |
| 取得目前分析額度與佇列狀態 | ✅ 通過（remaining 1，pending 0，running 0，in_window 0；上限如 A.2） |
| 找回之前提交過的影片與收據 | ✅ 通過（收據 request_id 與 12/10 原始紀錄一致） |
| 讀取已完成的分析結果 | ✅ 通過（任務 succeeded，5 候選全文可讀） |
| 正確判斷哪些時間碼可以跳轉 | ✅ 通過（0 個可用；防護正確擋下超出片長與不可靠的時間碼） |
| 沒有先前對話記憶的情況下恢復工作 | ✅ 通過（僅憑 GET 找回收據與任務；另見 A.3） |

## B. 模擬早報（依 SOP §4–§5，用目前可讀的既有分析結果產出）

> **模擬報告，非昨晚新分析**。昨晚無新提交；以下使用 2026-12-10 唯一可讀的既有分析（任務 `7e09a68e`，影片 `cjrHF6NSgzA`）。依 SOP §4，不宣稱既有任務是昨晚新分析。所有候選皆為**模型候選，未核實，未自動上圖**。

### 影片

- **下班直衝香港✈️兩天爆吃15間香港美食🇭🇰 在地人內行行程跟觀光客果然不一樣！！！！飛香港看這篇！！！**
- 頻道：韓勾ㄟ金針菇 찐쩐꾸｜發布：2026-01-25｜片長：17 分 35 秒
- 連結：https://www.youtube.com/watch?v=cjrHF6NSgzA
- 任務：`7e09a68e-0878-4172-ac6f-8edbb0e9d191`，狀態 `succeeded`，審核狀態 `unreviewed_model_output`

### 值得注意的店家（5 間，全部 confidence 0.9，模型自評，未校準）

1. **橋底辣蟹**（海鮮餐館）— 品嚐避風塘炒蟹。影片主打的招牌菜之一。
2. **龍點心**（港式飲茶）— 品嚐新潮港式點心。
3. **明華餅家**（傳統餅家）— 購買香蕉餅與年糕等傳統糕點，伴手禮取向。
4. **SoftThunder**（烘焙坊，堅尼地城）— 購買並品嚐蛋撻；5 間中唯一有區域線索（堅尼地城）的一間。
5. **皇家太平洋酒店**（飯店，香港）— 影片開頭住宿的飯店，非餐飲，列為行程參考而非餐廳。

### 推薦原因

- 本次提交並非策展挑片，而是 2026-12-10 Jones 授權的單支餵片驗證（驗證提交端點），影片由 Jones 指定。**原推薦理由未保留**（收據不含 reason；依 SOP §4 如實註明）。
- 影片本身是兩天 15 間的香港行程總覽，覆蓋飲茶、餅家、海鮮、烘焙，適合作為 12/19–12/20 香港行的店家靈感來源。

### 可用的影片時間碼

- **無。本片 0 個可跳轉時間碼。** 5 筆 timecodes 皆為 `unreliable`（2 筆）或 `out_of_range`（3 筆），`start_seconds` 全為 null。模型原始秒數有 3 筆超過片長，不可拼成 `&t=` 連結。早報只給影片連結，不附分段跳轉。

### 需要人工確認的資訊

- 5 個店名是否正確、是否仍在營業、正確地址與分店（模型未提供任何地址）。
- 影片發布於 2026-01-25，距今約 10.5 個月，店家資訊可能已過時，出發前需再確認。
- 皇家太平洋酒店是住宿，不是餐廳；不要把它當成美食候選。
- `review_status` 仍為 `unreviewed_model_output`；Jones 尚未在網站上審核其中任何一筆。
- SoftThunder、龍點心、明華餅家、橋底辣蟹四間皆無區域線索，需對照影片內容或另行查詢才能定位。

### 統計

- 新建 0／沿用 1／略過 0；主要候選 5／背景 0；剩餘額度 `analyses_remaining: 1`，`pending: 0`，`running: 0`
- 下次追蹤：目前無 pending 或 running 任務；下次提交前重讀 `GET /api/agent/tasks` 確認額度。

---

## C. 自主策展與排程能力評估

狀態分三級：**已驗證**（已有實際證據）、**理論可行**（工具與流程上做得到，尚未在正式環境跑過完整閉環）、**目前無法**（設計上不支援或明確禁止，需另行授權或開發）。

### C.1 能否自主搜尋及篩選 YouTube 影片？

- **已驗證（部分）**。2026-12-10 夜間自主策展實驗：以 web search 找到 14 支香港／廣州／廈門／台北／順德影片，四輪去重、無重複提交，產出 Google Sheet。搜尋與初步篩選能力已有實績。
- **限制**：沒有 YouTube Data API 連接器。發布日期、片長、頻道等 metadata 來自搜尋結果，有時是估算或標示「未知」（12/10 實驗中多個欄位未知）。SOP §2 的處理方式是「不確定必要條件就略過」，代價是保守漏片。正式策展前，片長上限（3600 秒）與公開狀態的查核只能靠搜尋結果佐證，無法像 Executor 的 metadata 呼叫那樣精確。

### C.2 如何挑選高品質、近期且值得分析的影片？

- **理論可行**，依 SOP §2 執行下列準則：
  1. 城市優先：初期香港、廣州；後續廈門、台北（由 Jones 決定順序）。
  2. 發布日期：近一至兩年內為主（JoviMap 既定方針）；越新越優先。
  3. 內容：多店探訪行程為佳，須有街道、街區或分店線索；單店業配式影片不優先。
  4. 排除已揭露業配：檢查片源的廣告揭露、說明與贊助標記；但 SOP 已明言不能保證沒有隱性贊助，「未見揭露」不得寫成「確定非業配」。
  5. 硬性條件：公開影片、片長 ≤ `limits.max_duration_seconds`（目前 3600 秒）。
  6. 去重：先去除本輪與歷史相同 video_id（查 tasks＋submissions）。
- **限制**：「品質」判斷（頻道可信度、內容密度、是否值得花每日唯一 1 個分析額度）目前是啟發式，未經校準；沒有觀看數、按讚數等可靠信號來源。初期建議每輪只送 1 支（SOP 試行上限），由 Jones 驗收口味後再調整。

### C.3 是否具備跨 session 的持久記憶與排程能力？

- **已驗證（記憶與排程本身）**：排程機制（cron）已有多個在跑（台灣行每日情報、Energy Radar／Deep Dive 等）；工作區檔案與 MEMORY.md 提供跨 session 持久儲存；本次 A.3 證明伺服器端收據可作為跨 session 的真相來源，不依賴對話記憶。
- **未驗證（關鍵缺口）**：排程中的無人值守執行能否取用 Secure Vault 的 `custom.jovimap` 憑證。本次本機演練明確指出「正式 Muse 的 Vault、連線、排程、跨夜持久儲存不在本次本機驗收範圍」。在夜間排程正式啟用前，必須先做一次受控測試（見 E.1）。若排程執行無法取用 Vault，整個夜間提交環節無法成立。
- SOP 要求每輪保存 request_id、原始 JSON、時間與狀態（不存 headers），且「不能保存跨次狀態時不要執行無人值守提交」。保存位置建議：工作區 `~/workspace/jovimap/` 下的每輪紀錄檔，收據以伺服器端為準、本地紀錄為輔。

### C.4 如何避免重複提交及浪費分析額度？

- **已驗證的機制**：
  - 伺服器去重：一支影片永遠只有一筆任務；重送回 `existing`，不產生新分析（2026-12-10 實測）。
  - 提交前查 usage：`pending`／`running` 大於 0、`analyses_remaining` 為 0 時停送（SOP §2）；額度在 Mac 領件時保留，pending=1、remaining=1 也要停。
  - 冪等重送：同一 request_id＋相同內容重送回 `replayed: true`，保留第一次的 outcome 與 task ID（本機演練已驗；正式身分尚未驗）。
- **理論可行（流程，尚未在正式排程跑過）**：每輪先讀 `tasks?limit=50` 與 `submissions?limit=50` 去重；每輪最多 1 支，取 Jones 核准量、remaining、`max_videos_per_request` 的最小值；提交後保存收據，同一排程時段重啟先找原紀錄，有 task ID 就直接查進度。
- **目前無法完全避免的浪費**：提交前無法查某支 video_id 是否已存在（tasks 列表只含本人提交；見 D.1），重送已存在影片雖不耗分析額度，但會佔用一輪提交機會並產生多餘收據；Gemini 503 導致的 `gemini_failed` 會佔用當天額度且不能重跑（見 D.4）。

### C.5 夜間排程與早晨報告的建議安排

- **建議（待 Jones 定奪；SOP：上線、正式選片範圍與排程時間由 Jones 決定）**：
  - 夜間一輪（例如 02:00 美東）：先查上一輪收據與任務狀態 → 查 usage 與額度 → 選片去重 → 提交最多 1 支 → 保存收據。Mac 每 5 分鐘領件，分析本身約 1 分鐘內完成，02:00 提交可在早晨前完成。
  - 早晨一輪（例如 08:00–09:00 美東）：只用 GET，讀收據＋任務狀態，按 SOP §5 產出早報（本報告 B 節即為格式範例）。
  - 每日上限 1，故每天最多 1 支新片；額度為滾動 24 小時，提交間隔以前次分析入帳時間為準，不是午夜歸零。
  - 夜間與早晨分為兩個排程（SOP §4 建議），早晨排程不得 POST。
- **尚未決定**：具體時間、早報目的地（見 D.5）、獲准片源清單（見 D.6）。

### C.6 現有 SOP 或 API 有哪些缺口，會妨礙獨立執行？

見 D 節。最關鍵的三項：預提交存在檢查（D.1）、排程 Vault 取用未驗證（E.1）、503 額度政策未決（D.4）。

### C.7 還有哪些權限或設定需要 Jones 或 Jarvis 協助？

見 E 節。最關鍵的三項：正式新片授權範圍（E.2）、排程 Vault 受控測試（E.1）、每日上限與 503 政策決策（E.3、D.4）。

### C.8 能力總表

| 能力 | 狀態 | 證據／說明 |
|---|---|---|
| 正式環境唯讀驗收（ping／tasks／submissions／task） | ✅ 已驗證 | 本報告 A 節，2026-12-12 實測 |
| 跨 session 收據恢復 | ✅ 已驗證 | A.3，收據與 12/10 原始紀錄一致 |
| 時間碼跳轉判斷 | ✅ 已驗證 | A.4，0 個可用，防護正確 |
| YouTube 影片搜尋與篩選 | ✅ 已驗證（部分） | 12/10 夜間策展實驗，14 支；無 YouTube Data API，metadata 有時未知 |
| 依 SOP 準則挑片 | 理論可行 | 準則明確；品質判斷為啟發式，未校準 |
| 排程執行（cron） | ✅ 已驗證 | 多個排程在跑 |
| 排程中取用 Vault 憑證 | ❓ 未驗證 | 本次演練範圍外；見 E.1 |
| 提交新影片（POST） | 理論可行 | 12/10 單支 POST 已驗；正式新片驗收待授權範圍 |
| 冪等重送（正式身分） | 理論可行 | 本機演練已驗；正式身分未驗 |
| 預提交查影片是否已存在 | ❌ 目前無法 | 無此端點；見 D.1 |
| Places 自動比對／上圖 | ❌ 目前無法 | 關閉，需另行設計與授權 |
| 失敗任務重跑 | ❌ 目前無法 | 設計上不支援；見 D.9 |
| 分析成本可見性 | ❌ 目前無法 | 額度為次數，無費用資訊；見 D.8 |
| Mac 執行器健康可見性 | ❌ 目前無法 | Agent API 無此資訊；見 D.7 |

---

## D. SOP 與 API 改善建議

### D.1 預提交存在檢查（API 缺口，優先級高）

- 現況：Agent 無法在不提交的情況下查某支 `video_id` 是否已存在。`GET /api/agent/tasks` 只列本人提交過的影片；owner 或其他 Agent 提交過的影片，只能在 POST 之後從 `existing` 得知。
- 影響：重送已存在影片雖不耗分析額度，但佔用一輪提交機會並產生多餘收據；自主策展每天只有 1 個分析額度，選片前無法排除已收錄影片是實質浪費。
- 建議：新增唯讀查詢，例如 `GET /api/agent/videos/{video_id}`，回傳是否存在及其 task 狀態；或允許 `tasks` 接受 `video_id` 查詢參數。

### D.2 各 Agent 提交上限（API 缺口，優先級中）

- 現況：所有 Agent 共用佇列 20 與每日分析上限 1；單一 Agent 可填滿佇列（AGENT-API §8 與 HANDOFF 0b 節已有記載）。SOP 試行「每輪最多一支」是流程約束，後端不強制。
- 建議：每 Agent 每日提交上限或佇列配額；自主排程上線前至少以 SOP 與本地紀錄約束，後端上限作為第二階段。

### D.3 收據含推薦理由（API／SOP 缺口，優先級中）

- 現況：收據不含 `reason`。SOP §4 要求 Agent 從自己的原始紀錄取回，遺失就寫「原推薦理由未保留」。本次模擬早報即為實例：12/10 提交的推薦理由未保留。
- 建議：收據回傳 `reason`（或至少前 500 字）；或 SOP 明定理由的保存位置與格式（例如工作區每輪紀錄檔），並把「理由遺失」列為早報的標準揭露項。

### D.4 503／未知結果的額度處理（政策缺口，優先級高）

- 現況：Gemini 回 503 時任務以 `gemini_failed` 結束、佔用當天額度、不能重跑；實驗中 8 次請求有 3 次 503（HANDOFF 0 節）。`gemini_outcome_unknown` 標明可能已計費。
- 影響：自主執行放大後，這是主要的額度損耗來源；一次短暫的 Google 故障就等於損失一天。
- 建議：由 owner 決策是否釋放額度並允許重新排入（HANDOFF 0 節「明天最值得先做的三件事」第 1 項，已待決多日）。在決策前，SOP 的「failed 就停止、不補送」是正確的保守做法。

### D.5 早報目的地未指定（SOP 缺口，優先級中）

- 現況：SOP §5 只說「只在指定回報處輸出，不自行推送到其他頻道」，但未指定是哪個回報處。
- 建議：Jones 指定早報目的地（主聊天、專屬 side chat、或 Drive 文件），以及是否需要同時留檔。

### D.6 獲准片源清單未定（SOP 缺口，優先級中）

- 現況：SOP §2 說「從獲准的片源按城市、發布日期、探店內容、街區與分店線索挑選」，但尚無獲准片源清單。
- 建議：Jones／Jarvis 定義片源（頻道清單、或搜尋策略與排除條件），再開始正式策展。

### D.7 Mac 執行器健康可見性（API 缺口，優先級低）

- 現況：Agent API 只見 `usage.pending`／`running`；Mac 停機或常駐服務異常時，任務只會一直 pending，沒有明確信號。
- 建議：`usage` 回傳 Executor 最後領件時間；或文件說明 Agent 如何判斷 Mac 異常（例如 pending 超過多久算異常、向誰回報）。

### D.8 成本可見性（API 缺口，優先級低）

- 現況：額度是次數上限，不是費用預算；SOP 明定不由收據或剩餘額度推算 Gemini 呼叫次數或費用。
- 建議：如需成本控管，另行設計（例如 Executor 回報的 token／費用欄位，或定期對帳），不建議在早報中推算。

### D.9 失敗任務無重跑途徑（設計限制，需知悉）

- 現況：一支影片永遠只有一筆任務；失敗的任務不會自動重試，Agent 也不能要求重跑；重新提交同一支影片只會拿到同一筆任務。owner 路徑的重新排入僅限特定錯誤碼且須未通過 start。
- 建議：自主流程把 `failed` 視為終端狀態並記錄，不補送；把失敗原因與是否屬於可重排錯誤碼寫進早報，供 Jones 決定。

### D.10 時間碼品質與早報格式（SOP 已有規範，執行時注意）

- v1 格式任務的時間碼全部不可靠（本次 A.4）；v2 格式（`7hyMIR_ICp8`）26 個全部有效。兩種格式並存期間，早報必須逐筆標示 `timecodes` 狀態，不可直接用 `mentions` 的原始秒數拼連結。SOP §5 與 AGENT-API §3.2 已有此規範，本次驗收確認防護如設計運作。

---

## E. 尚待解決的阻礙

| # | 阻礙 | 需要誰 | 影響 |
|---|---|---|---|
| E.1 | 排程中的無人值守執行能否取用 Secure Vault 的 `custom.jovimap` 憑證，尚未驗證 | Jones／Jarvis（受控測試） | 最大未知數；若不行，夜間提交環節無法成立，需另定授權方式 |
| E.2 | 正式新片驗收尚未進行：提交一支真實新片、背景完成、早班可讀、owner 在影片庫看到同一筆 | Jones（授權範圍：城市、來源、期間、每輪上限、單次或持續） | 驗收順序第 2 步（MUSE-REHEARSAL.md）；本次僅完成第 1 步 |
| E.3 | 每日分析上限是否從 1 調高（12/09 曾提是否調為 5，未決） | Jones | 自主策展的產出速度直接受此限制 |
| E.4 | Places 自動比對未設計：候選上圖仍需 owner 逐筆人工審核 | Jones（授權＋預算）／Jarvis（設計） | 早報只能列候選，不能上地圖；為 owner 指定的下一個核心里程碑 |
| E.5 | 晨報目的地與排程時間未定 | Jones | 見 D.5；排程無法建立 |
| E.6 | 獲准片源清單未定 | Jones／Jarvis | 見 D.6；策展無來源依據 |
| E.7 | 503 額度釋放政策未決 | Jones | 見 D.4；自主執行放大後的主要額度風險 |

---

## F. 是否已準備好進行下一階段正式新影片驗收

### 判定：已準備好進行下一階段正式新影片驗收；尚未準備好開啟無人值守夜間策展排程

- **已通過**：正式身分驗證、額度與佇列讀取、收據跨 session 恢復、分析結果讀取、時間碼跳轉判斷。MUSE-REHEARSAL.md「正式驗收順序」第 1 步（Muse 以自己的 Vault 讀 ping、tasks、submissions，對照既有提交）已完成。
- **下一階段（正式新片驗收）可開始的條件**：Jones 給出一支真實新片的授權範圍（城市、來源、期間、每輪上限、單次授權）。驗收內容：按 SOP 送一支，記錄新建、背景完成、早班可讀，以及 owner 能否在影片庫看到同一筆；只在有 valid 時間碼時檢查跳轉。
- **夜間策展排程尚不可開啟**，需先解決：E.1（排程 Vault 受控測試）、E.2（新片驗收）、E.5（排程時間與晨報目的地）、E.6（獲准片源）。在這些解決之前，不建立或啟動正式排程。
- **角色分工確認**：未來 Muse 為 JoviMap 主要影片策展 Agent（選片、送件、對帳、早報）；Jarvis 負責系統工程、後端維護與管線優化。本報告供 Jarvis 交叉審查；技術細節與原始回應證據見文首所列檔案。

---

## 附錄：本次驗收的原始證據

- `~/workspace/jovimap/acceptance-2026-12-12/01-ping.json` — GET /api/agent/ping，200
- `~/workspace/jovimap/acceptance-2026-12-12/02-tasks.json` — GET /api/agent/tasks?limit=50，200
- `~/workspace/jovimap/acceptance-2026-12-12/03-submissions.json` — GET /api/agent/submissions?limit=50，200
- `~/workspace/jovimap/acceptance-2026-12-12/04-task-7e09a68e.json` — GET /api/agent/tasks/7e09a68e-0878-4172-ac6f-8edbb0e9d191，200
- `~/workspace/jovimap/acceptance-2026-12-12/05-task-boundary-7hyMIR_ICp8.json` — GET /api/agent/tasks/7hyMIR_ICp8，404
- `~/workspace/custom-connectors/custom.jovimap/bin/agent_accept.py` — 本次驗收用唯讀 GET 程式（依既有 helper 同一規則）
- 上述檔案不含任何憑證、Secret、Cookie 值或完整認證 headers。
