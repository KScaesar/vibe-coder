---
name: ui-by-example
description: 寫 E2E 測試或驗收前端介面之前，先讓 AI 打開真實瀏覽器當一次使用者探索流程、整理具體 UI 範例與異常發現，經人類確認預期行為後，再轉寫成確定性的 E2E 自動化測試腳本（Playwright、Cypress 等）。只要使用者要為網頁或前端功能寫 E2E／e2e test、Playwright test、Cypress、regression test、smoke test、dogfood／QA 這個頁面、驗收畫面互動、檢查頁面有沒有 bug，或說「幫我補這個頁面的測試」「把這個流程寫成自動化」「先幫我操作看看這頁有沒有問題」「這個流程我手動點過沒問題，幫我留個自動化」，都應使用本 skill——即使使用者沒提到「探索」，只要目標是已跑起來的前端頁面就先走本流程。邊界：動工前對齊需求規格用 spec-by-example；純粹操作網站（爬資料、填表、截圖）用 agent-browser；純單元測試或後端 API 測試不屬於本 skill。
---

# UI by Example

> **核心**：叫 AI 寫 E2E 測試之前，先叫它當一次真實使用者。

只讀程式碼寫 E2E，驗的是程式碼宣稱的行為，不是使用者實際碰到的行為：

| ❌ 只讀程式碼寫 E2E | ✅ 先當使用者探索再寫 E2E |
|---|---|
| 照程式寫 `click('#submit')`，測不到它其實被彈窗或 sticky footer 擋住 | 實際點一次，當場撞出遮擋、disabled 時序、載入延遲與真實阻礙 |
| 依元件 props 猜測畫面文案與流程，產出看似通過的假綠燈 | 記錄瀏覽器裡真實看到的按鈕、文案、錯誤回饋與頁面跳轉 |
| 把程式碼裡的現存 bug 當成「預期行為」直接寫進斷言 | 先把探索結果與疑點交給人拍板，只把確認過的預期鎖進 CI |

```
Stage 1: Explore（開瀏覽器當使用者操作，撞出真實行為與問題）
   ↓
Stage 2: Confirm（產出 UI 探索報告＋具體範例，停下來讓人確認）  ◀ 強制 Gate
   ↓
Stage 3: Codify（確認後才轉成確定性的 E2E 腳本並實際跑過）
```

若使用者只需要 UI 驗收或找出畫面問題，停在 Stage 2 即可；要補 E2E 測試時，通過 Stage 2 確認後再進入 Stage 3。

---

## 開始前

- **對齊入口資訊**（能從對話或 README 得知的不必多問）：目標 URL 與功能範圍、使用者角色與前置狀態（如登入帳號、購物車資料）、並確認目標非 production 或不會汙染真實外部服務。
- **黑箱優先（UI-first）**：探索的價值在於不被實作假設污染，因此 Stage 1 不先讀前端業務程式碼（元件、驗證邏輯、state、handler）。唯一例外是查詢啟動指令、port／URL、測試帳號或 seed data——拿到能開頁面的資訊就停手進瀏覽器；既有 E2E 測試目錄留到 Stage 3 才讀。
- **工具無關，且阻塞時停下來回報**：優先使用環境現有的瀏覽器工具（如 `agent-browser`、Playwright MCP、Browser DevTools 等）。若環境沒有瀏覽器工具、dev server 無法啟動或缺少登入帳號，停下來明確告知並協助排除——不要在沒開瀏覽器的情況下退回讀程式碼硬寫 E2E，因為那會讓使用者誤以為測試已經過真實介面驗證。

---

## Stage 1｜Explore（當一次真實使用者）

打開瀏覽器後，把自己當成第一次使用這個功能的人：

1. **先走完主要成功路徑（Happy Path）**：記錄每一步看到的畫面狀態、互動元素、實際回饋文案與跳轉。
2. **主動踩邊界與異常（Edge & Fail）**：走完 Happy Path 後，讀 [references/exploration-guide.md](references/exploration-guide.md) 第 1 節的 UI 探索檢查清單，逐項掃過相關維度（視覺與遮擋、時序與非同步、表單與輸入、導覽與狀態、權限與角色、回饋與底層訊號）。
3. **同步觀測底層訊號與元素語意**：留意 browser console error、失敗的 network request（4xx／5xx）與版面跳動；順手記下按鈕與欄位的 role、label 與可見文字，Stage 3 寫 locator 會用到。
4. **遇到可疑行為只記錄，不合理化也不順手改 code**：撞到怪現象（按鈕被遮、重整狀態遺失、console 噴錯）時原樣記進 Findings，不要幫系統找藉口，也不要順手修改前端程式碼——邊探索邊改會破壞原始現象的可重現性，也讓 Stage 2 的審閱範圍失焦。

