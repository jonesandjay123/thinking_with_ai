# Sculta：給 AI Agent 的輕量級 3D 建模引擎研究報告

- 日期：2026-12-08
- 原始 repo：https://github.com/wrong-nebula/sculta
- 研究方式：以該 repo 為主要來源查核（2026-12-09 讀取），輔以獨立評測 MoreLime2 與相關比較文章；本次研究未安裝、未實際執行 Sculta。

## 摘要：先講結論

**Sculta 不是一個檔案格式，而是一個極小的純 Rust、無介面（headless）3D 多面體建模引擎**，附帶宣告式語言 Sculta-Pipe。Agent 寫幾行程式，例如 `box(4, 2, 0.4) | cut(cyl(0.5, 1))`，引擎就會檢查模型是否水密、算出 CPU 預覽圖、匯出標準檔案（GLB、STL、OBJ、3MF、STEP、PNG、SVG；`.blend` 只能經由本地 Blender 橋接匯出）。

**「很小」是真的，但數字要看 README 正文，不要只看標題**：標題寫 1.2 MB，README 正文寫原生約 1.7–1.8 MB、WASM 約 0.8–0.99 MB（靜態 musl 版約 1.3 MB）；對照的無介面 Blender 是 953 MB，約 530 倍大。對 Agent 更重要的「小」還有 token 成本：語言參考約 485 個 token、MCP 只有 4 個工具，作者自稱程式碼中位數 115 個 token，對照 `bpy` 的 644 個。

**對你的設定（Blender MCP + 本地 LLM、RTX 5080 桌機，做 3D 場景最佳化）的 verdict：Sculta 是補充，不是取代。** 它不能編輯現有的 Blender 場景，材質只到 PBR 係數、沒有貼圖，沒有燈光、算圖、骨架、動畫，而且完全不用 GPU——RTX 5080 對它沒有意義。它最適合的位置是上游的**零件產生器／網格整理器**：快速生出水密參數零件、對匯入的 GLB/OBJ/STL 做簡化或重建網格，再把 GLB 或 `.blend` 交給 Blender，由你現有的 Blender MCP 流程做場景最佳化、材質、燈光與 GPU 算圖。對本地 LLM 它有一個針對性的優勢：**GBNF 文法**，可以讓 llama.cpp / vLLM / XGrammar 強制模型只輸出合法的 Sculta-Pipe。

**信心度說明：** 身份、體積、介面、格式與限制，都是直接從主要 repo 讀到的。速度、token、通過率等比較數字全部是作者自己公布的，沒有獨立驗證——獨立評測者 MoreLime2 只重跑了快速入門（47.8 毫秒，產出 GLB+PNG+SVG），沒有驗證效能測試。

---

## 1. 身份確認

| 項目 | 查核結果 |
|---|---|
| 正確名稱／拼法 | **Sculta**（S-C-U-L-T-A）。不是 Sculpta，也不是 Scota |
| Repo | https://github.com/wrong-nebula/sculta |
| 作者／組織 | GitHub 帳號／組織 **`wrong-nebula`**；README 沒有具名的個人作者，不要歸給某個人 |
| 舊名 | **Forma**——2026 年 12 月 7 日改名，避免與 Autodesk Forma 商標重疊。舊 npm 套件 `forma-3d` 0.4.6 已棄用；舊 repo 路徑 `wrong-nebula/forma` 依獨立評測仍可轉址使用 |
| 授權 | **GPL-3.0-or-later**（README 授權章節；GitHub repo 資訊亦顯示 GPL-3.0）。若要嵌進閉源產品，copyleft 條款適用，要注意 |
| 語言／架構 | 純 Rust，無 GUI。CLI + WASM + MCP 伺服器 + 可選 HTTP 伺服器 |
| npm 套件 | **`sculta-3d`**，版本 **0.4.6**（2026 年 12 月 7–9 日當下） |
| 成熟度／活躍度 | **非常新、爆紅，但沒有長期紀錄。** 建立於 2026-12-02；273 個 commit；2026-12-09 抓取時為 **14,035 stars、1,153 forks、47 watchers、6 個 release**；目前版本 **v0.4.6（2026 年 12 月 7 日）**。七天內約 14k stars，關注度很高，歷程很短 |

