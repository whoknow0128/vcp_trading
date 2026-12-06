# SEPA × VCP 跨市場選股系統 — 架構分析與改善規劃方案

> 評估基準：Git commit `bf19b69`（含 `f24fac3`、`d9a562a`、`1d51860`）  
> 分析來源：專案目錄與核心程式碼盤點，並結合 `gemini-web` MCP 架構評估建議整理

---

## 1. 現況架構盤點

本專案目前為 **「Python 批次量化管線」與「Node.js / React Web 戰情室」並存的雙技術棧架構**：

### 1.1 目錄與模組分工

```text
vcp_trading/
├── config/
│   ├── markets.yaml                # 雙市場參數（US: 50/150/200MA, QQQ；TW: 60/120/240MA, ^TWII）
│   └── watchlists/.gitkeep         # 每日 Focus List JSON 輸出目錄
├── data/
│   ├── cache/.gitkeep              # 歷史 OHLCV 本地 CSV 快取目錄
│   └── reports/.gitkeep            # 每日掃描報告與錯誤診斷紀錄目錄
├── core/
│   └── calc_vcp_metrics.py         # Python VCP / SEPA 量化運算引擎（pandas / numpy）
├── adapters/                       # Python 外部資料與通知轉接層
│   ├── base.py                     # 標準化 OHLCV、market_post_close_cutoff()、CSV 快取驗證
│   ├── tv_screener.py              # TradingView Scanner 初篩、台股 Yahoo v8 還原日 K
│   ├── futu_client.py              # 美股前復權日 K（futu CLI / OpenD / yfinance）、中文名、季報
│   ├── tw_chips_fetcher.py         # TWSE / TPEx 三大法人、融資融券、月營收與日期檢查
│   ├── shioaji_client.py           # 永豐 Shioaji 唯讀即時行情訂閱與預估量評估
│   ├── telegram_notifier.py        # Telegram HTML 推播、群組綁定與掃描錯誤告警
│   └── import_mcp_output.py        # TradingView MCP 輸出匯入工具
├── runners/
│   ├── run_single_stock.py         # 單股 4-Gate 診斷 CLI
│   └── run_post_market_scan.py     # 盤後漏斗海選 CLI（輸出 focus.json / reports / Telegram）
├── scripts/
│   └── register_schedules.ps1      # Windows Task Scheduler 排程（US 06:15、TW 21:15）
├── server.ts                       # Node.js 22 + Express 4 API Gateway + Vite/靜態服務
├── server/
│   ├── vcpEngine.ts                # TypeScript 重寫之 VCP 引擎與 1% 風控試算（936 行）
│   ├── marketData.ts               # TypeScript 重寫之 Yahoo/TV/TWSE/TPEx 抓取與記憶體快取（865 行）
│   ├── telegram.ts                 # TypeScript 版 Telegram 格式化與發送
│   └── types.ts                    # 後端 TypeScript 型別定義
├── src/                            # React 19 + Vite 6 + Tailwind CSS v4 + Recharts 前端戰情室
│   ├── App.tsx
│   ├── types.ts
│   └── components/                 # SingleStockView, ScannerView, RadarView, ConfigView, VcpChart
├── docs/ROADMAP.md                 # 既有開發藍圖（停留在 2026-11-21 v0.2）
└── HANDOVER_SPEC.md                # 開發規格與三大鐵律
```

### 1.2 近期更新（`d9a562a`、`f24fac3`、`bf19b69`）已強化的能力

