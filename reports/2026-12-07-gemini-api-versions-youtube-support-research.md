# Gemini API 各版本比較：YouTube 影片抽取店家之用（JoviMap 後端選型）

**查證時間：** 2026-12-07（美東）；官方頁面讀取於 2026-12-08 04:31–04:33 UTC
**背景：** JoviMap（jovimap.com）把 YouTube 影片連結餵給 Gemini API，模型看影片、抽出影片中提到或出現的店家名稱，再標到 Google 地圖上。目前線上用 `gemini-3.5-flash-lite`，thinking level MEDIUM，agentic 處理。使用者先前經驗：3.5 以下的模型抽店家明顯較弱，3.5 以上越來越強；因為要處理大量旅遊影片，成本很重要。
**價格單位：** 以下皆為 Gemini Developer API、Standard 付費層、美元／百萬 token，除非特別標示 Vertex AI。

## 結論先行

- 你提到的「四代」跟「3.8」都存在，而且四代就是最新一代。Gemini 4 不再用 Flash／Pro 分級，改用元素名：**Carbon**（旗艦，GA 2026-11-10）、**Neon**（GA 2026-11-18）、**Hydrogen**（GA 2026-11-12），另有已淘汰的 **Argon**（2026-12-15 關閉）。**Gemini 3.8 Flash**（`gemini-3.8-flash`，2026-09-02 穩定版）是 3.x 最新版。目前用的 `gemini-3.5-flash-lite` 仍在支援中，沒有公布關閉日期。
- 建議：**3.5 Flash-Lite 繼續當量產預設**（最便宜、最快、支援 agentic，官方定位就是大規模結構化 JSON 抽取）。要升級品質，先測 **3.8 Flash**（長影片 LVBench 87.8% agentic），但它 **2027-01-01 起價格翻倍**，翻倍後跟 Hydrogen 同價；**Hydrogen** 可同時測（廠商說比 3.8 Flash 少 5 倍以上捏造內容，對店名抽取有吸引力，但沒有公布 LVBench 分數，要用自己的影片實測）。**不要「升級」到 3.1 Pro 或 3 Flash Preview**：兩個都沒有 agentic 看片支援，3.1 Pro 還有超過 20 萬 token 就跳價的階梯定價。Argon 12 月 15 日關閉，別用。

## 版本清單：最新到 3.5（Gemini Developer API）

| 模型 | Model ID | 狀態／發布 | 備註 |
|---|---|---|---|
| Gemini 4 Carbon | gemini-4-carbon | 穩定（GA），2026-11-10 | 旗艦；源自 Argon |
| Gemini 4 Neon | gemini-4-neon | 穩定（GA），2026-11-18 | 源自 Carbon |
| Gemini 4 Hydrogen | gemini-4-hydrogen | 穩定（GA），2026-11-12 | 源自 Carbon；快、省 |
| Gemini 4 Argon | gemini-4-argon | GA 2026-10-13，**已淘汰；2026-12-15 關閉** | 請求會自動轉到 Carbon、按 Carbon 計價 |
| Gemini 3.8 Flash | gemini-3.8-flash | 穩定，2026-09-02 | 3.x 最新；源自 3.7 Flash |
| Gemini 3.6 Flash | gemini-3.6-flash | 穩定，2026-07-21 | 上一代 Flash |
| Gemini 3.5 Flash-Lite | gemini-3.5-flash-lite | 穩定，2026-07-21 | **目前線上用這款** |
| Gemini 3.1 Flash-Lite | gemini-3.1-flash-lite | 2026-05-07，**2027-05-07 關閉** | 替代品：3.5 Flash-Lite |
| Gemini 3.1 Pro | gemini-3.1-pro-preview | 預覽，2026-02-19 | 無公布關閉日期 |
| Gemini 3 Flash | gemini-3-flash-preview | 預覽，2025-12-17 | 淘汰頁建議改用 3.6 Flash |
| Gemini 2.5 Flash-Lite | gemini-2.5-flash-lite | 未淘汰，但僅限舊 2.5 用戶 | Google 建議新專案用 Hydrogen 或 3.5 Flash-Lite |

（註：Gemini 4 Live／Live Translate 是即時語音模型，不在本次範圍；TTS、影像生成等專科模型也不在範圍。）

