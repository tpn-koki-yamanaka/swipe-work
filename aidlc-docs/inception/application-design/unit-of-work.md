# SwipeWork — ユニット・オブ・ワーク定義

**作成日**: 2026-05-07  
**更新日**: 2026-05-08（v5.1対応）  
**バージョン**: 4.0（v5.1対応: UNIT-03E Phase2除外・コンポーネント更新）  
**フェーズ**: INCEPTION - Units Generation

---

## ユニット構成サマリー（MVP: 17ユニット）

| ユニットID | ユニット名 | フェーズ | 主要コンポーネント |
|---|---|---|---|
| UNIT-01 | Foundation & Infrastructure | Phase 1 | Terraform, 共有型定義, 全AWSリソース |
| UNIT-02A | Auth Core | Phase 2 / Backend Track | BE-01, router, middleware, handler |
| UNIT-02B | Messaging Integration | Phase 2 / Backend Track | BE-05, BE-06, SV-01, AD-01 |
| UNIT-02C | Swipe & Task API | Phase 2 / Backend Track | BE-02, BE-03, SV-02 |
| UNIT-02D | Assignment & AI Orchestration | Phase 2 / Backend Track | BE-04, SV-03, SV-04, SV-05, AD-02 |
| UNIT-02E | Analytics API | Phase 2 / Backend Track | BE-07, BE-08, SV-07, SV-08 |
| UNIT-02F | Operation Logs API | Phase 2 / Backend Track | BE-09, SV-06 |
| UNIT-03A | Slack Ingestion Worker | Phase 2 / AI Track | AI-05 SlackIngestionWorker |
| UNIT-03B | Task Analysis Worker | Phase 2 / AI Track | AI-01 TaskAnalysisWorker |
| UNIT-03C | Priority Scorer Worker | Phase 2 / AI Track | AI-02 PriorityScorerWorker |
| UNIT-03D | Task Executor + Step Functions | Phase 2 / AI Track | AI-03 AITaskExecutorWorker, Step Fn実装 |
| UNIT-03E | Automation Proposal Worker | **Phase 2 / MVP外** | AI-04 AutomationProposalWorker |
| UNIT-04A | Auth & Integration UI | Phase 2 / Frontend Track | FE-01, FE-07 |
| UNIT-04B | Swipe Core UI | Phase 2 / Frontend Track | FE-02, FE-03, FE-04 |
| UNIT-04C | Assignment & Delegation UI | Phase 2 / Frontend Track | FE-05, FE-06 |
| UNIT-04D | Analytics UI | Phase 2 / Frontend Track | FE-08, FE-09 |
| UNIT-04E | Task Manager UI | Phase 2 / Frontend Track | FE-10 |
| UNIT-05 | Browser Extension | Phase 3 | EX-01, EX-02, EX-03 |

---

## 開発フェーズと並行構成

```
Phase 1（先行必須・1ユニット）
┌─────────────────────────────────────────────────────────────────┐
│ UNIT-01: Foundation & Infrastructure                             │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
Phase 2（3トラック並行・16ユニット）
┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
│ Backend Track    │  │ AI Workers Track  │  │ Frontend Track   │
│                  │  │                   │  │                  │
│ 02A Auth Core    │  │ 03A Ingestion      │  │ 04A Auth+Settings│
│ ↓（先行推奨）    │  │ 03B Task Analysis  │  │ 04B Swipe Core   │
│ 02B Messaging    │  │ 03C Priority Scorer│  │ 04C Assignment   │
│ 02C Swipe&Task   │  │ 03D Executor+StepFn│  │ 04D Analytics    │
│ 02D Assignment   │  │ 03E[Phase2/MVP外] │  │ 04E TaskManager  │
│ 02E Analytics    │  │                   │  │                  │
│ 02F OpLogs       │  │ ← MVP:4ユニット   │  │ ← 全5ユニット独立│
└──────────────────┘  └──────────────────┘  └──────────────────┘
                              │
                              ▼
Phase 3（後続・1ユニット）
┌─────────────────────────────────────────────────────────────────┐
│ UNIT-05: Browser Extension                                       │
└─────────────────────────────────────────────────────────────────┘
```