近期更新主要強化了 **Python 盤後自動化管線** 的資料正確性、目錄初始化與防呆機制：
1. **收盤時間截止點（Cutoff）驗證**：`adapters/base.py` 新增 `market_post_close_cutoff()` 與 `read_cache(..., min_latest_date, min_mtime_ts)`，避免誤用未更新的舊快取。
2. **併發節流與重試機制**：`adapters/futu_client.py` 加入 `_FUTU_CLI_LOCK`（`0.35s` 節流 + `rate_limit` `3.0s` 重試）與 `_YF_LOCK`；`adapters/tw_chips_fetcher.py` 支援 `_get_json(..., retries=3)` 指數退避與 `expected_tw_chips_date()` 檢查。
3. **嚴格當日資料完整性閘門（Strict Completeness Gate）**：`runners/run_post_market_scan.py` 加入 `data_completeness` 檢查（`BENCHMARK_DATA_LAGGING`、`PRICE_DATA_LAGGING`、`HIGH_FAILURE_RATE`、`TWSE_CHIPS_LAGGING`、`TPEX_CHIPS_LAGGING`）與台股籌碼重試（`--chips-retries` / `--chips-retry-wait`）；未通過時中止覆寫 `config/watchlists/{tw|us}_focus.json`（exit code 2）、寫入 `*_error.json` 並發送 `format_scan_error_alert` 至 Telegram。
4. **排程時序與環境範本同步**：`scripts/register_schedules.ps1` 將台股排程由 `15:30` 調整為 `21:15`（`VCP_TW_PostMarket_2115`）；`bf19b69` 補齊 `.env.example` 註解／預設值（`SJ_PRODUCTION=false`）與 `config/watchlists/`、`data/cache/`、`data/reports/` 的 `.gitkeep` 佔位檔。

---

## 2. 核心架構問題與風險分析

雖然 Python 管線在近兩次 commit 已大幅加固，但整體系統在**雙軌同步、狀態持久化、假日判斷、測試與維運**上仍存在以下架構風險：

| 風險領域 | 目前實作現況 | 潛在問題與影響 |
| :--- | :--- | :--- |
| **1. 雙語言邏輯持續漂移（Logic Drift）** | VCP 運算、評級與資料抓取分別實作於 Python（`core/calc_vcp_metrics.py`、`runners/run_post_market_scan.py`、`adapters/*`）與 TypeScript（`server/vcpEngine.ts`、`server/marketData.ts`）。`d9a562a`／`f24fac3` 的 Cutoff、Strict Date、籌碼重試、Futu 季報與中文名稱補齊**均未同步至 TypeScript 端**。 | Web UI 與排程 Telegram 推播對同一檔股票的評級、VCP 分數或資料新鮮度判讀不一致；維護成本雙倍。 |
| **2. 設定與型別定義分散** | `server.ts` 僅在 `GET /api/config` 讀取 `config/markets.yaml` 顯示，實際計算卻使用 `server/vcpEngine.ts` 內硬編碼的 `MARKET_CONFIGS`；`PORT = 3000` 亦寫死於 `server.ts`。前後端型別分別重複定義在 `server/types.ts` 與 `src/types.ts`。 | 修改 `config/markets.yaml` 無法真正影響 Web 端計算；前後端介面欄位微調易發生型別脫節。 |
| **3. 記憶體狀態易失與雙軌資料斷層** | `server.ts` 使用記憶體 `savedWatchlists = new Map()` 與 `server/marketData.ts` 記憶體快取；Node.js 端完全沒有讀取 Python 輸出的 `config/watchlists/{tw|us}_focus.json` 或 `data/reports/`。 | Express 重啟即遺失 Focus List 與 OHLCV 快取；每日排程產出的結果無法直接在戰情室檢視。 |
| **4. 假日行事曆僅以週末判斷** | `adapters/base.py` 的 `market_post_close_cutoff()` 與 `adapters/tw_chips_fetcher.py` 的 `expected_tw_chips_date()` 僅檢查 `weekday() >= 5`。 | 遇台股春節、國定假日、颱風休市或美股感恩節／休市日，`strict_date=True` 會誤判為「當日資料落後」並觸發假警報與失敗退出。 |
| **5. 同步長請求與缺乏可觀測性** | `POST /api/scan` 在單一 HTTP 請求內以 `runWithConcurrency(candidates, 5, ...)` 同步執行最多 150 檔掃描；系統缺乏集中式執行紀錄與健康狀態追蹤。 | 前端點擊海選時 HTTP 連線長時間等待、有逾時風險且無即時進度條；歷史掃描成功率、耗時與失敗原因難以追蹤。 |
| **6. Python 細節缺口與測試缺失** | `run_post_market_scan.py` 定義了 `focus_min` 卻未實際使用（與 `server.ts` 行為不同），且 `_classify_vcp_tier()` 傳入 `len(evaluated)` 而非 `len(active_evaluated)`。全專案缺少 `pyproject.toml` / `requirements.txt` 與 `pytest` 單元測試；Phase 3 `core/risk_manager.py` 與 `runners/run_intraday_radar.py` 尚未建立。 | Windows 排程環境套件版本無鎖定；指標或篩選邏輯調整時缺乏回歸測試保護；盤中雷達自動化尚未閉環。 |

