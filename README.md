# 大學選課系統（資料庫系統期末專題）

以台科大選課系統為範本的選課網站。學生可以用**網頁**，或用**英文自然語言**跟 AI 助理對話來加退選；老師可以查詢修課名單、登錄與修改成績。網頁和 AI 助理共用同一個 PostgreSQL 資料庫，也共用同一套選課規則。

## 題目功能對照

| 題目要求 | 實作方式 | 在哪裡看 |
|---|---|---|
| 學生用英文自然語言加退選 | 右下角 AI 小幫手（LangGraph + Llama 3.2 3B）。加退選先顯示預覽，按「Confirm」才執行 | 學生任一頁面右下角 |
| 學生用網頁加退選 | 初選登記、加退選、授權碼選課三個頁面 | `add_drop.html`、`first_round.html`、`auth_code.html` |
| 加退選成功寄 Gmail 確認信 | 加退選的同一個交易寫入 `email_outbox`，commit 後在背景用 Gmail API 寄出 | `backend/outbox.py`、`gmail/gmail_service.py` |
| 擋衝堂 | 同一天、同一節就不能選（網頁、agent、抽籤都檢查） | `backend/student_service.py` |
| 每學期最多 18 學分 | 加選、授權碼加選、抽籤都檢查 | `backend/student_service.py` |
| 老師查詢修課名單 | 老師頁面（可搜尋、分頁），或用教師助理查詢 | `instructor.html` |
| 老師登錄、修改成績 | 網頁先跳出確認視窗才送出；教師助理用 LangGraph `interrupt` 先預覽，按「確認修改」才寫入 | `instructor.html` |

| 系統要求 | 實作方式 |
|---|---|
| Agent 只能透過工具存取資料庫 | 學生 agent 有 6 個工具（`agent/student_tools.py`），老師 agent 有 2 個查詢工具和 1 個改成績流程，工具內部都呼叫 service，不讓模型寫 SQL |
| 網頁和 agent 都要遵守選課規則 | 網頁 API 和 agent 工具呼叫**同一個** service 函式，規則只寫一份 |
| 學生、老師權限分開 | 登入身分存在伺服器 session，API 依角色檢查；老師只能看、改自己授課班級的資料；agent 的使用者由伺服器帶入，模型無法指定 |
| 兩種介面共用同一個資料庫 | 網頁和 agent 都連到同一個 PostgreSQL |

其他功能：初選志願登記與抽籤、授權碼選課、選課清單與功課表（可列印、可寄到信箱）、成績匯出 Excel、老師發放授權碼。

## 使用技術

| 部分 | 技術 |
|---|---|
| 資料庫 | PostgreSQL 16 |
| 後端 | Python 3.12、FastAPI、psycopg 3 |
| Agent | LangGraph、LangChain、Ollama（`llama3.2:3b`） |
| Email | Gmail API（OAuth，只申請寄信權限 `gmail.send`） |
| 前端 | HTML、jQuery、Bootstrap |

## 系統架構

```
 瀏覽器（網頁）  ──┐
                   ├─→  FastAPI（backend/app.py）
 AI 小幫手（聊天）─┘        │                 │
                            │                 └─→ LangGraph agent ─→ 工具（agent/*_tools.py）
                            │                                              │
                            ▼                                              ▼
                     service（backend/student_service.py、instructor_service.py）
                     所有選課規則、交易與鎖都在這一層
                            │
                            ▼
                     PostgreSQL ── email_outbox ─→ 背景寄信（backend/outbox.py）─→ Gmail API
```

## 資料夾結構

```
├── database/
│   ├── schema.sql          資料表、函式（is_eligible）
│   ├── seed.py             建立資料表、從 data/*.xlsx 匯入課程、建立測試帳號與 demo 資料
│   └── db_connection.py    讀取 .env 的 DATABASE_URL 連線
├── data/                   課程資料（資工 cs、電子 et、材料 tx）
├── backend/
│   ├── app.py              FastAPI：頁面、登入、REST API
│   ├── service_contracts.py 共用型別（Principal、Result、錯誤碼）
│   ├── auth_service.py     登入驗證
│   ├── student_service.py  學生：加退選、初選志願、抽籤、待選清單、選課清單
│   ├── instructor_service.py 老師：授課清單、修課名單、成績、授權碼
│   ├── instructor_web.py   老師登入狀態、成績匯出 Excel
│   ├── instructor_agent_routes.py 教師助理 API
│   └── outbox.py           寄出 email_outbox 裡待寄的信
├── agent/
│   ├── student_graph.py    學生 agent（LangGraph）
│   ├── student_tools.py    學生 agent 工具
│   ├── student_interface.py 學生 agent 入口：安全檢查、加退選預覽與確認
│   ├── instructor_graph.py 老師查詢 agent
│   ├── instructor_tools.py 老師 agent 工具
│   ├── instructor_grade_*.py 老師改成績流程（解析指令、interrupt 確認）
│   └── instructor_interface.py 老師 agent 入口
├── gmail/                  Gmail API 寄信、OAuth 授權
├── frontend/               網頁（HTML + static/js、css）
├── tests/                  單元測試
└── docs/                   service 介面、Gmail 設定、教師 agent 整合說明
```