來源：主要 repo https://github.com/wrong-nebula/sculta（2026-12-09 讀取）；獨立評測 https://www.morelime2.com/use-cases/forma（12 月 4 日發表、12 月 7 日更新驗證）。

---

## 2. 它是什麼、怎麼運作

### 包含什麼

它是一個**引擎 + 語言 + 介面**，不是一種檔案格式：

- **核心（Kernel）：** 雙精度多面體網格核心——水密流形多邊形／三角形、BVH 局部化布林運算、Link-Condition 共面簡化。
- **語言：Sculta-Pipe**（預設方言）——宣告式管線表達式；另有精簡的行導向 **Sculta-DSL** 方言（`new / add / sub / int / bev / shl / ext / ins / subdiv / mov / rot / scl`…）。
- **介面：** CLI（`sculta`）、MCP 伺服器（`sculta-mcp`，4 個工具）、npm/WASM 函式庫（`sculta-3d`：`evalPipe`、`exportMesh`、`renderPng`）、可選 HTTP worker（`sculta-server`，小於 5 MB）、GBNF 文法（`grammar/sculta_pipe.gbnf`、`sculta spec --gbnf`）、Agent 檔案 `SKILL.md`、`AGENTS.md`、`llms.txt`、`docs/agent-setup.md`。
- **無 GUI、無 GPU，純 CPU、headless。**

### 模型怎麼寫

README 快速入門的法蘭範例：

```
flange = box(4, 2, 0.4)
  | mat("brushed_steel", color=(0.55, 0.68, 0.85), metallic=0.9, roughness=0.25)
  | cut(cyl(0.5, 1))
  | cut(cyl(0.25, 1), at=[(-1.4,-0.5,0), (-1.4,0.5,0), (1.4,-0.5,0), (1.4,0.5,0)])
section(flange, 0.0)
```

- 基本形體（v0.4.6，見 `docs/reference/language-and-formats.md`）：`box, cyl, cone, sphere, torus, revolve, arc_tube, tube, extrude2d, pipe, gear, loft, thread, sweep, text3d`。
- 運算子：布林 `add / cut / intersect`；陣列 `mirror / array / pattern_linear / pattern_radial`；拓撲 `shell、subsurf（顧及折痕的 Catmull-Clark 細分）、bevel、extrude、inset`；變換 `move / rot / scale、align、on`；材質 `mat / color`；查詢 `clearance(a, b)、section(part, z)`；狀態 `checkpoint / rollback / undo / del`。
- **用語意選擇器代替頂點編號**——這是它對 Agent 友善的關鍵主張：邊選擇器 `vertical、horizontal、top_rim、bottom_rim、outer_rim、sharp、boundary、all`；面選擇器 `top、bottom、front、back、left、right、sides、all`。例如 `box | bevel(top_rim, …)`，不用去挑第 47 號頂點。
- 進階主題按需載入（`spec --topic` / MCP `inspect({topic})`）：`deform`（彎曲／扭轉／漸細／曲線／晶格、實體化）、`curves`（貝茲／NURBS）、`uv`（平滑／平面／展開／簡化）、`remesh`（重建網格／切半／載入）、`scene`（多零件匯出／算圖）。
- 內部座標 Z 軸朝上、右手系；匯出 GLB 時轉為 Y 軸朝上。預設單位是**公尺**（`1.0 = 1 m`），可用 `units("mm")` 宣告（支援 mm / cm / um / in / ft）。

### 「小」到底小多少

| 指標 | 無介面 Blender 5.3（`bpy`，作者的對照表） | Sculta（README） |
|---|---|---|
| 執行檔／安裝體積 | 953 MB | 原生約 1.7–1.8 MB、WASM 約 0.8–0.99 MB——約 530 倍小 |
| 尖峰記憶體 RSS | 223 MB | 約 6–14 MB（macOS 6.1 MB／Linux 13.5 MB）——約 16–36 倍少 |
| 冷啟動運算＋匯出 GLB | 1,306.8 毫秒 | 15.3 毫秒（8 個模型套組；批次法蘭 3.9 毫秒）——約 77–89 倍快 |
| 完成 token（12 個模型平均，作者） | 總計 294,661 | 總計 84,551——少 3.49 倍（最多 15.5 倍） |
| 程式碼 token 中位數 | 644（`o200k`） | 115——短 5.60 倍 |
| MCP 工具 schema 預算 | — | README 寫 900 個 `o200k` token（見下方差異；連接指南寫 721） |
| 算圖 | GPU／完整算圖器 | 僅 CPU 的四視角工作室 PNG，約 20–75 KB、約 2.8 毫秒；1200×900 標註尺寸 SVG 藍圖 |

