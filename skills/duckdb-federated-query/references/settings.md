# DuckDB 聯邦查詢參數參考

依 DuckDB 2.0 官方文件整理（`core_extensions/postgres/overview`、`postgres/connection_pool`、`postgres/functions`、`core_extensions/mysql`、`operations_manual/limits`）。使用者版本較舊時，先確認設定存在。

## 目錄

- [Control plane：並行、連線池、逾時、記憶體](#control-plane並行連線池逾時記憶體)
- [平行掃描與連線數的關係](#平行掃描與連線數的關係)
- [連線池監控](#連線池監控)
- [下推除錯](#下推除錯)
- [型別轉換陷阱](#型別轉換陷阱)

## Control plane：並行、連線池、逾時、記憶體

| 設定 | 控制對象 | 預設 |
| --- | --- | --- |
| `SET threads = N` | 本機 worker 數；PG 單表平行掃描的連線數最多到 `threads` | CPU 核心數 |
| 全域 `SET pg_pool_max_connections`，或單一 catalog 用 `postgres_configure_pool(catalog_name, max_connections, ...)` | 每個 PG catalog 的連線池上限 | `4 <= cpu_count * 1.5 <= 32` |
| `acquire_mode`／`pg_pool_acquire_mode` | 池滿時主連線的行為：`'force'` 照開（可超過上限）、`'wait'` 排隊、`'try'` 直接失敗 | `'force'` |
| `pg_pool_wait_timeout_millis` | `'wait'` 模式下最多等多久 | `30000` |
| `pg_use_ctid_scan` | 是否用 ctid 把單表切塊平行掃描 | `true` |
| `pg_pages_per_task` | 平行掃描每個 task 的頁數（調大 = 切塊變少） | `1000` |
| `pg_statement_timeout_millis` | 掃描連線上的 PG `statement_timeout`（官方未說明是否也套用到 `postgres_query()`，最可靠的防線仍是遠端帳號自己的 `statement_timeout`） | 不設 |
| `pg_idle_in_transaction_timeout_millis` | 掃描連線上的 PG `idle_in_transaction_session_timeout` | 不設 |
| `mysql_pool_size` | 每個 MySQL catalog 的連線池上限 | 依 CPU 數自動決定 |
| `mysql_pool_acquire_mode` | 同 PG 的 `acquire_mode` | `'force'` |
| `mysql_pool_wait_timeout_millis` | `'wait'` 模式下最多等多久 | `30000` |
| （MySQL 查詢逾時） | MySQL extension **沒有**這類設定；改在遠端帳號設 MySQL 的 `max_execution_time` | — |
| `memory_limit` | 本機 buffer manager 記憶體上限 | 80% RAM |
| `temp_directory` | 超出記憶體時溢寫（spill）的位置。必須寫絕對路徑：DuckDB 1.4.5 實測不會展開 `~`（2.0 未驗證） | — |
| `max_temp_directory_size` | 溢寫最多用多少磁碟 | 可用磁碟的 90% |

**生效時機**：全域 `pg_pool_*` 只對設定之後才 `ATTACH` 的庫生效，所以 init script 的順序是 `LOAD` → `SET` → `ATTACH`。已經掛上的庫要改設定，用 `postgres_configure_pool(catalog_name = ..., ...)`。`mysql_pool_*` 在 `ATTACH` 之後設定是否還會生效，官方沒有說明（未驗證），一律放在 `ATTACH` 之前。

已棄用：`pg_connection_limit`（改用 `pg_pool_max_connections`）、`pg_connection_cache`（停用連線池改用 `SET pg_pool_max_connections = 0`）。

## 平行掃描與連線數的關係

- DuckDB 掃描單一 PG 表時，最多會用到 `threads` 條平行查詢。
- 這些額外的平行連線**固定用 `try` 模式**，不管 `acquire_mode` 設什麼：池滿就搶不到，該 worker 直接退出這次掃描，不報錯。所以單表掃描連線數 ≈ `min(threads, max_connections)`。
- `acquire_mode = 'force'` 影響的是主連線：同時跑多條查詢時，總連線數仍可能超過 `max_connections`。要嚴格守住額度，就用 `'wait'`。
- 因此要限制連線數，調 `max_connections` 即可，不必壓低 `threads`（壓低只會拖慢本機運算）。
- `pg_use_ctid_scan = false` 時，單表不會切塊平行掃描，也就不會產生平行 worker。這時連線上限主要是在限制多張表、多個 CTE 同時查詢的併發。

## 連線池監控

`FROM postgres_configure_pool();`（不帶參數）會列出所有 PG catalog 連線池目前的設定與統計。常看的欄位：

- `try_failures`：以 `try` 模式要連線卻沒拿到的次數。只在開著 `pg_use_ctid_scan` 時有意義；偏高代表 `threads` 大於池上限，平行 worker 搶不到連線。
- `cache_hits`／`cache_misses`：重用既有連線和新開連線的次數。

已 `ATTACH` 後，動態調整單一 catalog 的設定：

```sql
FROM postgres_configure_pool(catalog_name = 'pg', acquire_mode = 'wait', max_connections = 4);
```

## 下推除錯

| 設定 | 作用 | 預設 |
| --- | --- | --- |
| `pg_debug_show_queries` | 把所有送往 PG 的 SQL 印到 stdout | `false` |
| `mysql_debug_show_queries` | 把所有送往 MySQL 的 SQL 印到 stdout | `false` |
| `pg_enable_filter_pushdown` | PG filter pushdown 開關 | `true` |
| `mysql_enable_filter_pushdown` | MySQL filter pushdown 開關 | `true` |

## 型別轉換陷阱

跨來源 JOIN 對不起來或讀取報錯時，先查這裡：

| 設定 | 情境 | 預設 |
| --- | --- | --- |
| `mysql_tinyint1_as_boolean` | `TINYINT(1)` 轉成 `BOOLEAN`。當狀態碼用、要和整數欄位 JOIN 時設 `false` | `true` |
| `mysql_bit1_as_boolean` | `BIT(1)` 轉成 `BOOLEAN` | `true` |
| `mysql_incomplete_dates_as_nulls` | `'0000-00-00'` 這類月或日為 0 的日期讀成 `NULL` | `false` |
| `mysql_time_as_time` | MySQL `TIME` 轉成 DuckDB `TIME` | `false` |
| `pg_array_as_varchar` | PG 陣列讀成 varchar，才能讀混合維度陣列 | `false` |
| `pg_numeric_as_varchar` | 無精度或精度超過 38 的 `NUMERIC` 讀成 `VARCHAR`，而不是 `DOUBLE`（保留精確值） | `false` |
| `pg_numeric_nan_as_null` | `NUMERIC` 的 `NaN` 讀成 `NULL`，而不是報錯 | `true` |