**再配分のしかた**: Phase 2で遅延が出た場合、他トラックの担当者がサブユニット単位でPickupできる。各サブユニットは独立しているためコンフリクトが最小。

---

## コード構成（ディレクトリ設計）

```
/
├── src/
│   ├── shared/                 ← UNIT-01（全ユニット参照）
│   │   └── types/
│   │       ├── task.ts
│   │       ├── assignment.ts
│   │       ├── session.ts
│   │       ├── timeline.ts
│   │       └── index.ts
│   │
│   ├── backend/                ← UNIT-02A〜02F（同一コードベース、機能別追加）
│   │   ├── controllers/
│   │   │   ├── AuthController.ts           ← 02A
│   │   │   ├── TaskController.ts           ← 02C
│   │   │   ├── SwipeSessionController.ts   ← 02C
│   │   │   ├── AssignmentController.ts     ← 02D
│   │   │   ├── IntegrationController.ts    ← 02B
│   │   │   ├── WebhookController.ts        ← 02B
│   │   │   ├── TimelineController.ts       ← 02E
│   │   │   ├── DashboardController.ts      ← 02E
│   │   │   └── OperationLogController.ts   ← 02F
│   │   ├── services/
│   │   │   ├── TaskIngestionService.ts     ← 02B
│   │   │   ├── SwipeSessionService.ts      ← 02C
│   │   │   ├── AssignmentRecommendationService.ts ← 02D
│   │   │   ├── AIExecutionOrchestrator.ts  ← 02D
│   │   │   ├── DelegationService.ts        ← 02D
│   │   │   ├── AutomationLearningService.ts← 02F
│   │   │   ├── TimelineService.ts          ← 02E
│   │   │   └── DashboardMetricsService.ts  ← 02E
│   │   ├── adapters/
│   │   │   ├── MessagingPlatformAdapter.ts ← 02B
│   │   │   └── BedrockAdapter.ts           ← 02D
│   │   ├── router.ts                       ← 02A（初期化）、以降各02xが追加
│   │   ├── handler.ts                      ← 02A
│   │   └── package.json
│   │
│   ├── workers/                ← UNIT-03A〜03E（各Lambdaが独立）
│   │   ├── slack-ingestion/    ← 03A
│   │   ├── task-analysis/      ← 03B
│   │   ├── priority-scorer/    ← 03C
│   │   ├── task-executor/      ← 03D
│   │   └── automation-proposal/← 03E
│   │
│   ├── frontend/               ← UNIT-04A〜04E（同一コードベース、画面別追加）
│   │   ├── src/
│   │   │   ├── pages/
│   │   │   │   ├── AuthPage.tsx                    ← 04A
│   │   │   │   ├── IntegrationSettingsPage.tsx     ← 04A
│   │   │   │   ├── SwipeSessionPage.tsx            ← 04B
│   │   │   │   ├── NodeGraphPage.tsx               ← 04D
│   │   │   │   ├── DashboardPage.tsx               ← 04D
│   │   │   │   └── TaskManagerPage.tsx             ← 04E
│   │   │   ├── components/
│   │   │   │   ├── TaskCardComponent.tsx           ← 04B
│   │   │   │   ├── QuestionCardCarousel.tsx        ← 04B
│   │   │   │   ├── SummaryScreen.tsx               ← 04B
│   │   │   │   ├── AssignmentSelectorModal.tsx     ← 04C
│   │   │   │   └── DelegationPreviewModal.tsx      ← 04C
│   │   │   ├── api/            ← APIクライアント + MSW Mockハンドラー
│   │   │   └── hooks/
│   │   └── package.json
│   │
│   └── extension/              ← UNIT-05
│       ├── content-script.ts
│       ├── background.ts
│       ├── popup/Popup.tsx
│       └── manifest.json
│
├── infrastructure/             ← UNIT-01（Terraform + Terragrunt）
│   ├── modules/
│   └── environments/dev/
│
└── tsconfig.base.json
```

---

## 各ユニット定義

### UNIT-01: Foundation & Infrastructure
**責務**: 全AWSリソース・共有型定義の初期化  
**完了条件**: dev環境の全DynamoDBテーブル・API Gateway・Cognito・SQS・SNS・Step Fn・IAMロールがプロビジョニング済み。`src/shared/types/`が定義済み。

