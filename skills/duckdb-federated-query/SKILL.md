---
name: duckdb-federated-query
description: 用 DuckDB 當協調節點，ATTACH 遠端 PostgreSQL／MySQL 做跨來源聯邦查詢，重點在縮小傳輸量、保護線上庫與憑證安全。使用者提到 DuckDB ATTACH、跨庫 JOIN、postgres_query／mysql_query、把 PG 和 MySQL 的資料合起來查、拿線上庫資料跟本機 Parquet／CSV JOIN、在本機對線上庫做 ad-hoc 分析，或問「這種查詢會不會拖垮 DB」時使用；即使沒說「聯邦查詢」，只要意圖是用 DuckDB 直接讀遠端資料庫並與其他來源合併就適用。不適用於：只有本機檔案的 DuckDB 分析、建置正式 ETL pipeline、單一資料庫內部的 SQL 調校。
---

# DuckDB 跨庫聯邦查詢

DuckDB 可以 `ATTACH` 遠端資料庫，再用一條 SQL 和其他來源 `JOIN`。代價是：**跨來源 JOIN 一定在本機做，資料一定會拉回本機**。目標是讓每條查詢「先在遠端縮小，再傳回本機」，同時不拖垮線上庫、不洩漏憑證。

語法以 DuckDB 2.0 官方文件為準；使用者版本較舊時，先確認設定或函式是否存在。

## 資料流

```text
[遠端 DB A] --(Projection / Filter / 遠端聚合)--> ┐
                                                  ├──> [本機 DuckDB：Hash Join / spill to disk]
[遠端 DB B] --(Projection / Filter / 遠端聚合)--> ┘
```

- `ATTACH` 只建立連線、讀 metadata，不搬資料；執行查詢時才傳輸。
- 一般 `ATTACH` 查詢只會自動下推用到的欄位（projection）和可轉譯的 `WHERE`（filter）。要讓聚合或同庫 JOIN 在遠端先做完，得自己用透傳函式（步驟 3）。
- PostgreSQL 另有 `CONNECT pg;` 把整個 session 導向遠端執行（`DISCONNECT` 回本機），適合只查單一 PG 庫的情境；跨來源 JOIN 不適用。

## 工作流程

替使用者寫或審查聯邦查詢時，依序處理：

### 1. 先判斷該不該直接聯邦查詢

| 維度 | 適合直接聯邦查詢 | 改走落地快取或 ETL |
| --- | --- | --- |
| 查詢頻率 | 一次性、低頻 ad-hoc 查核 | 排程報表、BI dashboard |
| 資料量 | 遠端過濾後是小結果集 | 千萬列以上的全表跨庫 JOIN |
| 來源 | Read replica、低負載測試庫 | 高併發線上 OLTP 主庫 |

落在右欄時，先告訴使用者風險並建議替代方案（步驟 5），不要只是照寫。

### 2. 用 secret 管憑證，雙層唯讀

```sql
INSTALL postgres; LOAD postgres;

CREATE SECRET pg_orders (            -- 預設 temporary，只活在本 session
    TYPE postgres,
    HOST 'replica.internal', PORT 5432,
    DATABASE 'orders', USER 'analyst', PASSWORD '...'
);

ATTACH '' AS pg (TYPE postgres, SECRET pg_orders, READ_ONLY, SCHEMA 'public');
```

- **連線字串不放密碼**：連線失敗時，錯誤訊息可能印出完整連線字串（含密碼），留在終端、log 與對話紀錄。兩種做法擇一，不要混用：
  - **secret**：密碼寫在 `CREATE SECRET` 的 `PASSWORD`（如上）。含密碼的 init script 不要存進版控。
  - **環境變數**：PG 用 `PGPASSWORD`（libpq），MySQL 用 `MYSQL_PWD`。不建 secret，`ATTACH` 連線字串只放非機密欄位，例如 `ATTACH 'host=... dbname=... user=...' AS pg (TYPE postgres, READ_ONLY)`，密碼由 extension 從環境變數讀。官方文件沒有說明「secret 省略 `PASSWORD` 時會不會改讀環境變數」，所以不要寫成這種組合。
- **雙層唯讀**：`READ_ONLY` 擋的是 DuckDB 這一層的修改（DuckDB 預設 `READ_WRITE`）；真正的防線是遠端用唯讀帳號，因為透傳函式的 SQL 是遠端直接執行的。
- **`SCHEMA`**（僅 postgres）：表很多的庫只掛需要的 schema，縮短 metadata 載入。
- **MySQL**：把 `TYPE postgres` 換成 `TYPE mysql`，資料庫寫在 secret 的 `DATABASE`；要換庫可用 `ATTACH 'database=other_db' ...` 覆寫。
- **SQLite**：本機檔案，不需 secret；仍加 `READ_ONLY`，避免和正在寫入該檔的應用程式搶鎖。
- **Persistent secret 是明文落地**：`CREATE PERSISTENT SECRET` 跨 session 保存，但以**未加密**二進位存在 `~/.duckdb/stored_secrets`（權限 `600`，與 SSH key 同等級）。共用機器或含正式環境密碼時，優先用 temporary secret 或環境變數。
- `ATTACH` 不跨 session，每次啟動都要重掛；可寫成 init script（`duckdb -init setup.sql`），順序固定為：`INSTALL/LOAD` → 步驟 4 的全域 `SET` → `CREATE SECRET` → `ATTACH`。