**跟 glTF / OBJ / STL 這些格式的關係：** 它們不是競爭者——Sculta **讀寫這些格式**。差別在「寫作」方式：直接寫 glTF，Agent 得手工寫出每一個頂點／索引／法線／UV／材質 JSON（冗長、沒有布林、沒有驗證）；寫 Sculta-Pipe，幾行參數就好，引擎推導網格、檢查、再輸出 glTF。一份 `.sculta` 腳本通常幾十行，產出的 `.glb` 就是正常的二進位 glTF 檔。

來源：https://github.com/wrong-nebula/sculta；https://github.com/wrong-nebula/sculta/blob/main/docs/reference/language-and-formats.md

---

## 3. AI Agent 如何使用——安裝、呼叫方式、工作流程

### 四種 Agent 介面（出自 `docs/how-to/connect-ai-agents.md`）

1. **MCP 伺服器——互動式 Agent 的推薦方式（Claude Code、Codex、Cursor、Antigravity）。**
   Stdio JSON-RPC 2.0，協定 `2024-11-05`，**4 個工具：`eval`、`inspect`、`tx`、`export`**。設定（任何 MCP 客戶端）：
   ```json
   { "mcpServers": { "sculta": { "command": "npx", "args": ["-y", "-p", "sculta-3d", "sculta-mcp"] } } }
   ```
   原生替代方案（啟動延遲較低）：`cargo build --release` 後，把客戶端指到 `/absolute/path/to/sculta/target/release/sculta-mcp`。兩者在本機有裝 Blender 時都支援匯出 `.blend`。用 `initialize` + `tools/list` 驗證，預期工具為 `eval、inspect、tx、export`。
2. **CLI——給能跑 shell 的 Agent / VM。**
   - 零安裝（需 Node.js ≥18，WASM 版）：`npx -y sculta-3d eval --strict --out flange.glb --render flange.png --draw flange.svg`，把 `.sculta` 腳本放 stdin 或當成檔案。
   - 原生 Rust：`git clone https://github.com/wrong-nebula/sculta.git && cargo build --release`，再用 `./target/release/sculta eval …`（執行檔約 1.7–1.8 MB）。
   - JS/TS 函式庫：`npm install sculta-3d`，再用 `evalPipe(…)`、`exportMesh(…, "glb")`、`renderPng(…, 512)`。
   - 常用 CLI 指令（README）：`sculta spec`（約 485 個 token 的語言參考）、`sculta eval --strict --critique --out out.glb script.sculta`、`sculta inspect part.stl`、`sculta lint --json script.sculta`、`sculta render --out preview.png script.sculta`、`sculta draw --out blueprint.svg script.sculta`。結束碼 **0＝幾何有效、3＝嚴格不變量失敗**（`WT!=ok` 或 `NM>0`）。
   - Agent Skill：把 `SKILL.md` 複製到 Agent 的 skill 目錄；Agent 取一次規格，每份腳本都跑 `eval --strict`。
3. **GBNF 限制解碼——給本地 LLM（跟你的設定直接相關）。**
   `npx sculta-3d spec --gbnf > sculta_pipe.gbnf`，再交給取樣器，例如 `llama-cli` / `llama-server` 的 `--grammar-file sculta_pipe.gbnf`；vLLM / XGrammar 也有列出。模型每次產生都會是語法合法的 Sculta-Pipe。
4. **離線／無網路沙箱：** GitHub Releases 提供 `sculta-sandbox-linux-x86_64.zip`（靜態 musl 版 `sculta`＋零相依 `sandbox/sculta.py`＋`SKILL.md`）；`sculta.py` 會把執行檔複製到 `/tmp/sculta` 並 `chmod +x`（用於 `noexec` 掛載），提供 `eval_pipe(…, out=…, render=…)`。

### 具體工作流程（MCP，一步一步）

