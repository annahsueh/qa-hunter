# QA Hunter 使用說明書 🎯
> 給第一次使用的人看的完整指南

---

## QA Hunter 是什麼？

QA Hunter 是一個 Claude skill，讓你只要提供三樣東西：
- Figma 設計稿連結（沒有的話，改用規格文件內的設計草稿）
- Notion 規格文件連結
- 要測試的網頁網址

Claude 就會自動：
1. 讀懂規格和設計
2. 列出完整測試項目
3. 用瀏覽器逐項驗收
4. 需要 DB 資料時給你 SQL
5. 把結果和截圖寫回 Notion
6. 工程師修好後幫你複測並更新報告

---

## 使用前準備

### 必要條件

**1. Claude in Chrome 擴充套件**

用來讓 Claude 控制你的瀏覽器進行測試。

安裝步驟：
1. 打開 Chrome，前往 [Chrome 線上應用程式商店](https://chromewebstore.google.com/)
2. 搜尋「Claude in Chrome」
3. 點「加到 Chrome」→「新增擴充功能」
4. 點右上角拼圖圖示 → 找到 Claude → 用你的 **Claude 訂閱帳號**登入

> ⚠️ 重要：擴充套件要用你的 Claude 付費帳號登入，不需要跟 Chrome 設定檔的帳號一樣。

**2. Sequel Ace（如果需要調整 DB）**

部分測試情境需要調整資料庫資料，建議安裝 [Sequel Ace](https://sequel-ace.com/)（免費的 MySQL GUI）。

**3. 確認測試環境**
- 測試網址使用 UAT 或 Staging 環境，不要用正式站
- 準備好測試帳號，並填在 PRD 的測試資料表；功能會依身分顯示不同畫面時，每種身分準備一個（例：非會員、試閱中、付費會員）
- 有「限領 1 次」的功能時，建議多準備一個備用帳號，領過就看不到未領的畫面了

---

## 如何啟動

在 Claude Code 聊天框輸入：

```
幫我 QA 驗收這個功能：
- Figma：https://www.figma.com/design/...（沒有就寫「設計草稿在 PRD 內」）
- 規格：https://www.notion.so/...
- 網址：https://web-uat.yoursite.com/feature
```

或者更簡單：

```
qa-hunter
Figma：[連結]
Notion：[連結]
測試網址：[連結]
```

---

## 完整測試流程說明

### Phase 1：讀懂規格與設計（約 2-3 分鐘）

Claude 會自動：
- 讀取 Notion 規格，摘取功能邏輯、UI 文案、數字邊界
- 從 Figma 截取各狀態畫面
- 產出**完整測試清單**，每個功能區塊都包含四種測試類型：

| 類型 | 在測什麼 |
|------|---------|
| 📐 UI 測試 | 文案、顏色、排版、各種視覺狀態 |
| ⚙️ 功能測試 | 按鈕行為、流程、資料顯示 |
| 🔲 邊界測試 | 0值、最大值、時間邊界、空狀態 |
| 🚫 負面測試 | 未登入、重複操作、錯誤處理 |

編號依**功能區塊**排：A 區塊是 `A-01`、`A-02`，B 區塊是 `B-01`、`B-02`，一律兩位數。

你可以在這個階段確認測試範圍是否正確。

---

### Phase 2：瀏覽器測試（主要測試階段）

Claude 會連接你的 Chrome 瀏覽器，逐項驗收。

**你需要做的事：**

1. 確保 Chrome 已開啟，且 Claude in Chrome 擴充套件已登入
2. 把要測試的頁面開在 Chrome 裡
3. 看著 Claude 操作，隨時可以打斷並說「這個有問題」

**遇到需要 DB 資料時：**

Claude 會暫停測試，給你四段 SQL：**備份 → 修改 → 確認 → 還原**。Claude 只寫語法，由你在 UAT 執行。

你只需要：
1. 打開 Sequel Ace
2. 先跑「備份」並截圖，保留原本的值
3. 跑「修改」，看影響列數是否和 Claude 說的一樣（一次只選取一段執行）
4. 跑「確認」，跟 Claude 說「改好了」
5. Claude 繼續測試；測完後跑「還原」

**要測「第 N 天」的畫面時：** 直接說「給我第 7 天的 SQL」，Claude 會給填好日期的語法。隔天再測要重新拿一次，因為日期會變。

**限領 1 次的功能：** Claude 會把領取、兌換放到最後。如果還有未領的畫面在等工程師修，跟 Claude 說「先不要領」。

---

### Phase 3：寫回 Notion 報告（約 3-5 分鐘）

測試完成後，Claude 會在 PRD 頁面下**複製 QA Home 的「🧪 Test Case 範本」當報告頁**（格式跟 prd-to-testcase 產出的測項一致）：

**上半部：摘要**——測試日期、環境、Pass／Fail／Suspend／Cancel／N/A 統計、❌ Fail 彙整與 Fail 截圖、🔄 規格調整與複測（有改規格時）、⏸️ Suspend（待確認）、🚫 討論後不調整、⏭️ 本次不測、📊 埋點觀察、💡 優化建議、📝 測試備註。

**下半部：inline 測試結果表格**，9 欄固定順序：

| 欄位 | 內容 |
|------|------|
| 測試項目 | `A-01｜一句話情境`（兩位數編號） |
| 類別 | 功能區塊（例：`A｜顯示範圍`） |
| 平台 | Web／mWeb／App／All |
| 前置條件 | 身分＋狀態 |
| 預期結果 | PRD 文案逐字照抄 |
| 測試資料 | 測試帳號、文章 key、視窗寬度… |
| 結果 | Pass／Fail／Suspend（待確認）／N/A（未測）／Cancel |
| 備註 | Fail／Suspend 寫「實際：…」；未測寫【未測】＋人工步驟；Cancel 寫原因 |
| 檔案 | 測試截圖 |

**截圖**：每個測項都會存證截圖到 `~/Desktop/qa-hunter/[功能]-[日期]/`，檔名對應測項編號，過程截圖另存在 `_全部過程截圖/`。Claude 會直接用 Notion API 上傳到「檔案」欄；失敗才會請你手動拖曳。

**通過項目**：若你要求，Claude 會把通過的項目整理成表格寫回 PRD，編號與報告一致。

**重點**：所有測試項目都會出現，即使是「未測」或「不調整」也會列出並說明原因，不會漏項。

---

### 複測與收尾

| 你說 | Claude 會做 |
|------|------------|
| 「工程師改好了，幫我複測」 | 重新整理確認畫面真的更新，再改結果、統計並補截圖 |
| 「這項討論後不用改」 | 改成 Cancel，備註寫【討論後不調整】，保留該列 |
| 「這項不用測」 | 改成 Cancel，備註寫【本次不測】和沒驗證到的內容 |
| 「我自己測完了」＋截圖 | 依截圖更新結果；沒看到的部分標 Suspend 請你確認 |

---

## DB 操作常識

### 為什麼需要改 DB？

有些測試情境無法在畫面上操作（例如：上週累積簽到 7 天、帳號有特定金額點數），只能直接修改資料庫來製造測試資料。

### 安全守則

| 做 | 不做 |
|----|------|
| 每個 SQL 都加 WHERE 條件 | 不下沒有 WHERE 的 UPDATE/DELETE |
| 修改前先 SELECT 備份並截圖 | 不在正式站執行 |
| 能用 UPDATE 就不用 DELETE；一定要刪時先備份 | 不亂改別人的帳號資料 |
| 測完把資料還原 | 不一次選取多段 SQL 執行 |

### 常用 SQL 範本

**查看某會員本週簽到紀錄：**
```sql
SELECT id, times, checkin_date, checkin_type
FROM `daily_checkin`
WHERE `member_id` = '[member_id]'
  AND `checkin_date` BETWEEN '[週一]' AND '[週日]'
ORDER BY `checkin_date`;
```

**移動簽到日期（釋放今天讓你可以再簽）：**
```sql
UPDATE `daily_checkin`
SET `checkin_date` = '[新日期]'
WHERE `member_id` = '[member_id]'
  AND `checkin_date` = '[今天]';
```

**清除本週紀錄（重置測試）：**
```sql
DELETE FROM `daily_checkin`
WHERE `member_id` = '[member_id]'
  AND `checkin_date` BETWEEN '[週一]' AND '[週日]';
```

**設定跨週獎勵（模擬上週達標）：**
```sql
UPDATE `checkin_award`
SET `ca_id` = '[新UUID]',        -- 一定要換新 ca_id，否則領獎會報錯
    `checkin_times` = '[天數]',   -- 3、5、或 7
    `points` = '[點數]',          -- 50、100、或 300
    `receive_time` = NULL,        -- NULL = 尚未領取 = 按鈕會出現
    `expire_time` = '[週日 23:59:59]'
WHERE `member_id` = '[member_id]'
  AND `data_type` = 'week'
  AND `week` = '[YYYYWW]';       -- 上週的週次，例如 202620
```

> ⚠️ `checkin_award` 的 (member_id + data_type + week) 是唯一索引，同一週只能有一筆，所以只能 UPDATE，不能 INSERT 新的。

---

## 常見問題

### Q：Claude 說「無法連接瀏覽器」？
確認 Claude in Chrome 擴充套件已安裝且登入。登入後重新整理 Claude Code 頁面再試一次。

### Q：瀏覽器連上了但 Claude 說「無法截圖」？
在 Chrome 的擴充套件頁面，確認 Claude in Chrome 已取得「在所有網站上讀取及變更你的所有資料」的權限，或手動允許測試網站的存取。

### Q：SQL 執行後回到網頁還是沒變化？
1. 強制重新整理頁面（Cmd+Shift+R），確保瀏覽器沒有快取舊資料
2. 確認「修改」那段的影響列數不是 0
3. 還是沒變的話，可能是**每日排程**才會更新的功能（例如會員貼標、發券），請工程師在 UAT 手動跑一次再測

### Q：已經領取了，可以把日期改回去重測「未領」畫面嗎？
通常不行，領取紀錄還在。請換一個還沒領過的帳號。

### Q：`checkin_award` UPDATE 後領取還是報錯？
確認 `ca_id` 有換成新的值。舊的 `ca_id` 可能已被系統標記為「已處理」，必須換新才有效。

### Q：想重置帳號重頭測試怎麼做？
```sql
-- 刪除本週所有簽到
DELETE FROM `daily_checkin`
WHERE `member_id` = '[member_id]'
  AND `checkin_date` BETWEEN '[週一]' AND '[週日]';

-- 重置跨週獎勵（設為未領取）
UPDATE `checkin_award`
SET `receive_time` = NULL
WHERE `member_id` = '[member_id]'
  AND `week` = '[YYYYWW]';
```

---

## 週次計算速查

| 概念 | 說明 | 範例 |
|------|------|------|
| 週次格式 | YYYYWW（ISO week number） | 2026年第21週 = `202621` |
| 本週範圍 | 週一 ~ 週日 | 5/18（一）~ 5/24（日） |
| 查本週週次 | `SELECT YEARWEEK(NOW(), 1)` | 返回 `202621` |
| 查上週週次 | `SELECT YEARWEEK(NOW() - INTERVAL 7 DAY, 1)` | 返回 `202620` |

---

## 測試結果代號說明

| 代號 | 意思 | 後續動作 |
|------|------|---------|
| Pass | 符合規格與設計 | 無需處理 |
| Fail | 與規格或設計不符 | 回報工程師，等修復後複測 |
| Suspend | 待確認：不確定是 bug 還是規格問題，或還缺資訊 | 詢問 PM / 工程師釐清 |
| Cancel | 討論後不調整，或本次不測 | 無需處理，原因寫在備註 |
| N/A | 未測：需要 DB 設定或特殊條件 | 依備註的人工步驟補測 |

---

*QA Hunter v1.1 — 讓找 bug 變成一種樂趣 🎯*
