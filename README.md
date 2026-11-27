# 實驗規劃助手（instrument_auto_booking）

Windows 桌面 App：每週事先在週曆上排好「下週」想用的實驗室儀器時段（管型爐 A-牆 / B-窗 / C-小房間、烘箱 ovenA / ovenB），到了實驗室規定的開放時間（預設每週五 13:00），自動依優先序寫入實驗室的 Google 雲端預約表，完成後跳出通知回報結果。

> 一般使用者請看 [使用說明](docs/使用說明.md)。本文件給開發者。

## 功能

- **週曆編輯**：拖曳時段加入預約，斜線格顯示已被他人預約的時段；清單順序即優先序，可拖曳調整；可一鍵複製上週清單。
- **到點自動寫入**：開機自動啟動、常駐系統匣；以網路校時（NTP，失敗時改用 HTTPS `Date` 標頭）取保守下界倒數，開放前 10 分鐘預熱瀏覽器與工作表。
- **絕不覆蓋別人**：寫入前下載快照比對、寫入前一刻再即時檢查、寫入後讀回驗證；任一格已被佔用就整筆跳過。
- **備案機制**：同一儀器的時段可重疊，高順位那筆實際寫入成功時才跳過低順位那筆。
- **與人工貼上一致**：以 Ctrl+C 取得的目標範圍 HTML 為底稿，只改底色、名字與字型後 Ctrl+V 一次寫入，框線與格式和人工操作相同。
- **錯過補做**：電腦睡著錯過開放時間，醒來後立即補做並標示「延遲執行」。
- **執行紀錄**：每筆結果標示為成功、已被預約、與自己重疊、即時衝突、疑似撞車或失敗（附原因）。

## 運作原理

預約表是放在 Google 雲端硬碟上的 `.xlsx`（Office 編輯模式），無法使用 Sheets API，因此透過 Playwright 操作一個專屬的 Edge 設定檔（使用者以自己的 Google 帳號登入一次）來讀寫：

1. 以登入狀態下載最新 xlsx，用 openpyxl 解析出占用狀態與氣體色碼圖例。
2. 依日期**搜尋**所在工作表（工作表按週切分，不能從日期推算名稱），定位日期欄、儀器子欄與時段列。
3. 依優先序規劃寫入清單，在瀏覽器中逐筆「名稱方塊選取 → Ctrl+C 即時檢查 → Ctrl+V 寫入 → 讀回驗證」。

表格結構細節見 [表格結構](docs/表格結構.md)；寫入手法的實驗結果見 [Spike 報告](docs/spike-report.md)。

## 專案結構

```
src/instrument_booking/
  core/       純邏輯（不依賴 Qt、Playwright、網路）：工作表定位、圖例、占用判斷、規劃、剪貼簿 HTML、校時、排程、預約流程
  browser/    唯一使用 Playwright 的地方：Edge 工作階段、下載快照、讀寫儲存格、自我檢查
  service/    背景服務：設定、排程執行、連線測試、週占用查詢、維護工作
  storage/    JSON 儲存（%APPDATA%\InstrumentBooking\）
  app/        GUI（PySide6 + QFluentWidgets）：下週預約、執行紀錄、設定、系統匣、單一執行個體、開機啟動
tests/        對應各層的測試；tests/history/ 驗證所有歷史工作表都能正確定位
tools/        打包（build_exe.py）、安裝與解除安裝腳本
docs/         使用說明、表格結構、需求決策、設計規格與實作計畫
spike/        技術可行性實驗腳本
```

## 開發環境

需求：Windows、Python 3.13 以上、Microsoft Edge。

```powershell
python -m venv .venv
.venv\Scripts\pip install -e ".[dev,build]"
.venv\Scripts\playwright install msedge   # 若系統已安裝 Edge 可略過
```

執行 App：

```powershell
.venv\Scripts\python -m instrument_booking.app
```

## 測試

本專案遵守 TDD：先寫會失敗的測試，再寫最少的程式碼讓它通過，最後重構。

```powershell
.venv\Scripts\python -m pytest
```

- 定位表格的邏輯（日期欄、A-牆/B-窗/C-小房間欄、ovenA/ovenB 欄、時段列、顏色圖例）必須能套用到**所有工作表**，包含歷史的 `YYYYMM` 與 `M月ovenYYYY`。`tests/history/` 會讀取本機副本 `tube furnace reservation table.xlsx` 做驗證（該檔含實驗室真實資料，已列入 `.gitignore`，不提交）。
- `tests/integration/` 是對「測試副本」的實機整合測試，只在設定環境變數時執行，**絕不可指向實驗室正式表單**：

  | 環境變數 | 說明 |
  |---|---|
  | `INSTRUMENT_BOOKING_LIVE_URL` | 測試副本網址 |
  | `INSTRUMENT_BOOKING_LIVE_RANGES` | 以分號分隔的空白範圍，例 `202610!U60:U61;202610!U63:U63` |
  | `INSTRUMENT_BOOKING_PROFILE` | （選用）Edge 設定檔資料夾，預設 `%LOCALAPPDATA%\InstrumentBooking\edge-profile` |

## 打包與交付

```powershell
.venv\Scripts\python tools\build_exe.py
```

產物為 `dist/ExperimentPlanner-<版本>.zip`，內含 PyInstaller 建置的程式（onedir、無主控台）、`安裝.cmd`、`解除安裝.cmd` 與 `使用說明.txt`。使用者解壓縮後雙擊「安裝.cmd」即可，程式安裝在 `%LOCALAPPDATA%\Programs\ExperimentPlanner`。

## 文件

- [使用說明](docs/使用說明.md)：給使用者的安裝與操作說明
- [需求決策](docs/需求決策.md)
- [表格結構](docs/表格結構.md)
- [設計規格](docs/superpowers/specs/2026-10-06-instrument-auto-booking-design.md)
- [實作計畫](docs/superpowers/plans/)
- [Spike 報告](docs/spike-report.md)

## 不在本版範圍

填寫溫度、自動建立尚未存在的月份工作表、被他人覆寫後自動搶回、多位使用者共用同一個 App。
