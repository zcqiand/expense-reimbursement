# 経費精算システム

[English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | 日本語

中小企業向けの経費精算ワークフローシステムです。従業員が精算申請を提出し、マネージャーが承認し、財務が支払います。

## アーキテクチャ（v2）

Spring Boot メインアプリ（web/API/PG、中身無変更でエンジン交換）+ LLM 意見生成カーネルを担う Python sidecar：

```text
frontend(nginx) ──/api/──> backend(Spring Boot :8080) ──HTTP──> agent(FastAPI+LangGraph :8100)
                                  │                                │
                                  └── PostgreSQL 16 <──────────────┘   LLM（OpenAI 互換、mock で動作可）
```

- `agent/`：LangGraph 生成グラフ `assemble → draft → validate →(pass) finish / (fail≤2) repair / (枯渇) fallback`。
  JSON Schema 制約 + 検証・修復ループカーネル。`LLM_MODE=mock|live`（mock は 3 段構成の中国語意見を固定出力、キーなしで動作）
- `backend/` は `AGENT_BASE_URL` 経由の薄いクライアントで sidecar の `POST /api/opinions` を呼び出す。
  422 → OPINION_MODEL_OUTPUT_INVALID、到達不能/タイムアウト → OPINION_AGENT_UNAVAILABLE（いずれも 409 形状）

## クイックスタート

```bash
cp .env.example .env    # LLM_MODE=mock なら開封即実行可。live には LLM_API_KEY が必要
docker compose up -d

# アクセス
# - バックエンド API ドキュメント: http://localhost:8080/swagger-ui.html
# - フロントエンド ワークベンチ:   http://localhost:5173
# - agent 死活監視:               http://localhost:8806/api/health → {"ok":true,"mode":"mock"}
# - データベース:                 localhost:5432 (user: expense / db: expense)

docker compose down
```

## 機能特長

- 精算申請の提出と承認（金額 < 1000 は直属マネージャーが審査、≥ 1000 は部門マネージャー + 財務ディレクターの 2 段審査）
- フロントエンド ワークベンチの 4 画面：ダッシュボード（統計カード/ステータス絞り込み/行詳細）+ 新規申請 + 承認（2 段/差し戻し/支払い/AI 意見）+ レポート
- OCR レシート認識（多言語 Tesseract OCR + Mock フォールバック、キーなしで動作）
- 構造化承認意見の生成（v2：JSON Schema + 検証・修復ループカーネルを Python sidecar の LangGraph グラフで実装。Spring 側は薄いクライアントから HTTP 経由で呼び出し）
- レポートの集計とエクスポート（部門/ステータス/期間の軸で集計）
- 監査ログと権限マトリクス

> JWT 認証は機能仕様に記載がありますが、バックエンドでは未実装です（Security 依存なし）。フロントエンドも偽ログインを作らず、
> 正直に空のままにしています。フロント・バックの契約は Java DTO とフィールド単位で揃えています（frontend/src/types/ + api/）。

## 技術スタック

| 技術 | バージョン |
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
| LangGraph (agent) | 0.5.x（`>=0.4,<0.6` にピン留め） |

## 関連書籍と章マッピング

### 書籍 1『Harnessエンジニアリング：Claude Code で堅牢なシステムを構築する』（巻三）

対応バージョン：`v2.1.0-20261006`（書籍第 11〜16 章が参照するソースファイルはこのタグを基準。19 件の参照面をすべて個別に存在確認済みで網羅。2026-10-24 の書籍誤記修正：第 13 章の `source=` アンカーが元々 `frontend/src/pages/SubmitForm.tsx`、`frontend/src/pages/Approval.tsx` を指していましたが（本リポジトリのどのタグにもこの経路は存在しない）、`frontend/src/features/submit/SubmitForm.tsx`、`frontend/src/features/approval/Approval.tsx` に変更済み——両ファイルは v2.1.0 から存在するため、対応バージョンを v2.0.1 から v2.1.0 に引き上げ。その後の v2.2 agent sidecar 移行は参照面の外です）

| 章 | 主題 | 対応ソースファイル |
| :--- | :--- | :--- |
| 11 | プロジェクト計画とアーキテクチャ設計 | `CLAUDE.md` + `docker-compose.yml` |
| 12 | データベースと API 開発 | `backend/src/main/java/com/zcqiand/expense/` + `backend/src/main/resources/db/migration/` |
| 13 | フロントエンド開発と UI 実装 | `frontend/src/pages/` + `frontend/src/features/{submit,approval}/` + `frontend/src/styles.css` |
| 14 | AI デバッグ手法 | バックエンドのログ戦略 + フロントエンドの DevTools 統合 |
| 15 | 自動テストと CI/CD | `backend/src/test/` + `.github/workflows/ci.yml` |
| 16 | 一発で正しく（構造化出力と検証・修復ループ） | `backend/src/main/java/com/zcqiand/expense/service/ApprovalOpinionService.java` + `service/OpinionModelClient.java` + `entity/ExpenseReport.java` + `backend/src/test/`（承認意見サービス群。v2.2 の agent sidecar は本書では参照しない） |

## クイックリンク

- [CLAUDE.md](CLAUDE.md) — 開発規約とコーディング規範
- [功能规格.md](docs/功能规格.md) — 機能名・説明・受け入れ基準