## 安裝與執行

以下在 Ubuntu 上測試過。指令都在專案根目錄執行。

### 1. Python 套件

```bash
conda create -n dbd python=3.12
conda activate dbd
pip install -r requirements.txt
```

### 2. Ollama 與模型

```bash
curl -fsSL https://ollama.com/install.sh | sh
ollama pull llama3.2:3b
ollama serve          # 如果還沒在背景執行
```

### 3. PostgreSQL

建立帳號與資料庫：

```bash
sudo -u postgres psql
```
```sql
CREATE USER course_app WITH PASSWORD 'your_password';
CREATE DATABASE course_registration OWNER course_app;
\q
```

### 4. 設定 `.env`

```bash
cp .env.example .env
```

然後把 `DATABASE_URL` 的密碼改成上一步設定的密碼。各欄位說明寫在 `.env.example` 裡。

### 5. 建立資料表與匯入資料

```bash
python database/db_connection.py    # 出現 Database connection test passed. 表示連線成功
python database/seed.py             # 會先清掉舊資料再重建
```

### 6. Gmail 授權（選填）

不設定也能執行，確認信會留在資料庫的 `email_outbox`，不會寄出。要實際寄信時：

1. 依 `docs/gmail_integration.md` 在 Google Cloud 建立 OAuth 用戶端，把 `credentials.json` 放到 `~/.config/university_registration/gmail/`。
2. 執行 `python -m gmail.oauth_setup --authorize` 登入寄件帳號。
3. 想收到測試學生的信，在 `.env` 設定 `DEMO_EMAIL`，再重新執行 `python database/seed.py`。
4. 授權前就留在 outbox 的信，可以執行 `python -m backend.outbox` 補寄。

`credentials.json`、`token.json` 是私人憑證，不在 repo 裡。

### 7. 啟動

```bash
uvicorn backend.app:app
```

打開 http://127.0.0.1:8000/ ，沒登入會導到登入頁。

- 請用**單一 worker** 執行。老師的登入狀態和待確認的成績修改存在伺服器記憶體，伺服器重開後老師要重新登入。
- API 文件在 http://127.0.0.1:8000/docs （先在同一個瀏覽器登入）。

## 測試帳號

密碼都是 `1234`。登入頁下方有測試帳號選單，點一下就會填入。

| 帳號 | 身分 | 適合 demo 的情境 |
|---|---|---|
| `B11502003` | 電子一甲 王小明 | 同一門課有多班：物理(上) 010 班人滿，006 班可以選 |
| `B11415102` | 資工二乙 楊心怡 | 乙班不能選限甲班的課；用授權碼跨系選電子系的課 |
| `B11304012` | 材料三甲 洪志明 | 初選登記兩門衝堂的課，抽籤後志願序後面的那門沒選上 |
| `B11215003` | 資工四甲 許哲瑋 | 已有 16 學分，再加 3 學分的課就超過 18 學分 |
| `teacher2`、`teacher15`、`teacher35` | 老師（資工、電子、材料） | 班上都有學生，可以查名單、改成績（例如 `teacher2` 教 `CS1012701` Python程式設計） |

學生的初選、加退選頁下方有「Demo 課程」表，列出可以加選、人滿、衝堂、不符合班級限制的課；授權碼頁下方列出可用的授權碼。

## 操作說明

### 學生網頁

| 頁面 | 功能 |
|---|---|
| 初選登記 | 輸入課碼加入待選清單、登記志願、調整志願順序（最多 20 個） |
| 加退選 | 輸入課碼加選、退選；待選清單會標示不能選的原因 |
| 授權碼選課 | 輸入課碼和授權碼加選（略過人數和班級限制，仍檢查衝堂和學分） |
| 選課清單 | 已選課程、總學分、功課表；可列印、可寄到自己的信箱 |

右上角「目前階段」可以切換選課階段（只影響自己）：

1. **初選**：登記志願。
2. **加退選**：切換時依志願順序抽籤（每門 90% 中籤，中籤後還要通過衝堂、學分等規則），之後就能加退選。
3. **重置我的選課**：回到初選，清除這學期的選課結果，方便重新 demo。