1. 使用者在 Claude Code / Codex / Cursor 說：「用公釐做一個掛在 20 mm 軌道上的牆掛勾：厚 4 mm，外緣 3 mm 圓角，兩個 4 mm 螺絲孔。」（提示範例出自 MoreLime2。）
2. Agent 呼叫 **`eval`**（批次，整個零件／組合 1–2 次呼叫，`{"code": "…", "strict": true}`），例如 `units("mm")`＋`box | bevel | cut(cyl…)` 鏈。純量會跨 `eval` 呼叫保留；`_tmp` 變數只在當次有效；`def` 巨集與串列生成式可避免重複。
3. 引擎以**交易方式**執行：每次 `eval` 都壓入一個還原快照；任一陳述式失敗或違反嚴格不變量（`WT!=ok`、`NM>0`、`NaN`、退化體積）就**自動回復幾何＋純量**。`eval` 回應會報告頂點／面數、水密性、體積、邊界框。
4. Agent 呼叫 **`inspect`**（可選 `inspect(part=…)` 或 `inspect({lint: true})`，或 `inspect({topic: "…"})` 載入進階主題），取得編譯後的 CAD 事實——平面、孔／凸台、對稱性、最小／p01／中位壁厚、虧格、間隙／剖面——以及 lint 結果（`INTERSECTING / CONTACT / NEAR_GAP / DISJOINT`、壁厚／工藝檢查；乾淨的 `--critique` 不多花 token）。
5. Agent 依錯誤／lint 輸出自己修腳本，再跑一次 `eval`。**`tx`** 檢查點只在真正探索性的編輯前用：`tx {"action":"checkpoint","tag":"base"}`、`rollback`，或 `undo` 一步。
6. Agent 呼叫 **`export`** 一次做預覽、再一次交付：`export {"path":"preview.png","scene":true,"size":512}`（或 `blueprint.svg`）確認所有具名零件，再 `export {"path":"model.glb"}`／`model.stl`／`model.step`／`model.blend`／`scene.glb`（`scene:true`）。融合式 `eval(out=[])`／批次 `export(paths=[])` 是省 token 的寫法；README 稱在它的 100 場景壓力矩陣中，MCP 來回中位數從 6.0 次降到 1.0 次（作者自稱）。
7. 人看過 PNG/SVG，GLB 進檢視器／遊戲引擎、STL/3MF 進切片軟體、STEP 進 CAD——或把 GLB 匯入 Blender。

來源：https://github.com/wrong-nebula/sculta；https://github.com/wrong-nebula/sculta/blob/main/docs/how-to/connect-ai-agents.md；https://www.morelime2.com/use-cases/forma

---

## 4. 能力與限制

### 能做

- **幾何：** 參數化實體零件與多零件組合（作者 100 場景矩陣為 1–30 個零件）：方塊／圓柱／圓錐／球／圓環、迴轉／車削、loft、sweep、pipe、漸開線正齒輪、螺旋螺紋、擠出 2D 文字（`text3d`）、帶孔的擠出 2D 多邊形、貝茲／NURBS 曲線（經 `curves` 主題）、變形（彎曲／扭轉／漸細／曲線／晶格）、體素 `remesh`、QEM `decimate`、`bisect`。
- **布林／正確性：** 預設嚴格的流形 CSG `add / cut / intersect`、多孔批次、shell／實體化、保環倒角、顧及折痕的 Catmull-Clark 細分。每次 eval 回報 `WT=ok / NM=0`、體積、邊界框、虧格；`sculta lint` 檢查壁厚、間隙、組合接觸。
- **材質：只到 PBR 係數**——`mat(name, color=(r,g,b[,a]), metallic, roughness, alpha, emissive, emissive_strength, transmission, ior, double_sided)`。核心匯出沒有圖片貼圖。用 `unwrap()` 產生 LSCM UV；平滑／平面法線。
- **單位／CAD：** mm / cm / m / um / in / ft；STEP AP214 解析 B-Rep 匯出（平面、圓柱、圓錐、球、圓環，含精確直線／圓／橢圓／C¹ B-spline 邊，README 稱已用 OpenCASCADE 8.0 驗證），未標籤／已變形／匯入的網格退回水密平面小面。3D 列印附加元件 `sculta-print` Tier 1（可選 crate，18 種印表機設定、9 種材料、9 項 DFM 檢查、自動擺向、`.3mf`／`.step`）。
- **預覽：** 內建零 GPU 四視角（`quad`）或單視角工作室 PNG（約 2.8 毫秒），SSAO-lite＋深度剪影；標註尺寸 SVG 藍圖（1200×900）。
- **匯入／編輯現有網格：** `load("item.glb|obj|stl")`，再簡化／重建網格／變形／布林編輯、再匯出。匯入上限：**檔案 32 MB、每次匯入 200,000 個面、4,096 個實例、16,384 次節點走訪**。