---

## 3. 目標架構設計（Single Source of Truth）

建議收斂為 **「Python 作為唯一量化計算與資料擷取真相來源（SSOT）＋ SQLite (WAL) 共享狀態層 ＋ Node.js / React 作為控制面板與視覺化戰情室」**：

```text
[外部資料源：TradingView / Yahoo v8 / TWSE / TPEx / Futu / Shioaji]
                                │
                                ▼ (統一節流、重試與交易日曆校驗)
        ┌───────────────────────────────────────────────┐
        │         Python 量化引擎 (Single Source)        │
        │  • core/calendar.py (台美休市日曆)             │
        │  • core/calc_vcp_metrics.py & risk_manager.py │
        │  • runners/run_post_market_scan.py            │
        │  • runners/run_intraday_radar.py              │
        │  • Pydantic v2 Schema 驗證 + config/markets.yaml│
        └───────────────────────┬───────────────────────┘
                                │ (寫入 focus.json / reports / SQLite)
                                ▼
        ┌───────────────────────────────────────────────┐
        │      共享持久化層 (SQLite WAL + Watchlists)    │
        │  • data/sepa_vcp.db (bars, chips, runs, alerts)│
        │  • config/watchlists/{tw|us}_focus.json       │
        └───────────────────────┬───────────────────────┘
                                │ (讀取狀態 / 透過子程序觸發單股或掃描)
                                ▼
        ┌───────────────────────────────────────────────┐
        │       Node.js 22 + Express 4 API Gateway      │
        │  • 讀取 focus.json 與 SQLite 歷史紀錄          │
        │  • SSE 即時推送掃描進度與盤中突破事件          │
        │  • 統一由 config/markets.yaml 與 env 驅動設定  │
        └───────────────────────┬───────────────────────┘
                                │
                                ▼
        ┌───────────────────────────────────────────────┐
        │     React 19 + Vite 6 + Recharts 戰情室 UI     │
        └───────────────────────────────────────────────┘
```

---

## 4. 分階段改善方案與執行藍圖

### Phase 1：工程基礎、相依鎖定與交易所休市日曆（高優先）

1. **建立 Python 套件管理與環境範本**
   - 新增 `pyproject.toml`（搭配 `uv` 或 `pip`），明確鎖定核心依賴：`pandas`、`numpy`、`pyyaml`、`pydantic>=2`、`exchange-calendars`、`shioaji`、`futu-api`、`yfinance`，以及開發依賴 `pytest`、`pytest-mock`、`ruff`。
   - 補齊 `.env.example` 文件說明，涵蓋 `PORT`、`DATA_DIR`、`FUTU_HOST` / `FUTU_PORT`、`SJ_*`、`TG_BOT_TOKEN` / `TG_CHAT_ID`。
2. **導入交易所交易日曆（`core/calendar.py`）**
   - 使用 `exchange_calendars`（`XTAI` 對應台股、`XNYS` 對應美股）取代目前 `adapters/base.py` 與 `adapters/tw_chips_fetcher.py` 內單純的 `weekday() >= 5` 檢查。
   - 提供 `is_trading_day(market, d)` 與 `previous_trading_day(market, d)`，讓 `market_post_close_cutoff()` 與 `expected_tw_chips_date()` 在春節、連假、美股休市及提早收盤日皆能正確運作，避免 `strict_date` 誤報錯誤。