別名／轉址（不是獨立的現行模型）：`gemini-3.5-flash` 轉到 3.6 Flash；`gemini-3.7-flash` 轉到 3.8 Flash；`gemini-2.5-pro`（2026-12-01 關閉）轉到 3.8 Flash；`gemini-2.5-flash`（2026-12-01 關閉）轉到 3.5 Flash-Lite。

## 各模型特性

全部通用模型都接受文字、圖片、影片、音訊、PDF 輸入，輸出文字；Gemini 4 另外接受 Office／OpenDocument 文件。

| 模型 | Context window | Thinking 等級（預設） | 相對速度（官方標示） |
|---|---|---|---|
| Gemini 4 Carbon | 1,048,576 token，**統一式**（輸入＋思考＋輸出共用）；單段輸出上限 65,536，可長解碼到 1,048,576 | low、medium（預設）、high | Deliberate（審慎型） |
| Gemini 4 Neon | 同上統一 1,048,576 | low、medium、high（預設）、xhigh | Moderate（中速） |
| Gemini 4 Hydrogen | 同上統一 1,048,576 | low、medium、high（預設）、xhigh | Fast（快） |
| Gemini 4 Argon | 同上統一 1,048,576 | low、medium（預設）、high | 旗艦；已淘汰，勿用 |
| Gemini 3.8 Flash | 輸入 1,048,576／輸出 65,536（分開計） | low、medium（預設）、high；`minimal` 不支援，會報錯 | 未標示 |
| Gemini 3.6 Flash | 輸入 1,048,576／輸出 65,536 | minimal、low、medium（預設）、high | 上一代 Flash |
| Gemini 3.5 Flash-Lite | 輸入 1,048,576／輸出 65,536 | minimal（預設）、low、**medium**、high（線上用的 MEDIUM 有支援，不是預設值） | **Fastest（最快）** |
| Gemini 3.1 Flash-Lite | 輸入 1,048,576／輸出 65,536 | minimal（預設）、low、medium、high | — |
| Gemini 3.1 Pro Preview | 輸入 1,048,576／輸出 65,536 | low、medium、high（預設） | — |
| Gemini 3 Flash Preview | 輸入 1,048,576／輸出 65,536 | minimal、low、medium、high（預設 high） | — |
| Gemini 2.5 Flash-Lite | 輸入 1,048,576／輸出 65,536 | 預設不思考；low、medium、high | — |

思考 token 全部按輸出價計費。Google Cloud 部落格說 Hydrogen 比 3.8 Flash 快 2.5 倍——這是廠商部落格說法，不是文件頁數字，官方文件沒有各模型精確延遲數字。

## 價目表（Gemini Developer API，Standard 付費層，美元／百萬 token）

來源：官方 Developer API 價目頁（ai.google.dev/pricing），2026-12-08 04:31 UTC 讀取。Batch／Flex 是 Standard 的 5 折；Priority 較貴（例如 Hydrogen Priority $2.70 輸入／$13.50 輸出）。思考 token 按輸出價計費。

| 模型 | 輸入 $/百萬 | 輸出 $/百萬 | Context cache $/百萬 | 免費層 |
|---|---|---|---|---|
| Gemini 4 Carbon | $4.00 | $20.00 | $0.20 | 無 |
| Gemini 4 Neon | $3.00 | $15.00 | $0.15 | 無 |
| Gemini 4 Hydrogen | $1.50 | $7.50 | $0.075 | 有 |
| Gemini 4 Argon | $4.00 | $20.00 | $0.20 | 無（已淘汰） |
| Gemini 3.8 Flash | **$0.75 到 2026-12-31，2027-01-01 起 $1.50** | **$3.75 到 2026-12-31，2027-01-01 起 $7.50** | $0.075，之後 $0.15 | 有 |
| Gemini 3.6 Flash | 同 3.8：$0.75 → 2027-01-01 起 $1.50 | $3.75 → 2027-01-01 起 $7.50 | $0.075，之後 $0.15 | 有 |
| Gemini 3.5 Flash-Lite | **$0.30**（文字／圖片／影片／音訊同一價） | **$2.50** | $0.03 | 有 |
| Gemini 3.1 Flash-Lite | $0.25（文字／圖片／影片）；**音訊 $0.50** | $1.50 | $0.025／音訊 $0.05 | 有 |
| Gemini 3.1 Pro Preview | $2.00（≤20 萬 token 提示）／$4.00（>20 萬） | $12.00（≤20 萬）／$18.00（>20 萬） | $0.20／$0.40（>20 萬） | 無 |
| Gemini 3 Flash Preview | $0.50（文字／圖片／影片）；**音訊 $1.00** | $3.00 | $0.05／音訊 $0.10 | 有 |
| Gemini 2.5 Flash-Lite | $0.10（文字／圖片／影片）；**音訊 $0.30** | $0.40 | $0.01／音訊 $0.03 | 有 |