### 輸出入格式

| 格式 | 匯入 | 匯出 |
|---|---|---|
| GLB（glTF 2.0） | 是 | 是（含多零件 `scene:true`） |
| OBJ | 是 | 是 |
| STL（二進位） | 是 | 是 |
| STEP AP214（.step/.stp） | 核心不支援（可選 `sculta-cad` crate） | 是 |
| 3MF | 否 | 是 |
| PNG 預覽 | — | 是（`--render`） |
| SVG 藍圖 | — | 是（`--draw`） |
| .blend | **否** | **是，僅匯出，經本地 Blender 橋接**（`BLENDER_BIN` 或 PATH 上有 `blender`；匯入 Sculta 的 GLB 再存成 `.blend`） |
| FBX | 否 | 否——經 Blender／DCC 轉換 |

### 不能做／限制（出自 repo 本身）

- **沒有場景編輯、動畫、骨架：** Roadmap「獨立附屬 App（核心範圍外）」：無介面 PBR／EEVEE 風格算圖器；**角色骨架、蒙皮、變形目標、動畫重定向、貼圖烘焙**。語言參考：骨架、蒙皮權重、變形目標、動畫、相機與燈光在 GLB 匯入時會**被丟棄且不匯出**；「在 Blender 或專用附屬工具下游處理」（BoneDry 做骨架／動畫、Jolteon 做燈光／算圖、Hullyeah 做整理／碰撞殼、RootCause 做世界生成——README 有點名，本研究未驗證是否已出貨）。
- **不是 Blender 的完整替代品：** HotRepo 對 README 的摘要：「不是 Blender 場景、動畫或材質編輯功能的完整替代品」；算圖只是 CPU 工作室預覽，**不是照片級寫實**；沒有互動 GUI；沒有有機雕塑、沒有貼圖繪製／貼圖烘焙、不能開啟或編輯現有 `.blend` 檔。
- **GLB 來回的損失：** 圖片貼圖被丟棄；匯入的 UV 被丟棄（用 `unwrap()` 重新產生）；法線／切線重新計算或丟棄；頂點顏色被丟棄；節點階層烘焙成世界座標（用 `read_glb_parts()` 按零件拆分，跳過 `UCX_*` 碰撞與 `*_LOD1+` 輔助件）。
- **STEP 匯入有限**，只限解析曲面／曲線，不是通用 STEP 匯入路徑。
- **只有多面體：** 沒有真正的 NURBS／高階曲面作為原生幾何（nurbs 只出現在曲線／路徑主題）；曲面是小面網格，只有標籤過的基本形／布林運算能在 STEP 提升為解析曲面。
- **重拓撲延後：** 依曲率對齊的四邊形重拓撲（`sculta-retopo`）是「稍後／延後」。

### 已知問題／注意事項

- **Issue #1（GitHub，2026-12-02，v0.4.0）：`--strict` 會放過自相交的陣列輸出**——`pattern_linear / radial` 預設 `union=false`，重疊的複本會以互相穿透的殼串連；每個殼各自封閉，所以 `WT=ok NM=0` 會通過，但實體是自相交的，且回報的體積是加總、不是聯集體積。`box(0,1,1)` 也在 `--strict` 下通過，體積為 0。獨立的 Blender 檢查發現非流形邊。**v0.4.6 是否修復未驗證**——不要只靠 `--strict` 就認定陣列／零尺寸情況的實體有效；關鍵零件請用 `lint` 與外部檢查（Blender／trimesh）再驗一次。來源：https://github.com/wrong-nebula/sculta/issues/1
- **未驗證的次要說法：** 一支影片總覽（ShippingSkool）稱外部測試者發現 **800 個隨機方塊組合中有 64 個出錯或被拒**，引用 Forma issue #190。本研究**沒有驗證 issue #190 或該測試**——請當成未驗證的警示，不是事實。來源：https://www.shippingskool.com/videos/7983-stars-in-one-week-the-github-repos-blowing-up-SRDkKg_Lneo
- **所有標題級效能數據都是作者自己的**（Blender 5.3.0 對 Sculta，12 個模型／9 個實驗室、144 次試驗、100 場景壓力矩陣；方法檔案 `docs/EXTENDED_BENCHMARK_REPORT.md`、`docs/VERIFICATION_REPORT.md`、`bench/results/stress_matrix_100.json` 都在 repo 內）。MoreLime2 只獨立重跑了快速入門（47.8 毫秒，寫出 GLB+PNG+SVG），明確表示**沒有**在 CAD 工具裡獨立檢查 STEP 檔，也沒有獨立檢查效能主張。
- **Repo 內部不一致：** MCP schema 預算 **README 寫 900 個 token，`docs/how-to/connect-ai-agents.md` 寫 721 個**；執行檔 **repo 描述寫 1.2 MB，README 正文寫原生約 1.7–1.8 MB**。引用時以 README 正文數字為主，並註明有差異。