3. **修正 Python 既有邊界缺陷並建立 `pytest` 黃金測試集（`tests/`）**
   - 修正 `runners/run_post_market_scan.py`：
     - 將 `_classify_vcp_tier(..., len(evaluated), ...)` 改為使用 `len(active_evaluated)`，與 `_assign_rs_ratings(active_evaluated)` 一致。
     - 明確決定並實作 `focus_min` 行為（與文件及前端預期一致，或移除冗餘參數）。
   - 建立 `tests/` 與 `tests/fixtures/`（靜態 OHLCV CSV 與模擬 TWSE/TPEx 回應），驗證：
     - `calc_vcp_metrics`（Stage 2、BBW 百分位、ATR 比值、收縮階數、Pocket Pivot 與停損上限）。
     - `adapters/base.py` 快取 Cutoff 命中／失效邊界與休市日邏輯。
     - `run_post_market_scan.py` 資料不齊全時中止覆寫並觸發錯誤結構的邏輯。

---

### Phase 2：打通 Python 與 Web 戰情室，消滅雙引擎重複（核心重構）

1. **統一定義跨語言資料契約（Schema Contract）**
   - 以 `config/markets.yaml` 作為唯一設定檔，讓 `server.ts` 啟動時讀取並透過 `Zod` 驗證，移除 `server/vcpEngine.ts` 硬編碼的 `MARKET_CONFIGS`，並將 `PORT` 改為 `Number(process.env.PORT || 3000)`。
   - 在 Python 端以 `Pydantic v2` 驗證 `focus.json` 輸出結構（含 `data_completeness` 欄位）；在 TypeScript 端將 `server/types.ts` 與 `src/types.ts` 合併為單一 `shared/types.ts`（或以 `Zod` Schema 推導型別）。
2. **引入 SQLite（WAL 模式）與 Watchlist 橋接**
   - 建立 `data/sepa_vcp.db`（啟用 `PRAGMA journal_mode=WAL;`），支援 Python 排程寫入與 Node.js 非同步讀取（Python 使用標準庫 `sqlite3`、Node.js 使用 `better-sqlite3`）：
     - `ohlcv_daily`：漸進式歷史日 K 儲存，後續僅補抓增量交易日，降低 Yahoo / Futu 請求量。
     - `institutional_chips`：每日持久化 TWSE / TPEx 三大法人與融資券快照，同時直接解決 **上櫃 TPEx OpenAPI 僅提供單日資料、無法累計 5 日／10 日買賣超** 的長期痛點。
     - `pipeline_runs`：記錄每次掃描執行狀態、耗時、`data_completeness` 摘要與錯誤列表。
     - `watchlist_snapshots` / `trade_journal`：持久化每日 Focus List 與使用者標記／筆記。
   - `server.ts` 改為啟動時讀取 `config/watchlists/{tw|us}_focus.json`（或 SQLite 最新紀錄），並可用 `chokidar` 監聽檔案更新，徹底取代易失性 `savedWatchlists = new Map()`。
3. **收斂重複計算引擎與非同步化 Web 掃描**
   - **單股診斷與 CSV 分析**：Express 透過子程序或本地輕量 Python Worker 呼叫 `runners/run_single_stock.py`（或統一模組），確保 Web 圖表與 CLI 使用 100% 相同的 `pandas` 指標與當日資料檢查，逐步汰除 `server/vcpEngine.ts` 與 `server/marketData.ts` 的重複實作。
   - **Web 觸發盤後海選**：`POST /api/scan` 改為非同步任務（回傳 `202 Accepted` + `run_id`），並透過 **Server-Sent Events (SSE)** 推播掃描進度與完成事件，避免長連線逾時。

---

### Phase 3：完成盤中即時雷達與 1% 風控閉環（功能完善）

依據 [HANDOVER_SPEC.md](../HANDOVER_SPEC.md) 與 [docs/ROADMAP.md](../docs/ROADMAP.md) 完成尚未落地的 Python Phase 3 模組：