---

### UNIT-02A: Auth Core
**責務**: 認証エントリーポイント・ミドルウェア・ルーター初期化  
**含むコンポーネント**: BE-01 AuthController, Lambdaルーター/handler, Cognito JWT検証ミドルウェア  
**完了条件**: `/auth/register`, `/auth/login`, `/auth/logout`が動作。JWTで認証済エンドポイントへのアクセス制御が機能する。**`/auth/confirm`（Cognitoメール確認コード検証）が動作する（US-09 シナリオ2対応）**。  
**注記**: 他の02x系サブユニットが追加するルートの受け皿（router.ts）を確立する。

---

### UNIT-02B: Messaging Integration
**責務**: Slack OAuth・Webhook受信・タスク取り込みサービス  
**含むコンポーネント**: BE-05 IntegrationController, BE-06 WebhookController, SV-01 TaskIngestionService, AD-01 MessagingPlatformAdapter  
**完了条件**: Slack OAuthフローが完結。Webhookが即時200 OKを返し、SQSにイベントを投入できる。KMSでBot Tokenを暗号化保存できる。Slackスレッド返信検知（US-12対応）が機能する。監視チャンネル定義（US-14）が保存される。**監視対象外チャンネルからのイベントをフィルタリングしタスク取り込みを行わない（US-14 シナリオ4対応）**。重複タスクの自動統合（同一内容の重複排除）が機能する（US-01 シナリオ6対応）。  
**依存**: UNIT-02A（router/middleware）

---

### UNIT-02C: Swipe & Task API
**責務**: タスクCRUD・スワイプセッション管理  
**含むコンポーネント**: BE-02 TaskController, BE-03 SwipeSessionController, SV-02 SwipeSessionService  
**完了条件**: タスク一覧取得・作成（source:'manual'対応）・削除、セッション作成、スワイプ記録のAPIが動作する。questions[]フィールドの保存・取得（US-01/US-02 v5.1対応）が機能する。セッション中断（pauseSession）・再開（resumeSession）APIが動作する（US-01 シナリオ5対応）。**SV-02.getOrderedCards()は当日以前に登録された手動タスク（source:'manual'かつ前日以前のcreatedAt）をセッションに含める（US-13 シナリオ1 「習日のスワイプカード」対応）**。  
**依存**: UNIT-02A（router/middleware）

---

### UNIT-02D: Assignment & AI Orchestration
**責務**: 担当アサイン・AI推奨・Step Functions起動・Slack依頼送信  
**含むコンポーネント**: BE-04 AssignmentController, SV-03 AssignmentRecommendationService, SV-04 AIExecutionOrchestrator, SV-05 DelegationService, AD-02 BedrockAdapter  
**完了条件**: アサイン作成・推奨取得APIが動作。**`GET /assignments`（type/statusフィルター付きアサイン一覧）が動作する（US-04 シナリオ2・5・ US-05 シナリオ3対応）**。Step Functionsが起動できる。BedrockAdapter経由でClaude呼び出しが成功する。`DELETE /assignments/:id/execution`（AI実行中止）・`POST /assignments/:id/retry`（AI再実行）エンドポイントが動作する（US-04 シナリオ2・6対応）。`POST /assignments/:id/approve`（Step Functions waitForTaskToken 承認レスポンス）エンドポイントが動作する（US-04 シナリオ3対応）。`POST/GET /delegations/recipients`（依頼先登録・取得）が動作する（US-06 シナリオ5対応）。  
**依存**: UNIT-02A, UNIT-02C（タスク・セッション型）

---

### UNIT-02E: Analytics API
**責務**: タイムライン・ダッシュボード統計  
**含むコンポーネント**: BE-07 TimelineController, BE-08 DashboardController, SV-07 TimelineService, SV-08 DashboardMetricsService  
**完了条件**: `/timeline`, `/dashboard`が正しい集計値を返す。DynamoDB TTL設定（swipework_timeline_events）が有効。  
**依存**: UNIT-02A（router/middleware）

---