影片／音訊計費細節：大多數 3.x／4.x 通用模型在價目頁上只有單一輸入價，文字／圖片／影片／音訊都同一價，價目頁上**沒有另外的每分鐘影片價**，影片成本來自 token 換算（見 YouTube 章節）。例外是音訊輸入較貴的：3.1 Flash-Lite（$0.50）、3 Flash Preview（$1.00）、2.5 Flash-Lite（$0.30）。只有 3.1 Pro Preview 有 token 門檻階梯價（提示 20 萬 token）。

相關但非核心：Google Maps Grounding 通用模型都支援，免費每月 5,000 次請求（Gemini 3 以上共用），之後 $14／1,000 次查詢；Google Search Grounding 同條件。如果要用 grounding 來確認店家位置，這筆要另外算。

Vertex AI 差異（官方 Cloud 價目頁，2026-12-08 04:32 UTC 讀取）：全球區價格跟 Developer API 核對過的模型一致；**非全球區貴 10%**（例如 Hydrogen $1.65／$8.25、Neon $3.30／$16.50、Carbon $4.40／$22.00、3.5 Flash-Lite $0.33／$2.75）。Vertex 另外列出 **Gemini 3.5 Flash $1.50／$9.00（全球區）**，Developer API 價目頁沒有這個獨立項目（`gemini-3.5-flash` 在 Developer API 轉到 3.6 Flash），視為 Vertex 才有的差異，不是 Developer API 價格。

## YouTube 支援（最重要的一欄）

來源：官方 video-understanding 文件（ai.google.dev/gemini-api/docs/video-understanding），2026-12-08 04:31 UTC 讀完，研究員另在瀏覽器即時開啟確認過同一內容。以下行為是 API 層級的文件，適用於上面所有通用模型，agentic 支援除外。

- **直接餵 YouTube 網址：可以。** YouTube 網址當作影片 part、用 `uri` 傳入（文件範例用 `gemini-4-hydrogen`）。功能仍標示 Preview：「available at no charge. Pricing and rate limits are likely to change.」（免費提供中，價格與速率限制日後可能改變。）
- **只支援公開影片**（私人／不公開不行）。
- **每次請求影片數：** Gemini 2.5 之前是 1 支；2.5 之後**一次最多 10 支**。
- **長度限制：** 免費層每天最多 **8 小時 YouTube 影片**；付費層**沒有按長度計的上限**。實際上限是 1M token 的 context window：預設低解析約 3 小時、高解析約 1 小時。
- **YouTube 網址不需要先上傳 File API。** File API 是建議用於大多數情境，尤其是檔案超過 100 MB 或要重複使用：付費 20 GB／免費 2 GB 上限；inline 資料小於 100 MB。支援格式：MP4、MPEG、MOV、AVI、FLV、MPG、WebM、WMV、3GPP。
- **音軌會用上：** 影片理解同時處理音訊與畫面。靜態模式預設 `content_layers: ["frames", "audio"]`，也可以選 `transcript`（逐字稿按文字 token 計費；音訊按標準音訊 token 費率）。
- **靜態處理（預設，所有模型含 Gemini 4）：** 每秒 1 幀；音訊 1 Kbps 單聲道；每秒一個時間戳。靜態模式可自訂 `fps`（0 到 24 之間）；可用 `start_offset`／`end_offset` 裁剪。
- **Token 換算（靜態模式）：** 低解析 **66 token／幀**；其餘 **258 token／幀**；音訊 **32 token／秒**；合計約 **低解析 100 token／秒、高解析 300 token／秒**。所以 10 分鐘影片約 6 萬 token（低解析）／約 18 萬 token（高解析），不含 prompt、思考與輸出。
- **Agentic 影片理解**（`"processing": "agentic"` 自選）：模型動態探索時間軸、看逐字稿、自動調整幀率與解析度。**只支援以下模型：Gemini 4 Carbon、Gemini 4 Argon、Gemini 4 Neon、Gemini 4 Hydrogen、3.8 Flash、3.6 Flash、3.5 Flash-Lite。** 3.1 Pro、3 Flash Preview、3.1 Flash-Lite、2.5 Flash-Lite 都不支援。Google 稱長篇內容最高可省 88% token、品質約高 7%；適合長篇（超過 5–10 分鐘）、大海撈針式或針對性查詢；靜態模式適合短片（5 分鐘以下）、整支影片的廣泛摘要、對延遲敏感或要逐幀精確的查詢。Agentic 的 token 按思考 token（`total_thought_tokens`）與工具使用 token（`total_tool_use_tokens`）計費，成本無法只看影片長度推算，短片或廣泛查詢時可能反而更貴。
- **對目前設定的影響：** 3.5 Flash-Lite＋MEDIUM 思考＋agentic 是有支援的組合。升級到 Gemini 4 或 3.8／3.6 Flash 都保留 agentic；換到 3.1 Pro 或 3 Flash Preview 會失去 agentic。