---

## Stage 2｜Confirm（產出 UI 範例規格並停下來確認）★ Gate

瀏覽器裡看到的是「系統現在怎麼運作」，不是「產品應該怎麼運作」。**探索完後停下來交付報告，等使用者拍板再進入 Stage 3**，避免把現存 bug 固化成永久綠燈。

報告依以下 4 段產出（完整範本見 [references/exploration-guide.md](references/exploration-guide.md) 第 3 節）：

1. **探索摘要**：目標 URL、角色與前置狀態、視口大小、探索範圍、使用工具。
2. **發現與疑點（Findings & Anomalies）**：放最前面，讓審稿人一眼看見異常，編號為 `Finding-<n>`。分類為 `Bug／阻礙`、`行為待確認`、`Console／Network`，附重現步驟、實際現象與截圖或 log 摘要；若無異常也明確寫出。
3. **UI 範例清單（UI Examples）**：依畫面流程分組（`UI-<n>`），案例編號為 `UI-<n>.N<i>`（Normal）／`E<i>`（Edge）／`F<i>`（Fail）。操作欄寫使用者看得到的動作與文案（不寫 CSS selector），並依 [references/exploration-guide.md](references/exploration-guide.md) 第 2 節標註是否建議進 E2E（`[x]` 或 `[ ]`，標 `[ ]` 時簡述理由）：

| ID | 類型 | 前置狀態（Given） | 使用者操作（When） | 實際觀察結果（Observed） | 進 E2E |
|---|---|---|---|---|---|
| UI-1.N1 | Normal | 購物車有 $1,000 商品 | 輸入 `SAVE100` 並點「套用」 | 顯示折抵 $100，總額更新為 `$900` | [x] |
| UI-1.E2 | Edge | 尚未套用折扣碼 | 欄位留空直接點「套用」 | 按鈕維持 disabled，未送出請求 | [ ]（元件測試即可覆蓋） |

4. **確認問題（Decision Gate）**：向使用者確認 (1) Findings 哪些是 Bug、哪些是預期行為？(2) 範例清單與 `[x]`/`[ ]` 是否需增減？(3) 確認後要進入 Stage 3 轉寫 E2E，還是停在這份報告？

> 報告預設直接回覆在對話中審閱；若預計進入 Stage 3（或流程較長），可依專案習慣存成檔案（如 `docs/ui-examples/<feature>.md`）作為長期追溯來源。

---

## Stage 3｜Codify（確認後轉成確定性 E2E 腳本）

探索是一次性找出「該測什麼」；CI 裡應執行快速、便宜、確定性的自動化腳本，而不是每次跑 CI 都讓 AI 重新操作瀏覽器。獲得 Stage 2 確認後再執行：

1. **對齊專案既有 E2E 慣例**：此時才讀專案的 E2E 目錄、設定檔（如 `playwright.config.*`、`cypress.config.*`）、fixture 與 auth helper；若專案尚未建立 E2E 框架，先與使用者確認框架與放置位置。
2. **轉寫為穩定腳本**（對照範例見 [references/exploration-guide.md](references/exploration-guide.md) 第 3 節）：
   - **案例追溯**：測試名稱保留 Stage 2 ID（如 `UI-1.N1: ...`），失敗時能直接對回規格。
   - **使用者導向 Locator**：依序優先 `getByRole` → `getByLabel`／`getByPlaceholder` → `getByText` → `data-testid`，避開脆性 CSS class 與 DOM 階層。
   - **可觀察狀態等待**：依賴 auto-waiting 與明確 UI／網路條件（元素可見、loading 消失、URL 變更），不用固定 `waitForTimeout`／`sleep`。
   - **誠實前置與狀態隔離**：探索撞到的真實前置（例如首次造訪彈窗）用穩定 fixture 或明確步驟處理；每個測試彼此獨立、可重複執行。
   - **已知 Bug 處理**：Stage 2 定性為待修 Bug 的案例，標成 `test.fixme(...)`（或專案慣用的跳過註記），不為了讓測試變綠而把錯誤行為寫成斷言。
3. **實際執行驗證**：至少完整跑通一次這批新腳本；若失敗，區分是「腳本問題（locator／時序）」還是「抓到應用程式缺陷」，如實回報命令與結果。