### UNIT-02F: Operation Logs API
**責務**: ブラウザ操作ログ受信・自動化学習サービス  
**含むコンポーネント**: BE-09 OperationLogController, SV-06 AutomationLearningService  
**完了条件**: `POST /operation-logs`がJWT認証付きで動作。パターンカウントがDynamoDBに保存される。  
**依存**: UNIT-02A（router/middleware）

---

### UNIT-03A: Slack Ingestion Worker
**責務**: SQSからSlackイベントを取得しSV-01.ingestSlackEventを呼び出す  
**含むコンポーネント**: AI-05 SlackIngestionWorker（`src/workers/slack-ingestion/handler.ts`）  
**完了条件**: SQSメッセージを受信してタスクがDynamoDBに登録される。Slackスレッド返信イベント（message.reply）を検知し、返信由来タスクを登録できる（US-12対応）。  
**依存**: UNIT-01のみ（SQS, IAM, DynamoDB）

---

### UNIT-03B: Task Analysis Worker
**責務**: Bedrockでタスク内容を分析し要約・分類を生成  
**含むコンポーネント**: AI-01 TaskAnalysisWorker（`src/workers/task-analysis/handler.ts`）  
**完了条件**: Step Functions Inputを受け取り、Bedrockを呼び出してsummary/suggestedActionを返す。**意思決定質問カード配列（questions[]）を生成する。各質問カードにYES次カード・NO時の代替カードを含めて事前生成する（US-01 シナリオ2・3対応）**。  
**依存**: UNIT-01のみ（IAM, Bedrock）

---

### UNIT-03C: Priority Scorer Worker
**責務**: タスクの優先度スコア（0〜100）を算出  
**含むコンポーネント**: AI-02 PriorityScorerWorker（`src/workers/priority-scorer/handler.ts`）  
**完了条件**: Step Functions Inputを受け取り、Bedrockを呼び出してscoreを返す。  
**依存**: UNIT-01のみ

---

### UNIT-03D: Task Executor + Step Functions
**責務**: Slackメッセージ送信（AI実作業）とStep Functionsステートマシンの完全実装  
**含むコンポーネント**: AI-03 AITaskExecutorWorker（`src/workers/task-executor/handler.ts`）, Step Functions state machine実装  
**完了条件**: Step Functionsが全ステート（TaskContextFetch→ApprovalCheck→**WaitForApproval（高重要度タスク時: SNS通知送信→waitForTaskToken）**→ExecuteTask→RecordResult→SendNotification）を正しく遷移する。Slackへのメッセージ送信が成功する。**最終失敗時（リトライ上限到達）に`FAILED`ステータスでDynamoDB更新し、当日中のタスクキューへ即時再追加する（US-04 シナリオ6対応）**。  
**依存**: UNIT-01のみ（Step Fn, IAM, Bedrock, Slack API）

---

### UNIT-03E: Automation Proposal Worker 【Phase 2 / MVP外】
**責務**: EventBridgeから起動し、操作パターン分析・提案カード生成  
**含むコンポーネント**: AI-04 AutomationProposalWorker（`src/workers/automation-proposal/handler.ts`）  
**完了条件**: EventBridgeトリガーで起動し、閾値到達パターンに対してBedrockで提案文を生成してswipework_tasksに登録する。  
**依存**: UNIT-01のみ
**注記**: **MVP除外**。US-05はMVPでは手動トリガー（「作業開始」ボタン）のみ。自動化提案（EventBridge夜間バッチ）はPhase 2実装予定。

---

### UNIT-04A: Auth & Integration UI
**責務**: ログイン画面・Slack連携設定画面  
**含むコンポーネント**: FE-01 AuthPage, FE-07 IntegrationSettingsPage  
**完了条件**: ログイン・新規登録フォームが動作。JWT取得後LocalStorageに保存。**新規登録後のCognitoメール確認コード入力→`/auth/confirm`呼び出し→ホーム画面遷移のフローが動作する（US-09 シナリオ2対応）**。JWTセッション期限切れ時のログイン画面リダイレクトが機能する（US-09 シナリオ4対応）。Slack OAuth画面へのリダイレクトが機能。PWA Service WorkerのPush通知受信設定が完了し、SNS通知をブラウザ通知として表示できる（US-04 シナリオ3・4・6対応）。Service Workerの通知アクションボタン（「承認」 / 「却下」）のクリックを検知し `POST /assignments/:id/approve` を呼び出す処理が動作する（US-04 シナリオ3対応）。  
**注記**: 他の04x系サブユニットが共有するAPIクライアント・認証状態管理を確立する先行ユニット（推奨）。

