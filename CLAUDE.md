# PTT 看板巡邏操作手冊

用 PTT MCP (`mcp__PTT__*`) 巡邏看板：逐篇比對板規＋通用規則，找出違規、產報告、
(經板主授權後) 執行處置並發公告。本檔自足，直接照做即可。

## 觸發

使用者輸入「巡 <板名>」(例如 `巡 give`)。

## 核心原則

- **預設只產報告，不做任何寫入**。刪文/推文/水桶/站內信/發文一律要「使用者是該板板主且明確要求」，並逐項確認後才執行。
- **逐篇讀完整內文＋推噓** (`get_post` 帶 `comments`)，**不要用 `query=True`** (那只有 metadata)。不外包 subagent，自己讀。
- 增量巡邏用**時間水位** (`last_time` + `last_aid`)，不用 index 當界標 (刪文會讓 index 位移)。
- PTT 同帳號單一連線，巡邏期間別開其它 PTT session。

## 紀錄檔 `records/<板名>.json`

每板一檔，持久化增量狀態。格式：

```json
{
  "board": "give",
  "moderators": ["janice001"],
  "rules": "板規全文或關鍵可罰條款摘要，或標註以站規為準",
  "rules_source": "置底 vX 公告 aid ... | PTT站規(通用rubric)",
  "watermark": {"last_index": 80116, "last_time": "Thu Jul  2 22:48:33 2026", "last_aid": "1gHdf3A2"},
  "precedents": {
    "updated_at": "2026/07/02",
    "rulings": [
      {"pattern": "同型違規描述", "rule": "板規條款", "severity": "高|中|低", "disposition": "慣用處置", "count": 9, "examples": ["aid1", "aid2"]}
    ],
    "rule_revision_candidates": [
      {"issue": "屢見/邊緣問題", "count": 4, "suggestion": "板規或發文模板修訂建議"}
    ]
  },
  "scans": [
    {
      "scanned_at": "2026/07/02",
      "range": "80093-80116",
      "checked": 22,
      "note": "本次摘要與處置紀錄",
      "violation_count": 11,
      "violations": [
        {"index":80094,"aid":"...","title":"...","author":"...","types":["..."],"severity":"高|中|低","rule":"板規條款","evidence":"原文摘錄","action":"待裁量 | 已刪文(日期) | 已板主箭頭推文提醒(日期)"}
      ]
    }
  ]
}
```

`scans` 最新的放最前面。`records/` 不存在就用 Write 建立。

## 巡邏步驟

1. **讀紀錄** `records/<板名>.json`：取 `watermark`、`rules`、`moderators`、`precedents`。不存在就新建 (watermark 視為空、precedents 視為空)。
2. **登入並確認板主身分** `mcp__PTT__login()` (無參數)。失敗就停、回報。登入帳號即註冊 MCP 用的 `PTT_ID` (不確定就問使用者)。**先對照該板 `moderators`** (紀錄檔已存就直接用；否則呼叫 `get_board_info(board)` 取得) 確認登入帳號在名單內：
   - 在名單 → 可在授權後執行處置。
   - 不在名單 → **只產報告、全程不做任何寫入** (刪文/推文/水桶/發文都不做)，並在報告註明「登入帳號非本板板主，僅供板主參考」。
3. **取板規** (紀錄裡沒有或要更新時)：
   - `get_board_rules(board)` → 回一段指示 (不含板規本文)。
   - `get_bottom_post_list(board)` 取置底文，找標題含「板規/版規/公告」者。
   - `get_post(board, aid=...)` 讀其內容，摘要關鍵可罰條款存進 `rules`。
   - `get_board_info(board, get_post_types=True)` 取 `post_kind_list` (標題分類清單，檢查格式用)。
   - 找不到板規 → `rules_source` 記 `PTT站規(通用rubric)`，用下方通用規則判定並在報告註明。
4. **取最新編號** `get_newest_index(index_type="BOARD", board=...)` → `N`。
5. **定範圍**：
   - 無 watermark(第一次)：只掃最近 K 篇 (預設 20)，`max(1, N-K+1)`～`N`。
   - 有 watermark：**從 `N` 往回逐篇掃**，停掃以**記錄的時間水位**為準：讀到 `time < last_time` 或 `aid == last_aid` 即停。`last_time` 是上次存進 JSON 的值，不依賴那篇文章還在，**標的文被刪也照樣能判斷**；`aid == last_aid` 只是精準命中的加分 (命不中就靠時間)。用 `<` 而非 `<=`：PTT 時間只到分鐘，同分鐘可能多篇，`<` 會掃完同分鐘 (最多重掃幾篇、無害) 才停，不漏文。不用 `last_index+1` 往前掃 (水位前刪文會使 index 位移、漏文)；`last_index` 僅參考。安全上限往回 200 篇；單次建議 ≤ 30 篇，超過分批先確認。