### 3. 讓遠端先縮小資料

**先寫明確的 `WHERE` 與欄位清單**，靠自動下推。不要 `SELECT *`。缺 `WHERE` 的跨庫 JOIN 等於把遠端整張表搬回本機（只裁掉沒用到的欄位）。

**條件太複雜、或需要先聚合時，改用透傳函式**，整段 SQL 交給遠端執行，只拉結果：

```sql
WITH pg_daily AS (
    SELECT * FROM postgres_query('pg', $q$
        SELECT customer_id, date_trunc('day', created_at) AS d, sum(amount) AS amt
        FROM orders
        WHERE created_at >= now() - interval '7 days'
        GROUP BY 1, 2
    $q$)
),
my_cust AS (
    SELECT * FROM mysql_query('my', $q$SELECT id, tier FROM customers WHERE active = 1$q$)
)
SELECT c.tier, sum(p.amt) AS amt
FROM pg_daily p JOIN my_cust c ON c.id = p.customer_id
GROUP BY c.tier;
```

- 裡面是**遠端方言**（PG 語法給 `postgres_query`、MySQL 語法給 `mysql_query`），不是 DuckDB SQL。
- 用 DuckDB 的 dollar-quoted string（`$q$...$q$`）包遠端 SQL，免去把單引號重複成 `''`；用帶標籤的 `$q$` 而非 `$$`，是因為遠端 PG SQL 本身可能含 `$$`。
- 這兩個函式用於讀取；寫入／DDL 是另一組 `postgres_execute`／`mysql_execute`，聯邦分析不該用到。