---

### UNIT-04B: Swipe Core UI
**責務**: スワイプセッションのメイン画面・カード表示・質問カード・サマリー  
**含むコンポーネント**: FE-02 SwipeSessionPage, FE-03 TaskCardComponent, FE-04 QuestionCardCarousel, FE-11 SummaryScreen  
**完了条件**: タスクカードのスタック表示、左右スワイプジェスチャー、質問カードカルーセル・サマリー画面がMSW Mock上で動作。質問カードの長押し（0.5秒）で音声補足入力モードが起動する（US-02 シナリオ4対応）。**返信由来カードの特別表示（「○○さんからの返信」ラベル・元依頼要約・返信内容要約）がMSW Mock上で動作する（US-12 シナリオ2対応）**。**アプリ再起動時に中断セッションを検知し、`GET /sessions/:sessionId`から残りカードを復元して再開できる（US-01 シナリオ5対応）**。  
**依存**: UNIT-01（型定義）、UNIT-04Aと並行可能（MSWで代替）

---

### UNIT-04C: Assignment & Delegation UI
**責務**: アサイン選択モーダル・他者依頼文プレビュー  
**含むコンポーネント**: FE-05 AssignmentSelectorModal, FE-06 DelegationPreviewModal  
**完了条件**: AI/手動/他者の3択が表示される。AI推奨がハイライト。高重要度タスク事前承認ダイアログ（承認/却下）が表示・動作する（US-04 シナリオ3対応）。依頼文プレビュー・編集・Slack送信・宛先新規作成フォームがMSW Mock上で動作する（US-06 シナリオ5対応）。  
**依存**: UNIT-01（型定義）、UNIT-04Aと並行可能（MSWで代替）

---

### UNIT-04D: Analytics UI
**責務**: ノード図・ダッシュボード画面  
**含むコンポーネント**: FE-08 NodeGraphPage, FE-09 DashboardPage  
**完了条件**: ノード図表示、ダッシュボードのAI代行率・件数がMSW Mock上で動作。**ノード図のタップ拡大・スクロール操作が動作する（US-07 シナリオ2対応）**。  
**依存**: UNIT-01（型定義）、UNIT-04Aと並行可能（MSWで代替）

---

### UNIT-04E: Task Manager UI
**責務**: 手動タスク追加・削除 + AIタスクステータス確認 + 手動作業記録  
**含むコンポーネント**: FE-10 TaskManagerPage  
**完了条件**:
- AIタスクのステータス（処理中・完了・エラー）がバッジ付きで一覧表示される
- 処理中タスクに「キャンセル」ボタンが表示され、タップで実行中止APIを呼び出せる
- 完了タスクの実行結果サマリー（実行内容・完了時刻）が表示される
- エラータスクに「再実行」ボタンが表示され、タップで再試行APIを呼び出せる
- 手動タスクの追加フォームと長押し削除がMSW Mock上で動作する
- 手動アサイン済みタスクの「作業開始」ボタン（ステータス「作業中」・開始時刻記録）が動作する（US-05 シナリオ1対応）
- 「作業中」タスクの「完了」ボタン（完了時刻記録・リスト除去）が動作する（US-05 シナリオ2対応）  
**依存**: UNIT-01（型定義）、UNIT-02D（AIExecutionOrchestrator ステータス取得API）、UNIT-02F（AutomationLearningService 作業記録API）、UNIT-04Aと並行可能（MSWで代替）

---

### UNIT-05: Browser Extension
**責務**: Chrome MV3拡張機能の全実装  
**含むコンポーネント**: EX-01 ContentScript, EX-02 BackgroundServiceWorker, EX-03 ExtensionPopup  
**完了条件**: 拡張インストール後、PC操作ログがBE-09（UNIT-02F実装済み）経由でDynamoDBに記録される。  
**依存**: UNIT-01, UNIT-02F（BE-09エンドポイント）