來源：https://github.com/wrong-nebula/sculta/blob/main/ROADMAP.md；https://github.com/wrong-nebula/sculta/blob/main/docs/reference/language-and-formats.md；https://hotrepo.ai/wrong-nebula/sculta

---

## 5. 與替代方案比較（Agent 驅動 3D 工作）

| 做法 | Agent 寫什麼 | 優點 | 缺點 | 最適合 |
|---|---|---|---|---|
| **Sculta** | 短 Sculta-Pipe 腳本（作者稱中位數約 115 個 token），經 MCP `eval`／CLI／GBNF | 極小（約 1.7 MB）、約 15 毫秒運算、不用 GPU、水密／CSG 驗證＋lint＋CPU 預覽一次完成、語意選擇器、確定性、輸出 GLB/STL/STEP/3MF | 只有多面體零件；沒有場景／動畫／骨架／貼圖／照片級算圖；不能匯入 `.blend`；非常新（2026 年 12 月），GPL-3.0-or-later，效能數據是作者自稱，已知 `--strict`／陣列注意事項（§4） | 新的參數化零件、可列印零件、CAD 匯出、Agent 快速迭代、本地 LLM 限制解碼 |
| **直接寫 glTF** | 原始 glTF JSON＋二進位緩衝（頂點、索引、法線、UV、材質） | 不需額外工具；若 Agent 寫對，glTF 保真度完整，含貼圖／動畫；標準格式 | 對 LLM 極度冗長又容易出錯；沒有布林、沒有驗證、沒有預覽、不能參數化編輯；一個索引錯就整個網格壞掉 | 只有極小的靜態網格；整體上是差的 Agent 介面——Sculta 就是為了避開這個而存在 |
| **Blender 腳本（`bpy`，無介面）** | Python `bpy` 腳本（`blender -b --python`） | 完整 Blender：場景、修改器、材質／貼圖、雕塑、動畫、Cycles／EEVEE、GPU | 安裝 953 MB、冷啟動約 1.3 秒、整數頂點編號很脆、token 用量高（作者數據：294,661 對 84,551；中位數 644 對 115）、作者測試中通過率較低（P@3 為 79.1%，對 Sculta 的 95.5%） | 可重現的無人值守批次、完整場景工作、Sculta 表達不了的任何東西 |
| **Blender MCP 伺服器（官方 Blender Lab `blender_mcp`）** | MCP 工具，主要是 `execute_blender_code`（在即時 Blender 裡跑任意 `bpy`）＋截圖／場景摘要 | 即時單場景迭代＋視覺回饋；完整 Blender 能力；約 20–26 個工具；`_for_cli` 變體可在背景 Blender 跑程式 | 需要 Blender 5.1+ 在跑、附加元件＋stdio 伺服器（TCP localhost:9876）；一個共用的即時場景（平行 Agent 會排隊／共用）；執行任意 LLM 程式碼且沒有沙箱（Blender 警告要在 VM 裡跑）；比 Sculta 重、設定較慢 | **現有場景工作：檢查、編輯、最佳化、材質、燈光、算圖**——也就是你目前的使用情境 |
| **社群 Blender MCP（`ahujasid/blender-mcp`）** | 類似 MCP＋資產庫／生成整合 | 資產下載、生成整合、Blender 3.0 起可用 | 第三方，部分產生器需要供應商金鑰／付費方案 | 從資產／生成模型組裝場景 |