1. **建立 `core/risk_manager.py`**
   - 統一從 `config/markets.yaml` 讀取 `account_risk_per_trade_pct`（預設 `1.0%`）與 `max_stop_loss_pct`（預設 `8.0%`），由 `suggested_pivot` 與 `suggested_stop_loss` 計算建議股數／台股張數（支援整張 `1,000` 股與零股切換）、單筆部位上限（如總資金 `20%–25%`）與組合總曝險檢查。
   - 在盤後產出 `{tw|us}_focus.json` 時一併預先計算參考部位（或供盤中雷達與 Web UI 共用）。
2. **建立 `runners/run_intraday_radar.py`**
   - 僅載入 `config/watchlists/{tw|us}_focus.json` 中通過 `data_completeness.strict_passed` 且評級達標（如 `S` / `A` / `B`）的標的。
   - 依市場分流即時引擎：台股透過 `adapters/shioaji_client.py` 訂閱 Tick 並遵循 `5` 分鐘開盤延遲窗；美股透過 `adapters/futu_client.py` / Futu OpenD 報價並遵循 `15` 分鐘開盤延遲窗。
   - 滿足雙重條件（`即時價 >= suggested_pivot` 且 `預估全日量 >= vol_ma50 * 1.5`）時，寫入 SQLite 警報去重表（每日每檔冷卻防洗版），並透過 `adapters/telegram_notifier.py` 發送含 1% 建議股數與停損價的即時通知，同時可經由 SSE 推送至戰情室 `RadarView`。
   - 提供 `--simulate` 離線回放模式，配合測試驗證盤中觸發邏輯。
3. **更新排程腳本（`scripts/register_schedules.ps1`）**
   - 視需求加入盤中雷達開盤前啟動與收盤自動結束排程，並為所有排程任務加上執行日誌落盤（`data/reports/logs/`）。

---

### Phase 4：可觀測性、UI 整合與 CI 自動化（維運強化）

1. **結構化日誌與戰情室健康看板**
   - Python 與 Node.js 導入結構化日誌（如 `logging` JSON formatter / `structlog` 與 `pino`），記錄 `run_id`、`market`、`elapsed_ms`、`failed_count`、`data_completeness`。
   - 在 React 頂部或 `ScannerView` 顯示來自 `data_completeness` 與 `pipeline_runs` 的**資料新鮮度徽章**（例如 TWSE/TPEx 籌碼日期、是否為完整當日資料、最近一次排程狀態），使靜默缺漏無所遁形。
2. **同步更新文件與導入 CI 檢查**
   - 更新 `docs/ROADMAP.md` 中已完成的項目（如 `21:15` 台股排程、Futu CLI 節流、Strict Date 與 Telegram 錯誤通知），避免文件與現況脫節。
   - 建立 `.github/workflows/ci.yml`：每次 Push / PR 自動執行 Python（`ruff check`、`pytest`）與 Node/React（`npm run lint`、`npm run build`），確保雙端修改不會破壞建置與契約。

---

## 5. 建議執行優先順序總表

| 順序 | 階段 | 核心交付項目 | 預期效益 |
| :---: | :--- | :--- | :--- |
| **1** | Phase 1 | `pyproject.toml`、`core/calendar.py`、`pytest` 測試套件、修正 `run_post_market_scan.py` 小缺陷 | 消除休市日誤報、鎖定排程環境、建立回歸測試保護網 |
| **2** | Phase 2 | SQLite (WAL) 持久化、`focus.json` 橋接、單一計算引擎與統一 `markets.yaml` / `shared/types` | 根除 TS/Python 邏輯分歧、打通排程與 Web 戰情室、補齊 TPEx 多日籌碼 |
| **3** | Phase 3 | `core/risk_manager.py`、`runners/run_intraday_radar.py`（含 `--simulate`） | 完成 SEPA × VCP 盤後到盤中自動預警與 1% 風控閉環 |
| **4** | Phase 4 | `pipeline_runs` 健康看板、結構化日誌、CI Workflow、更新 `docs/ROADMAP.md` | 提升長期無人值守排程的可觀測性與維運穩定度 |