## 十分鐘影片試算（靜態處理）

研究員依 Google 的 token 換算自行算的，不是 Google 的報價；不含 prompt、思考與輸出 token（思考按輸出價計費）。

- 低解析（約 6 萬 token）：3.5 Flash-Lite $0.018；3.8 Flash $0.045（2026 年）／$0.09（2027 年起）；Hydrogen $0.09；Neon $0.18；Carbon $0.24。
- 高解析（約 18 萬 token）：3.5 Flash-Lite $0.054；3.8 Flash $0.135（2026 年）／$0.27（2027 年起）；Hydrogen $0.27；Neon $0.54；Carbon $0.72。
- 思考 token 範例：5,000 個思考 token，3.5 Flash-Lite 按 $2.50 輸出價是 $0.0125；Hydrogen 按 $7.50 是 $0.0375。思考等級會實質影響每支影片成本，尤其在貴的模型上。
- Agentic 模式的 token 數無法預測，沒辦法給固定每支影片價。

## 官方建議與 LVBench（長影片理解）

官方「選擇模型」頁說法：

- **3.5 Flash-Lite：**「最快、成本最低的通用模型，適合高量任務。適合翻譯、摘要、**大規模結構化 JSON 抽取**，或要次秒延遲的場景。」——最接近店家抽取工作的官方描述。
- **Hydrogen：**「快速且划算，適合日常開發與 agentic 工作流程……」；它「比 Gemini 3.8 Flash 少 5 倍以上捏造內容，會標示缺少上下文而不是亂猜」——對店名抽取的幻覺風險直接相關。
- **Neon：** 推理更深、輸出 token 比 Carbon 少且快，適合有人在等、複雜的互動工作。
- **Carbon：** 長時間非同步工作、深度驗證；Neon 在 high／xhigh 卡住時再升級到 Carbon。

LVBench（長影片理解，Google／DeepMind 公布的廠商數據，**不是獨立評測**；是官方最接近的代理指標。**官方沒有針對影片店家／實體名稱抽取的 benchmark**）：

- Gemini 4 Argon：**91.7%**（DeepMind 模型卡，2026-10-13；已淘汰，勿用）
- Gemini 4 Neon：**89.0%**（DeepMind 模型卡，2026-11-18）
- Gemini 3.8 Flash：**87.8%（agentic）／87.1%（靜態）**（DeepMind 模型卡，2026-09-02；同卡列出 3.7 Flash 85.4%）
- Gemini 4 Carbon：官方模型卡**沒有 LVBench 分數**（2026-11-10；列出的多模態成績是 Chartography 72.5% 與 Blueprint-Bench 2 58.6%）
- Gemini 4 Hydrogen：官方模型卡**沒有 LVBench 分數**（2026-11-12；列出的是 MKA 53.4% 與 Chartography 66.6%）
- 3.6 Flash、3.5 Flash-Lite、3.1 Pro、3.1 Flash-Lite、3 Flash Preview：本次官方來源**找不到 LVBench 分數**，不要自行補上。

## 建議：甜蜜點怎麼抓

1. **量產預設留 3.5 Flash-Lite**——價差最大、最快、支援 agentic＋MEDIUM 思考，官方定位就是大規模結構化抽取。
2. 品質要往上，先測 **3.8 Flash**（升級最便宜、LVBench 87.8% agentic、有 agentic），但記得 **2027-01-01 起價格翻倍**，翻倍後跟 Hydrogen 同價。
3. 同時測 **Hydrogen** 當替代升級：跟 2027 年後的 3.8 Flash 同價（$1.50／$7.50）、標示 Fast、有免費層、少 5 倍捏造的說法對店名很有吸引力；沒有公布 LVBench，要用自己的旅遊影片實測比較。
4. Neon／Carbon 是 Flash-Lite 輸入價的 10 倍／13.3 倍，只適合抽查難的影片，不適合批量處理。
5. 任何升級都要用自己的旅遊影片驗證：LVBench 量的是長影片問答，不是店名抽取；使用者自己的經驗（3.5 以上越來越強）是更直接的訊號。