關鍵區別：**Sculta 取代的是「把無介面 Blender 當幾何核心用」的那一塊，不是 Blender 這個場景／DCC 工具。** Repo 自己的界線說法：用 Sculta 建參數化幾何、跑 CSG／倒角／殼、驗證水密性／間隙、匯出 GLB／STEP／3MF／STL／OBJ／SVG／PNG 或交出 `.blend`；現有 `.blend` 場景、骨架／蒙皮、關鍵影格動畫、有機雕塑、貼圖繪製／貼圖烘焙、最終路徑追蹤算圖，交給 Blender／附屬工具。

來源：主要 repo＋語言參考（見上）；Blender MCP 比較：https://sumguy.com/blender-mcp-vs-headless-bpy/；https://visions.joaoqueiros.com/blog/blender-mcp-vs-headless-ai-automation-benchmark/；https://voyager.so/blog/blender-mcp

---

## 6. 適配評估——Blender MCP＋本地 LLM、RTX 5080，3D 場景最佳化

**適配：互補，不是即插即用的取代品。場景最佳化繼續走 Blender MCP；Sculta 並排加入，做零件產生／網格整理。**

為什麼適合：

- **本地 LLM：** GBNF 路線就是為此設計的——匯出 `sculta_pipe.gbnf`，用 llama.cpp / vLLM / XGrammar 限制取樣，本地模型每次輸出都是合法的 Sculta-Pipe。不需要大型前沿模型就能減少語法錯誤，而且約 485 個 token 的 `sculta spec` 放進 context 很便宜。MCP／CLI 也能接任何支援 MCP 的本地 Agent 框架。
- **便宜、平行、只用 CPU 的產生：** 本地 Agent 可以在毫秒內跑很多次 Sculta 運算，每次約 6–14 MB 記憶體，不動 GPU、也不動即時 Blender 場景——適合大量產生候選零件、變體或簡化版本，再把優勝者匯入。
- **交給 Blender 的具體路徑：** Sculta 匯出 GLB（Blender 原生可匯入），以及本地有 Blender 時經橋接匯出 `.blend`。所以：Sculta 產生／簡化零件 → GLB／`.blend` → Blender MCP（`execute_blender_code`、`get_objects_summary`、視窗截圖）放進場景、指派真實材質／貼圖、最佳化場景、在 RTX 5080 上打光／算圖。
- **直接服務「場景最佳化」的網格整理：** `load()` 既有 GLB／OBJ／STL → `decimate(ratio)`、`remesh(voxel_size)`、`smooth / flat`、`unwrap()` → 再匯出。這是 Sculta 唯一直接對上「場景最佳化」的能力（面數更少、拓撲更乾淨）——但只在單一網格層級，核心沒有場景層級的 LOD 管理、draw-call 合併、實例化或材質圖集（`sculta-ue` 的 UCX／UBX 碰撞殼、lightmap UV2 與自動 LOD 是計畫中的可選 crate）。

為什麼不能當取代品：

- **它不能最佳化現有的 Blender 場景：** 不能匯入 `.blend`、沒有場景圖／修改器／材質／燈光／相機編輯、沒有 Cycles／EEVEE 算圖、沒有視窗截圖。RTX 5080 對 Sculta 沒有任何幫助——它天生只用 CPU。
- **場景最佳化工作留在 Blender MCP：** 大規模簡化、合併、實例化、貼圖／材質清理、光照烘焙、截圖視覺驗證，都是 Blender 端的工作。
- **成熟度／信任：** 寫報告時才 7 天大、GPL-3.0-or-later、已知 `--strict` 對陣列有注意事項（§4）。用於正式場景工作時，把 Sculta 的輸出當成未受信任的輸入，在 Blender／trimesh 重新驗證（水密性、非流形邊、體積、比例／單位——預設是公尺，列印尺寸的零件要宣告 `units("mm")`）。

### 最簡單的試用方法（由易到難）

