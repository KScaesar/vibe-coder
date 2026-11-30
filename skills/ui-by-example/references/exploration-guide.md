# UI Exploration Guide

SKILL.md 講流程與原則，這份提供探索檢查清單、E2E 納入準則，以及 Stage 2 到 Stage 3 的完整對照範例。

---

## 1. UI 探索檢查清單

走完 Happy Path 之後逐項掃描。不是每項都適用每個頁面，但每項問過一次，能大幅降低漏掉真實介面問題的機率。

### 視覺與遮擋（只看程式碼最容易漏掉的一類）
- 初次進頁是否有 Cookie Banner、公告彈窗、新手導覽、推廣 Modal 擋住主要操作按鈕？
- Sticky header / sticky footer / 浮動客服按鈕在捲動後是否蓋住輸入框或送出按鈕？
- 下拉選單、Tooltip、Datepicker 是否被父層 `overflow: hidden` 裁切或跑出視窗外？
- 長文字、多筆清單或窄視口下，按鈕是否被擠出畫面或重疊？

### 時序與非同步
- 頁面剛載入時（資料還在 fetch / skeleton 還在跑），立刻點擊按鈕會發生什麼事？
- 送出表單或執行變更操作時，按鈕是否變為 loading / disabled？快速連點兩次會不會重複送出？
- 搜尋欄或篩選條件快速連續輸入（debounce / race condition）時，最後顯示的是不是最新條件的結果？
- 操作完成後，Toast / 提示訊息是自動消失還是會一直停留？會不會擋住下一步操作？

### 表單與輸入
- 必填欄位全空直接送出：錯誤提示出現在哪裡？焦點（focus）有沒有移到錯誤欄位？
- 輸入前後空白、純空白、0、負數、超長字串、特殊字元或全形字元時如何處理？
- 驗證時機是 onBlur、onChange 還是 onSubmit？修正錯誤後提示是否即時消失？
- 按鍵盤 `Enter` 送出與用滑鼠點按鈕行為是否一致？按 `Esc` 能否關閉彈窗？

### 導覽與狀態
- 操作到一半或完成後按重新整理（F5）：狀態有保留、回到初始、還是畫面壞掉？
- 按瀏覽器「上一頁／下一頁」：資料與捲動位置是否正常，會不會重新觸發送出？
- 取消操作（點取消／關閉 Modal）後再打開：上一次輸入的草稿是清乾淨還是殘留？

### 權限與角色
- 未登入或 session 過期時直接貼入頁面的 deep link：是否正確導向登入頁，且登入後導回原頁？
- 低權限角色（如 Viewer）進入頁面時，不可執行的操作按鈕是隱藏、disabled，還是點了才噴錯？
- 跨帳號或無權限存取他人資源 URL 時，畫面是否有清楚的 403／404 提示而非卡在無限 loading？

### 回饋與底層訊號
- 資料為空時（Empty State）是否有合理提示與引導，而不是一片空白？
- 觸發失敗情境（無效輸入、資源不存在、後端錯誤）時，使用者看得懂發生什麼事、知道怎麼修正嗎？
- 整個過程打開 Console 與 Network 觀察：有沒有未捕獲的 JS Error、hydration warning、靜默失敗的 4xx／5xx 請求？

---

## 2. E2E 納入準則（決定 `[x]` 或 `[ ]`）

探索的目的是**全面看見風險**，但 E2E 測試的目的是**用可維護的成本守護核心使用者旅程**。把探索到的所有細節全塞進 E2E，只會讓 CI 變慢、變脆、最後沒人想看紅燈。

| 建議納入 E2E `[x]` | 建議不進 E2E `[ ]`（改由其他層處理） |
|---|---|
| 核心商業價值路徑（登入、下單、付款、建立核心資源） | 純欄位格式細節（例如多種 email regex 變化 → unit / component test） |
| 跨頁面、跨元件與前後端串接的真實狀態流轉（套用折扣後重整仍保留） | 純視覺微調（字體大小、色碼、間距 → 人工或視覺回歸工具） |
| 探索時實際撞過、且容易回歸的高風險互動（彈窗遮擋後的完整結帳流程） | 極難穩定重現的微秒級時序問題（元件測試 mock timer 或後端冪等測試） |
| 關鍵失敗路徑的端對端回饋（無效折扣碼不扣款且顯示清楚錯誤） | 依賴不可控外部第三方服務的邊界（例如真實銀行 OTP 畫面） |

在 Stage 2 標 `[ ]` 時，順手用半句話註明改由哪一層覆蓋，讓審稿人一眼就能決定要不要改勾 `[x]`。

---

## 3. 完整範例：結帳頁套用折扣碼

> 範例領域（結帳折扣碼）僅作格式說明，這套結構適用任何網頁功能（表單、後台 CRUD、搜尋篩選、權限設定等）。

### Stage 2 輸出範本

```markdown
## 1. 探索摘要

- **Target URL**: `http://localhost:3000/checkout`
- **Preconditions**: 已登入一般會員 `demo@example.com`，購物車內含 1 件商品（售價 $1,000）
- **Viewport**: Desktop 1280×800
- **Scope**: 結帳頁折扣碼輸入、套用、移除、重整與異常輸入流程
- **Tool**: `agent-browser`

## 2. 發現與疑點（Findings & Anomalies）

