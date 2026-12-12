# 財務報銷系統

[English](README.md) | [简体中文](README.zh-CN.md) | 繁體中文 | [日本語](README.ja.md)

中小企業財務報銷流程系統。員工提交報銷單、經理審批、財務付款。

## 架構（v2）

Spring Boot 主應用（web/API/PG，零改動換芯）+ Python sidecar 承載 LLM 意見生成核心：

```text
frontend(nginx) ──/api/──> backend(Spring Boot :8080) ──HTTP──> agent(FastAPI+LangGraph :8100)
                                  │                                │
                                  └── PostgreSQL 16 <──────────────┘   LLM（OpenAI 兼容，mock 可跑）
```

- `agent/`：LangGraph 生成圖 `assemble → draft → validate →(pass) finish / (fail≤2) repair / (穷尽) fallback`，
  JSON Schema 約束 + 驗證-修復迴圈核心；`LLM_MODE=mock|live`（mock 固定三段中文意見，零 Key 可跑）
- `backend/` 經 `AGENT_BASE_URL` 薄客戶端調 sidecar `POST /api/opinions`；
  422 → OPINION_MODEL_OUTPUT_INVALID、不可達/超時 → OPINION_AGENT_UNAVAILABLE（均 409 形狀）

## 快速開始

```bash
cp .env.example .env    # LLM_MODE=mock 开箱可跑；live 需填 LLM_API_KEY
docker compose up -d

# 访问
# - 后端 API 文档: http://localhost:8080/swagger-ui.html
# - 前端工作台:    http://localhost:5173
# - agent 探活:    http://localhost:8806/api/health → {"ok":true,"mode":"mock"}
# - 数据库:        localhost:5432 (user: expense / db: expense)

docker compose down
```

## 功能特性

- 報銷單提交與審批（金額 < 1000 直屬經理審，≥ 1000 部門經理 + 財務總監兩級審）
- 前端工作臺四頁：工作臺（統計卡/狀態篩選/行詳情）+ 新建報銷 + 審批（兩級/駁回/付款/AI 意見）+ 報表
- OCR 票據識別（多語言 Tesseract OCR + Mock 降級，零 Key 即可跑）
- 結構化審批意見生成（v2：JSON Schema + 驗證-修復迴圈核心在 Python sidecar LangGraph 圖；Spring 薄客戶端經 HTTP 呼叫）
- 報表聚合與匯出（按部門/狀態/時間維度彙總）
- 審計日誌與許可權矩陣

> JWT 認證在功能規格中提及但後端未實現（無 Security 依賴）；前端不做假登入，
> 如實留空。前後端契約以 Java DTO 逐欄位對齊（frontend/src/types/ + api/）。

## 技術棧

| 技術 | 版本 |
| :--- | :--- |
| Spring Boot | 3.3.x |
| Java | 21 LTS |
| React | 18.x |
| Vite | 5.x |
| TypeScript | 5.x |
| PostgreSQL | 16 |
| Flyway | 10.x |
| Docker Compose | v2 |
| Python (agent) | 3.11 |
| FastAPI (agent) | 0.141.x |
| LangGraph (agent) | 0.5.x（釘 `>=0.4,<0.6`） |

## 配套書籍及章節對映

### 書一《Harness 工程：圍繞 Claude Code 構建可靠系統》（卷三）

配套版本：`v2.1.0-20261006`（書稿第 11—16 章引用原始檔以此 tag 為準，19 項引用面逐個驗存全覆蓋。2026-10-24 書稿勘誤：第 13 章 source= 錨點原指向 `frontend/src/pages/SubmitForm.tsx`、`frontend/src/pages/Approval.tsx`（倉內任何 tag 均無此路徑），已改為 `frontend/src/features/submit/SubmitForm.tsx`、`frontend/src/features/approval/Approval.tsx`——兩檔案 v2.1.0 起才有，故配套版本自 v2.0.1 上調至 v2.1.0；其後的 v2.2 agent sidecar 遷移不在引用面內）

| 章 | 主題 | 對應原始檔 |
| :--- | :--- | :--- |
| 11 | 專案規劃與架構設計 | `CLAUDE.md` + `docker-compose.yml` |
| 12 | 資料庫與 API 開發 | `backend/src/main/java/com/zcqiand/expense/` + `backend/src/main/resources/db/migration/` |
| 13 | 前端開發與 UI 實現 | `frontend/src/pages/` + `frontend/src/features/{submit,approval}/` + `frontend/src/styles.css` |
| 14 | AI 除錯方法 | 後端日誌策略 + 前端 DevTools 整合 |
| 15 | 自動化測試與 CI/CD | `backend/src/test/` + `.github/workflows/ci.yml` |
| 16 | 一次到位（結構化輸出與驗證-修復迴圈） | `backend/src/main/java/com/zcqiand/expense/service/ApprovalOpinionService.java` + `service/OpinionModelClient.java` + `entity/ExpenseReport.java` + `backend/src/test/`（審批意見服務族；v2.2 的 agent sidecar 未被本書引用） |

## 快速連結

- [CLAUDE.md](CLAUDE.md) — 開發約定與編碼規範
- [功能規格.md](docs/功能規格.md) — 功能名稱、描述與驗收標準