1. **零安裝煙霧測試（只需要 Node.js）：** 用 §2 的 5 行法蘭快速入門跑 `npx -y sculta-3d eval --strict --out flange.glb --render flange.png --draw flange.svg`。預期幾十毫秒內得到 GLB＋四視角 PNG＋SVG 藍圖（獨立重跑：Linux 上 47.8 毫秒，MoreLime2，2026 年 12 月 7 日）。不用 Blender、不用 GPU、不用安裝。
2. **在同一個客戶端設定裡，把它加成第二個 MCP 伺服器，並排在 Blender MCP 旁邊**（Claude Code 的 `.mcp.json`／Codex 的 MCP 設定）：保留現有的 `blender` 伺服器，加入 `"sculta": {"command": "npx", "args": ["-y", "-p", "sculta-3d", "sculta-mcp"]}`。請 Agent 做一個小零件並匯出 GLB，再經 Blender MCP 伺服器把那個 GLB 匯入 Blender。
3. **本地 LLM：** 用原生執行檔（`cargo build --release`，約 1.7 MB，比 WASM／npm 路徑延遲低）＋GBNF 文法（`npx sculta-3d spec --gbnf > sculta_pipe.gbnf`，`llama-cli`／`llama-server` 的 `--grammar-file`），或用 `SKILL.md`＋`sculta spec`＋`eval --strict`（結束碼 0／3 當作關卡）驅動 CLI。
4. **不要**用 Sculta 取代 Blender MCP 伺服器，也不要把整個現有 `.blend` 場景灌進 Sculta——它讀不了。

---

## 未能核實的事項

- **具名個人作者：** 只看得到 `wrong-nebula` 這個 GitHub 帳號／組織，README 沒有人名。
- **Issue #1 的修復狀態**（`--strict` 放過自相交陣列／零體積基本形）在 v0.4.6，以及 **800 個方塊組合中 64 個出錯的說法**（issue #190）——兩項都在 §4 標示，未獨立驗證。
- **STEP 匯出在真實 CAD 工具裡的品質**——MoreLime2 明確表示沒有檢查；README 稱已用 OpenCASCADE 8.0 驗證（作者說法）。
- **效能主張**（速度、token、通過率、100 場景矩陣）——只有作者自稱；只有快速入門被獨立重跑過。
- **附屬引擎**（Hullyeah、BoneDry、Jolteon、RootCause）——README 點名為可用／計畫中的引擎；本研究未驗證出貨狀態。
- **MCP token 預算**——README 寫 900，連接指南寫 721；**執行檔大小**——repo 描述寫 1.2 MB，README 正文寫原生約 1.7–1.8 MB。兩項差異都在 repo 自己的文件裡。
- 本研究**沒有安裝或執行 Sculta**（純網頁研究）；上述快速入門時間是 MoreLime2 的獨立重跑，不是本研究自己的。

## 來源

- 主要 repo（2026-12-09 讀取）：https://github.com/wrong-nebula/sculta
- 語言、單位與格式參考（2026-12-09 讀取）：https://github.com/wrong-nebula/sculta/blob/main/docs/reference/language-and-formats.md
- 連接 AI Agent——MCP／CLI／GBNF／沙箱（2026-12-09 讀取）：https://github.com/wrong-nebula/sculta/blob/main/docs/how-to/connect-ai-agents.md
- Roadmap（2026-12-09 讀取）：https://github.com/wrong-nebula/sculta/blob/main/ROADMAP.md
- 獨立評測 MoreLime2（最後驗證 2026 年 12 月 7 日）：https://www.morelime2.com/use-cases/forma
- HotRepo 摘要／限制（索引，2026-12-09 讀取）：https://hotrepo.ai/wrong-nebula/sculta
- GitHub Issue #1，`--strict` 陣列／零體積（索引）：https://github.com/wrong-nebula/sculta/issues/1
- Blender MCP 與無介面比較（索引）：https://sumguy.com/blender-mcp-vs-headless-bpy/
- Blender MCP 與無介面效能比較（索引）：https://visions.joaoqueiros.com/blog/blender-mcp-vs-headless-ai-automation-benchmark/
- Blender MCP 官方與社群版（索引）：https://voyager.so/blog/blender-mcp
- 未驗證的次要說法，64/800 方塊（索引）：https://www.shippingskool.com/videos/7983-stars-in-one-week-the-github-repos-blowing-up-SRDkKg_Lneo
- npm 套件（README 引用，未另外開啟）：https://www.npmjs.com/package/sculta-3d