| ID | 類型 | 位置／步驟 | 實際現象 | 建議處置 |
|---|---|---|---|---|
| Finding-1 | Bug／阻礙 | 首次進入 `/checkout` | 底部 Cookie Banner 遮住「前往付款」按鈕，未先點「接受」會點擊失敗（附截圖 `checkout-banner.png`） | 確認是否修版面；若維持現狀，E2E fixture 預先帶入已同意 cookie |
| Finding-2 | 行為待確認 | 輸入無效折扣碼 `NOPE999` 並點「套用」 | 畫面僅顯示紅色「錯誤」，未說明原因且輸入框被清空 | 確認預期錯誤文案，以及是否為待修 Bug |
| Finding-3 | Console／Network | 載入 `/checkout` 時 | `GET /api/coupons/recommended` 回傳 404，console 出現未處理 rejection | 確認是否為本地缺 seed data 或真實缺陷 |

## 3. UI 範例清單

### UI-1｜結帳頁套用與管理折扣碼

| ID | 類型 | 前置狀態（Given） | 使用者操作（When） | 實際觀察結果（Observed） | 進 E2E |
|---|---|---|---|---|---|
| UI-1.N1 | Normal | 購物車有 $1,000 商品，尚未套用折扣碼 | 在「折扣碼」欄輸入 `SAVE100` 並點「套用」 | 出現「已套用 SAVE100（-$100）」標籤，應付總額更新為 `$900` | [x] |
| UI-1.N2 | Normal | 已套用 `SAVE100`（總額 `$900`） | 點折扣碼標籤旁的「移除」按鈕 | 折扣標籤消失，應付總額恢復為 `$1,000` | [x] |
| UI-1.E1 | Edge | 已套用 `SAVE100`（總額 `$900`） | 重新整理頁面（F5） | 頁面重載後仍顯示 `SAVE100` 標籤與總額 `$900` | [x] |
| UI-1.E2 | Edge | 尚未套用折扣碼 | 欄位留空直接點「套用」 | 按鈕為 disabled，無法送出請求 | [ ]（元件測試即可覆蓋） |
| UI-1.F1 | Fail | 尚未套用折扣碼 | 輸入無效折扣碼 `NOPE999` 並點「套用」 | 顯示錯誤提示「錯誤」（見 Finding-2），總額維持 `$1,000` | [x]（待確認 Finding-2 預期文案） |

## 4. 確認問題

1. **Finding-1（Cookie Banner 遮擋）**：這是預期要先關閉 Banner，還是前端版面 Bug？
2. **Finding-2（無效折扣碼只顯示「錯誤」）**：這是既有 Bug（應改顯示「折扣碼無效」），還是接受現況？
3. **Finding-3（推薦折扣碼 404）**：是測試環境缺資料還是要修的缺陷？
4. **範例清單**：`UI-1.N1`、`UI-1.N2`、`UI-1.E1`、`UI-1.F1` 納入 E2E 可以嗎？確認後要不要進入 Stage 3 轉成 Playwright 測試腳本？
```

---

### Stage 3 轉寫對照

> 假設使用者回覆：「Finding-1 用 fixture 預先帶已同意 cookie 就好；Finding-2 是已知 Bug，之後會改成『折扣碼無效』，先標 `test.fixme`；Finding-3 是本地缺 seed；其餘照勾選轉成 Playwright 腳本。」

```ts
import { test, expect } from '@playwright/test';

test.describe('UI-1: 結帳頁套用與管理折扣碼', () => {
  test.beforeEach(async ({ context, page }) => {
    // Stage 2 Finding-1: 預先寫入已同意 cookie（避免用非 auto-wait 的 if (isVisible()) 造成 flaky）
    await context.addCookies([
      { name: 'cookie_consent', value: 'accepted', url: 'http://localhost:3000' },
    ]);
    await page.goto('/checkout');
  });

  test('UI-1.N1: 套用有效折扣碼應折抵金額並更新應付總額', async ({ page }) => {
    await page.getByLabel('折扣碼').fill('SAVE100');
    await page.getByRole('button', { name: '套用' }).click();

    await expect(page.getByText('已套用 SAVE100（-$100）')).toBeVisible();
    await expect(page.getByTestId('order-total')).toHaveText('$900');
  });

  test('UI-1.N2: 移除已套用的折扣碼應恢復原總額', async ({ page }) => {
    await page.getByLabel('折扣碼').fill('SAVE100');
    await page.getByRole('button', { name: '套用' }).click();
    await expect(page.getByTestId('order-total')).toHaveText('$900');

    await page.getByRole('button', { name: '移除' }).click();

    await expect(page.getByText('已套用 SAVE100（-$100）')).toBeHidden();
    await expect(page.getByTestId('order-total')).toHaveText('$1,000');
  });

  test('UI-1.E1: 重新整理頁面後應保留已套用的折扣狀態', async ({ page }) => {
    await page.getByLabel('折扣碼').fill('SAVE100');
    await page.getByRole('button', { name: '套用' }).click();
    await expect(page.getByTestId('order-total')).toHaveText('$900');

    await page.reload();

    await expect(page.getByText('已套用 SAVE100（-$100）')).toBeVisible();
    await expect(page.getByTestId('order-total')).toHaveText('$900');
  });

  // Stage 2 Finding-2: 已知 Bug，目前僅顯示「錯誤」，待修為「折扣碼無效」後移除 fixme
  test.fixme('UI-1.F1: 輸入無效折扣碼應顯示明確錯誤且維持原總額', async ({ page }) => {
    await page.getByLabel('折扣碼').fill('NOPE999');
    await page.getByRole('button', { name: '套用' }).click();

    await expect(page.getByRole('alert')).toHaveText('折扣碼無效');
    await expect(page.getByTestId('order-total')).toHaveText('$1,000');
  });
});
```