6. **逐篇讀取** `get_post(board, index=i)` 帶 `comments`。`post_status` 非 `EXISTS` (自刪/刪除) → 跳過並記一行。
7. **判定違規**：標題＋內文＋推噓文，逐項對照「該板板規 + 下方通用規則 + `precedents.rulings`(過往判例)」。每篇標：違規類型、嚴重度(高/中/低)、違反條款、證據(原文摘錄)、建議處置。**同型違規比照判例的嚴重度與處置**，維持一致；偏離判例要說明理由。
8. **產報告**：
   - 第一行摘要：板名、範圍 (index A–B、共 N 篇含推噓)、板規來源、自刪 X 篇、違規 Y 篇(高/中/低數)、正常 Z 篇。
   - 違規總表：# index｜標題｜作者｜違規類型｜嚴重｜條款。
   - 重點說明：逐條展開較嚴重者的證據與建議。正常文只給數量、不逐列。
9. **更新紀錄**：`watermark` 更新為**最新一篇存活文**的 `last_time/last_aid` (`last_index` 記其 index)；若 index=N 那篇已自刪 (`post_status` 非 `EXISTS`、無 time/aid)，往回取第一篇存活文。本次 scan append 到 `scans` 最前面。
   **更新 `precedents`**：本次每筆違規歸入對應 `rulings[].pattern` → `count += 1`、補進 `examples`(留最新幾個即可)；新型違規新增一筆 ruling。反覆出現或處於灰色地帶者，加/更新 `rule_revision_candidates`。寫回檔案。

## 通用違規規則 (無板規時的判定基準，有板規則兩者併用)

**標題**：缺 `[分類]` 標籤或分類錯誤；標題空白/亂碼/與內容不符；農場標題、騙點閱。
**內文**：過短或無實質內容 (只有「.」「補」等)；純貼連結無說明；注音文/火星文/亂碼；複製貼上洗版；跨板轉貼未說明。
**行為**：人身攻擊/謾罵/歧視/仇恨；引戰挑釁；非政治板政治文；廣告/業配/拉票/帶風向；同作者短時間重複或相似發文(洗文)；洩漏個資(肉搜)；未滿18禁內容/未過齡板；賭博/詐騙/違法交易。
**推噓文**：推文人身攻擊；洗推；ID-pa(指名嗆人)；暴雷未防雷。
**板規特定條款**：逐條對照該板板規。

## 判例累積與板規修訂

原始判決逐筆留在 `scans[].violations[]`，不會清除；`precedents` 是它的**滾動彙總**，讓判斷越用越一致、也當修規依據。

- **`rulings`**：同型違規 → 慣用嚴重度＋處置＋累計次數＋近例 aid。巡邏時 (步驟 7) 先讀，新案比照歷史裁量，避免今天刪、明天放的雙標；要偏離就在報告說明理由。
- **`rule_revision_candidates`**：反覆違規或規則講不清的灰色地帶 (例：新增條款後仍屢犯、模板欄位常漏填)，累積成給板主的板規/發文模板修訂建議，附出現次數佐證。
- 每次巡邏後 (步驟 9) 更新兩者。板主要調板規時，直接看這份彙總 + `scans` 佐證即可。

## 板主處置 (需授權，逐項確認後才執行)

**前提**：登入帳號必須在該板 `moderators` 名單中 (見步驟 2)；不在名單一律不執行。
只有使用者是該板板主且明確要求時才做；執行前把動作與對象逐項列出、取得確認。

| 動作 | 工具 | 備註 |
| --- | --- | --- |
| 刪文 | `del_post(board, aid=...)` | 用 aid 定位避免 index 位移；不可逆 |
| 箭頭/推/噓提醒 | `comment(board, aid, comment_type="ARROW", content=...)` | 逐篇送出，避免 `NO_FAST_COMMENT` 間隔過短 |
| 水桶(禁言) | `bucket(board, ptt_id, bucket_days, reason)` | |
| 站內信 | `mail(ptt_id, title, content)` | |

處置後把每篇 `violations[].action` 改成「已刪文(日期) / 已板主箭頭推文提醒(日期)」，並更新該 scan 的 `note`。

## 發布公告 (選用，需確認)

1. 擬草稿給使用者看，**先不發**。
2. 取分類：`get_board_info(board, get_post_types=True)` → `post_kind_list`；`title_index` 由 1 起算，系統會自動加 `[分類]`，**標題不要自己再打一次分類**。
3. 使用者確認後 `post(board, title_index, title, content)` (`sign_file` 預設 "0")。
4. 在該 scan 的 `note` 記一行「已發布 [公告] ... (日期)」。

## 錯誤處理

| 狀況 | 處理 |
| --- | --- |
| `mcp__PTT__*` 不存在 | MCP 未註冊，提示註冊 PTT MCP server 並重啟 Claude Code。 |
| 登入失敗 / 重複登入 | 帳密錯或其它 PTT session 佔線，關掉其它 session 再試。 |
| 找不到板規 | 改用通用規則，報告註明「僅依通用規則判定」。 |
| 某 index 讀取失敗 | 多為刪除文，跳過並記一行。 |
| 範圍過大 | 單次 ≤ 30 篇，分批並先確認。 |
| `records/` 不存在 | 用 Write 建立後再寫。 |