## 無法核實／待確認

- Carbon、Hydrogen、3.5 Flash-Lite、3.6 Flash、3.1 Pro、3.1 Flash-Lite、3 Flash Preview 的 LVBench 分數——官方模型卡沒有公布。（有非官方排行榜寫 3.6 Flash 84.2%，不是官方來源，本報告不採用。）
- YouTube 功能「at no charge」預覽狀態是否適用於付費層影片內容本身的 token 計費，以及免費層每天 8 小時之外、付費層有沒有 YouTube 速率限制。文件一邊說功能免費提供、一邊描述影片內容 token 計費，兩邊怎麼互動不明確。
- 各模型免費層的數字型速率限制（RPM／TPM）——價目頁只確認有免費層，數字本次沒有取出。
- 各模型精確輸出速度／延遲數字——只有 Deliberate／Moderate／Fast／Fastest 的定性標示，加上 Hydrogen 比 3.8 Flash 快 2.5 倍的部落格說法（次要來源）。
- `gemini-3.5-flash`（非 Lite）在 Developer API 上能不能直接呼叫，還是只能轉到 3.6 Flash；Vertex 有獨立列出 $1.50／$9.00。
- 官方沒有店家／實體名稱抽取的 benchmark；agentic 模式下一支典型旅遊影片的 token 數無法預測（按設計就是如此）。

## 來源

全部為官方 Google 來源，除非特別標示。頁面讀取時間為 2026-12-08 04:31–04:33 UTC；任務日期 2026-12-07（美東）。

- 模型清單（Gemini Developer API）：https://ai.google.dev/gemini-api/docs/models
- Developer API 價目：https://ai.google.dev/pricing
- 影片理解（YouTube、agentic、token 換算）：https://ai.google.dev/gemini-api/docs/video-understanding（研究員另在瀏覽器即時開啟確認，頁面轉到 https://aistudio.google.com/docs/video-understanding，內容一致）
- 選擇模型：https://ai.google.dev/gemini-api/docs/choosing-a-model
- 思考等級：https://ai.google.dev/gemini-api/docs/thinking
- 淘汰公告：https://ai.google.dev/gemini-api/docs/deprecations
- 各模型頁：https://ai.google.dev/gemini-api/docs/models/gemini-3.8-flash、https://ai.google.dev/gemini-api/docs/models/gemini-3.5-flash-lite、https://ai.google.dev/gemini-api/docs/models/gemini-3.6-flash、https://ai.google.dev/gemini-api/docs/models/gemini-3.1-pro-preview、https://ai.google.dev/gemini-api/docs/models/gemini-4-hydrogen
- Vertex AI／Gemini Enterprise Agent Platform 價目：https://cloud.google.com/vertex-ai/generative-ai/pricing
- Gemini 3.8 Flash 發布：https://blog.google/innovation-and-ai/models-and-research/gemini-models/3-8-flash-and-3-8-flash-cyber/（2026-09-02）
- DeepMind 模型卡（LVBench 與規格）：https://deepmind.google/models/model-cards/gemini-3-8-flash/（2026-09-02；LVBench 87.8% agentic／87.1% 靜態）、https://deepmind.google/models/model-cards/gemini-4-neon/（2026-11-18；LVBench 89.0%）、https://deepmind.google/models/model-cards/gemini-4-argon/（2026-10-13；LVBench 91.7%）、https://deepmind.google/models/model-cards/gemini-4-carbon/（2026-11-10；無 LVBench）、https://deepmind.google/models/model-cards/gemini-4-hydrogen/（2026-11-12；無 LVBench）
- Google Cloud 部落格稱 Hydrogen 比 3.8 Flash 快 2.5 倍：網頁搜尋結果，2026-12-07（次要來源，非官方文件頁）

---
研究方法註記：本報告依據 2026-12-07 官方 Google 文件與價目頁整理，所有價格與型號以官方文件為準；研究時未收到任何頁面指令，頁面內容僅作為證據使用。