**驗證下推有沒有生效**：`SET pg_debug_show_queries = true;` 或 `SET mysql_debug_show_queries = true;` 會把實際送往遠端的 SQL 印到 stdout。看到遠端收到的是沒有條件的 `SELECT`，就改用透傳函式。（其他下推相關開關見 [references/settings.md#下推除錯](references/settings.md#下推除錯)。）

### 4. control plane 設定：先給安全預設，再請使用者確認

並行度、連線池、逾時、記憶體這些數字，取決於遠端庫能承受多少和使用者的機器，agent 猜不到；隨手寫的範例值可能剛好打滿別人的 `max_connections`。但一開始就丟一串問題也很煩。所以先給一組對遠端衝擊最小的預設值、逐項說明理由，再請使用者同意或換別的方案。

**確認前不要給完整可執行的 setup.sql 或查詢**：使用者看到能直接複製的 SQL，很可能跳過文末的問題就往線上庫跑。需要確認時，這一輪只放提案內容：預設值的白話說明、風險提醒（例如疑似主庫、MySQL 沒有逾時保護），以及選項。使用者回覆後，才產出整份 init script 和查詢。各參數的細節見 [references/settings.md](references/settings.md)。

**提案前先填好實際數字**：用 `sysctl -n hw.memsize`（macOS）或 `free -b`（Linux）查本機 RAM，用 `df -h` 找空間夠的磁碟。不要拿佔位符去跟使用者提案。`temp_directory` 一定要寫**絕對路徑**：DuckDB 1.4.5 實測不會展開其中的 `~`，會直接報 `Failed to create directory`。

**安全預設**（假設遠端是線上庫、連線額度不明）。全域 `pg_pool_*` 只對**之後才 `ATTACH`** 的庫生效，所以這段一定要放在 `LOAD` 之後、`ATTACH` 之前：

```sql
-- 安全預設：假設遠端是線上庫、額度不明
SET pg_pool_max_connections = 2;         -- 每個 PG 庫最多 2 條連線（限制多查詢併發）
SET pg_pool_acquire_mode = 'wait';       -- 池滿就排隊，不硬開新連線
SET pg_use_ctid_scan = false;            -- 單表不切塊平行掃描（限制單一大表把連線拉滿）
SET pg_statement_timeout_millis = 30000; -- PG 單條查詢 30 秒由遠端中止
SET mysql_pool_size = 2;                 -- 有掛 MySQL 時
SET mysql_pool_acquire_mode = 'wait';
SET memory_limit = '8GB';                -- 本機 RAM 的 50%（此例 16GB）
SET temp_directory = '/data/duckdb_tmp'; -- 空間夠的磁碟
-- 接著才 CREATE SECRET / ATTACH
```

- `threads` 保持預設，原因見 [references/settings.md#平行掃描與連線數的關係](references/settings.md#平行掃描與連線數的關係)。
- **MySQL 沒有查詢逾時設定**：DuckDB 的 MySQL extension 沒有對應 `pg_statement_timeout_millis` 的設定。要提醒使用者這點，並建議在遠端唯讀帳號設 `max_execution_time`（請 DBA 設定）。這是 MySQL 端的功能，不是 DuckDB 的。
- 已經 `ATTACH` 之後才要改連線池時，改用 `postgres_configure_pool(catalog_name = ..., ...)`。

**向使用者提案**：用使用者環境內建的提問介面（沒有就在對話中問），一次只問一題。訊息本文用白話列出每個數字，例如「每個 PG 庫最多 2 條連線，池滿就排隊」「PG 查詢 30 秒後中止；MySQL 端沒有逾時保護」「本機最多用 8GB 記憶體，超過就溢寫到 /data/duckdb_tmp」。選項：

| 選項 | 適用情境 | 與安全預設的差異 |
| --- | --- | --- |
| **採用安全預設 (Recommended)** | 線上主庫、不清楚額度、第一次跑 | 不變 |
| 共用 replica，有連線額度 K | DBA 給了明確額度 | PG 和 MySQL 的連線池上限都改為 K；開回 `pg_use_ctid_scan`；timeout 依使用者可接受的時間。使用者沒給 K 或時間上限時，追問這兩個數字 |
| 專用 replica 或測試庫 | 不怕打滿 | 拿掉連線池與平行掃描的限制（用 DuckDB 預設），保留 timeout、`memory_limit`、`temp_directory` |
| 自訂 | 使用者有自己的數字 | 逐項問：連線額度、查詢時間上限、速度優先還是衝擊最小、本機記憶體／暫存路徑 |

使用者提到或確認目標是線上主庫時，順便建議改連 replica（步驟 1）。使用者已在對話中給過額度或環境資訊時，直接用那些數字組提案，不要重問。

**可以不問、直接套用的情況**（有套用設定時，在回覆中說明用了哪些值）：

- 只掛本機 SQLite：不需要連線池或逾時設定，直接給 SQL。檔案很大、有 OOM 風險時，才加 `memory_limit`、`temp_directory`。也不必向使用者解釋為什麼沒問連線池。
- 使用者已明說遠端是低負載測試庫：直接用「專用 replica 或測試庫」那一列。

「回傳列數很少」不算可以跳過的理由：遠端可能是全表掃描十億列，再 `GROUP BY` 成幾十列。

**拉長 timeout 時**：使用者把 PG timeout 調到超過 30 秒時，`pg_pool_wait_timeout_millis`（預設 30 秒）也要一起調高。不然排隊等連線的查詢會先因為等不到連線而失敗。

確認後，把設定放進步驟 2 的 init script，並註明每個數字的依據：

```sql
-- 使用者選擇：共用 replica，DBA 額度 4 條連線、查詢上限 60 秒、本機 16GB
SET pg_pool_max_connections = 4;
SET pg_pool_acquire_mode = 'wait';
SET pg_pool_wait_timeout_millis = 60000;
SET pg_statement_timeout_millis = 60000;
SET memory_limit = '8GB';
SET temp_directory = '/data/duckdb_tmp';
```

跑完可以用 `FROM postgres_configure_pool();` 看連線池統計，再和使用者討論要不要調整。欄位怎麼解讀，見 [references/settings.md#連線池監控](references/settings.md#連線池監控)。

### 5. 反覆查詢先落地

同一批遠端資料要分析多次時，抓一次存本機，後續只查本機：

```sql
CREATE TABLE local_orders AS
SELECT * FROM postgres_query('pg', $q$SELECT ... WHERE created_at >= ...$q$);

COPY local_orders TO 'orders_2026w50.parquet' (FORMAT parquet);
```

這同時減少線上庫負載，也讓結果可重現（遠端資料會變，本機快照不會）。

## 型別陷阱

跨來源 JOIN 對不起來或讀取報錯時，先懷疑型別自動轉換。最常見的是 MySQL `TINYINT(1)` 預設被轉成 `BOOLEAN`，結果和 PG 的整數欄位 JOIN 不起來。對應的設定見 [references/settings.md#型別轉換陷阱](references/settings.md#型別轉換陷阱)。

## 寫入時的限制

聯邦查詢原則上唯讀。若使用者真的要寫：

- DuckDB **一個交易只能寫入一個已掛載的資料庫**，跨庫寫入沒有原子性。「從 A 讀、寫進 B」可以；同一個 `BEGIN ... COMMIT` 同時改 A 和 B 不行。
- 寫入目標要去掉 `READ_ONLY` 重新 `ATTACH`，並向使用者確認目標環境；含 `prod` 的目標先列出完整 SQL 等確認。

## 擴充套件來源

`postgres`、`mysql`、`sqlite` 是官方 core extension，直接 `INSTALL`。其他來源（MSSQL、BigQuery、Oracle 等）是 community extension（`INSTALL xxx FROM community`），使用前查維護狀態、支援的協定與型別，並在回覆中標明。

## 交付前紅線

這三條漏掉會直接造成事故，交付前自己逐一確認。這是內部自檢，不要把清單印給使用者：

- 每個 `ATTACH` 都有 `READ_ONLY`（除非使用者明確要寫）
- 連線字串與範例裡沒有明文密碼
- 每個遠端表都有過濾條件或遠端聚合（`WHERE` 下推或透傳函式）。沒有 `WHERE` 的透傳一樣是全表讀取；真的需要整張表時（例如小的維度表），告知使用者並確認表的大小