### 學生 AI 小幫手（英文）

點右下角的聊天泡泡。例句：

```
What courses can I take?
What courses am I taking?
Is CS1012701 full?
Add CS3026701
Drop data structures
Add ET3502701 with code B5N1R7TE
```

- 加退選會先**試跑一次**（規則和真正加選完全相同，最後 rollback），顯示課名、時間、加選後的總學分，出現「Confirm / Cancel」按鈕，按 Confirm 才真的寫入資料庫。
- 預覽只能確認一次，5 分鐘後失效。
- 一次只能加退選一門課；課碼和授權碼只採用學生自己輸入的內容，模型不能自己挑課。
- 詢問其他學生的資料會直接被拒絕。

### 老師頁面

1. 用老師帳號登入，進入「我的授課」。
2. 點選班級查看修課名單（可以搜尋學生、分頁）。
3. 點「修改成績」輸入 0–100 的成績，確認後送出。
4. 可以匯出 Excel 成績單，以及為班級產生授權碼。

右下角「教師助理」（英文）有兩種操作：

- **查詢**：
  - 我的授課：`Show my courses for 1151.`（請寫出學期 `1151`）
  - 修課名單：`Show the students in CS1012701.`（用完整課碼；不是自己授課的班級會被拒絕）
- **準備成績修改**：格式為 `Change <學生姓名>'s grade to <成績> in <完整課碼>.`，例如用 `teacher2` 登入後輸入 `Change 周子涵's grade to 95 in CS1012701.`（可在最後加 `for 1151` 指定學期，沒寫就是目前學期）。助理會先顯示修改前後的成績，按「確認修改」才寫入。

## 選課規則

| 規則 | 網頁／agent 加選 | 授權碼加選 | 初選抽籤 |
|---|---|---|---|
| 選課階段 | 檢查 | 檢查 | — |
| 不開放電腦選課、限本系生 | 檢查 | 略過 | 檢查 |
| 可選班級與備註（系所、年級、班別、學號單雙號等） | 檢查 | 略過 | 檢查 |
| 人數上限 | 檢查 | 略過 | 略過 |
| 衝堂 | 檢查 | 檢查 | 檢查 |
| 18 學分上限 | 檢查 | 檢查 | 檢查 |
| 同一門課只能選一班 | 檢查 | 檢查 | 檢查 |

## 資料庫設計

| 資料表 | 內容 |
|---|---|
| `users` | 登入帳號（學生／老師），密碼存雜湊值 |
| `departments`、`students`、`instructors` | 系所、學生、老師 |
| `courses`、`sections` | 課程、開課班級（人數上限、授權方式） |
| `periods`、`schedules` | 節次時間、班級上課時段 |
| `section_eligible_classes` | 可選班級規則，搭配函式 `is_eligible()` 判斷 |
| `section_instructors` | 班級與授課老師（一班可有多位老師） |
| `enrollments` | 選課紀錄與成績（退選保留紀錄並標成 `dropped`） |
| `authorization_codes` | 授權碼（每組只能用一次） |
| `term_phases`、`wishlists`、`first_round_choices` | 選課階段、待選清單、初選志願與抽籤結果 |
| `email_outbox` | 待寄的確認信 |

交易設計重點：

- 加退選先用 `SELECT ... FOR UPDATE` 鎖住學生那一列，再鎖課程班級，所有交易都照這個順序，避免死結；遇到死結會自動重試。
- 人數、衝堂、學分都在同一個交易裡檢查並寫入，兩個人同時搶最後一個名額不會超收。
- 確認信和選課紀錄在同一個交易寫入，交易失敗就不會寄信。
- 依業界導師建議，系統不提供一次列出全部課程的查詢，搜尋結果最多 20 筆。

## 測試

不需要資料庫的測試（用 mock）：

```bash
python -m unittest tests.test_gmail_service tests.test_instructor_agent_routes \
  tests.test_instructor_auth_codes tests.test_instructor_grade_adapter \
  tests.test_instructor_grade_workflow tests.test_instructor_interface \
  tests.test_instructor_web tests.test_student_instructor_integration
node --test tests/test_instructor_chat.cjs
```

`tests/test_instructor_tools.py` 需要先執行 `seed.py` 建好資料庫。

## 分工

| | A：學生功能 | B：老師功能 |
|---|---|---|
| Service | 衝堂、學分、加退選、課表 | 修課名單、打成績 |
| Agent | 學生 tools、英文指令、反問與確認節點 | 老師 tools、錯誤處理節點、權限 |
| 網頁 | 學生網頁（初選、加退選、授權碼、選課清單） | 老師網頁、聊天視窗 |
| 其他 | | Gmail 確認信 |
