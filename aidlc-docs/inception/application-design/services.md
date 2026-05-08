# SwipeWork — サービス定義

**作成日**: 2026-05-07  
**バージョン**: 1.0

---

## サービス構成概要

SwipeWorkのサービス層は以下の3グループで構成される:

| グループ | サービス | 役割 |
|---|---|---|
| **API サービス** | HTTP API Lambda (モノリシック) | フロントエンドからのリクエスト処理 |
| **非同期ワーカー** | SlackIngestionWorker / AutomationProposalWorker | SQS・EventBridgeトリガーの非同期処理 |
| **Step Functions ワークフロー** | AI Task Execution Workflow | AI実作業のオーケストレーション |

---

## SERVICE-01: HTTP API Service（Monolithic Lambda）

### 概要
すべてのフロントエンドAPIリクエストを処理するモノリシックLambda関数。  
内部でExpressライクなルーターを使用し、コントローラー（BE-01〜BE-09）に振り分ける。

### 起動トリガー
- API Gateway HTTP API

### 主要ルーティング

```
POST   /auth/register          → AuthController.register
POST   /auth/login             → AuthController.login
POST   /auth/logout            → AuthController.logout
POST   /auth/confirm           → AuthController.confirmSignUp

GET    /tasks                  → TaskController.listTasks
POST   /tasks                  → TaskController.createTask
DELETE /tasks/:taskId          → TaskController.deleteTask

POST   /sessions               → SwipeSessionController.createSession
GET    /sessions/:sessionId    → SwipeSessionController.getSession
POST   /sessions/:sessionId/swipe → SwipeSessionController.recordSwipe

POST   /assignments            → AssignmentController.createAssignment
GET    /assignments            → AssignmentController.listAssignments
GET    /assignments/recommendation/:taskId → AssignmentController.getRecommendation
DELETE /assignments/:id/execution → AssignmentController.cancelExecution
POST   /assignments/:id/retry  → AssignmentController.retryExecution
POST   /assignments/:id/approve → AssignmentController.approveExecution

POST   /delegations/recipients → AssignmentController.addDelegationRecipient
GET    /delegations/recipients → AssignmentController.listDelegationRecipients

POST   /integrations/slack/oauth   → IntegrationController.handleSlackOAuth
PUT    /integrations/slack/channels → IntegrationController.updateSlackChannels
DELETE /integrations/slack         → IntegrationController.disconnectSlack
GET    /integrations/status        → IntegrationController.getIntegrationStatus

POST   /webhooks/slack         → WebhookController.handleSlackEvent

GET    /timeline               → TimelineController.getTimeline
GET    /dashboard              → DashboardController.getDashboard
POST   /operation-logs         → OperationLogController.receiveOperationLog
```

### 依存サービス
- Amazon Cognito（JWT検証）
- DynamoDB（全テーブル）
- Step Functions（AI実行トリガー）
- SQS（Webhookの非同期投入）
- Amazon SNS（PWAプッシュ通知送信）
- SlackAdapter（OAuth・チャンネル一覧）
- BedrockAdapter（アサイン推奨）

---

## SERVICE-02: Slack Ingestion Service（SQS Consumer Lambda）

### 概要
Slack Events API から届いたイベントをSQSから取得し、タスクに変換する非同期サービス。  
3秒タイムアウト問題を回避するため、Webhook受信（BE-06）とタスク生成処理を分離する。

### 起動トリガー
- SQS Queue: `SwipeWorkSlackEventQueue`（BE-06 WebhookControllerが投入）

### 処理フロー

```
SQS受信
  → Slackイベント種別判定
      ├─ app_mention / message.im → SV-01.ingestSlackEvent()
      ├─ message (監視チャンネル内) → SV-01.ingestSlackEvent()
      └─ その他 → 無視してSQSメッセージを削除

SV-01.ingestSlackEvent()
  → ユーザーのSlack連携設定確認（swipework_slack_integrations）
  → SV-01.deduplicateTasks() で重複チェック
  → AI-01 TaskAnalysisWorker を Step Functions で起動
  → AI-02 PriorityScorerWorker を Step Functions で起動
  → swipework_tasks にタスクを保存（status: PENDING）
```

### 依存サービス
- DynamoDB: swipework_tasks, swipework_slack_integrations
- SlackAdapter（メッセージ取得）
- Step Functions（TaskAnalysis / PriorityScorer）

---

## SERVICE-03: AI Task Execution Workflow（Step Functions）

### 概要
AIがタスクを代行実行するワークフロー。  
`AssignmentController.createAssignment(type='AI')` から起動される。

### ステートマシン定義

```
[Start]
  │
  ▼
[TaskContextFetch]  ─── Lambda: タスク詳細取得
  │
  ▼
[ApprovalCheck]  ─── Lambda: 高重要度タスク判定
  │                   (Slack送信・ファイル削除・カレンダー招待)
  ├─ 高重要度 ──→ [WaitForApproval]  ─── waitForTaskToken
  │                   │                   SNSでユーザーへプッシュ通知
  │                   │ Approve/Reject
  │                   ▼
  └─ 通常 ──────→ [ExecuteTask]  ─── AI-03 AITaskExecutorWorker Lambda
                      │               (MVP: Slackメッセージ送信のみ)
                      │               (Phase 2: Calendar / Docs 追加)
                      ▼
               [RecordResult]  ─── DynamoDB: Assignment status更新
                      │             Timeline event記録
                      ▼
               [SendNotification]  ─── SNS → PWAプッシュ通知
                      │
                      ▼
                    [End]
```

### エラーハンドリング
- リトライ: 最大2回（指数バックオフ）
- 最終失敗時: `FAILED`ステータスでDynamo更新 → 即時タスクキューに再追加（v5.1: US-04 Scenario 6対応）

### 依存サービス
- AI-03 AITaskExecutorWorker Lambda
- Amazon SNS
- DynamoDB: swipework_assignments, swipework_timeline_events
- SlackAdapter（MVP）
- GoogleCalendarAdapter, GoogleDocsAdapter（Phase 2 / MVP外）

---

## SERVICE-04: Automation Learning Service（EventBridge夜間バッチ）

### 概要
毎夜ユーザーの操作ログを分析し、自動化閾値（2〜3回）に達したパターンを検出して翌日の提案カードを生成する。

### 起動トリガー
- EventBridge Scheduler: 毎日 00:00 JST

### 処理フロー

```
全ユーザーをスキャン（swipework_automation_patterns）
  │
  ▼
各ユーザーの操作パターンを確認
  │
  ├─ 閾値未達 → スキップ
  │
  └─ 閾値到達（2〜3回）→ AI-04 AutomationProposalWorker 起動
                          │
                          ▼
                      Bedrock で提案文生成
                          │
                          ▼
                      swipework_tasks に翌日の提案カード登録
                      (source: AUTOMATION_PROPOSAL)
```

### 依存サービス
- DynamoDB: swipework_automation_patterns, swipework_tasks
- AI-04 AutomationProposalWorker Lambda
- BedrockAdapter

---

## SERVICE-05: Timeline Auto-Expiry（DynamoDB TTL）

### 概要
3ヶ月超のタイムラインイベントを DynamoDB TTL 機能で自動削除する。  
EventBridge + Lambda によるバッチスキャン・削除方式は採用しない。

### 実装方式
- `swipework_timeline_events` テーブルに `ttl` 属性（Unix epoch 秒）を追加
- タイムラインイベント書き込み時に `ttl = createdAt + 90日` をセット
- DynamoDB TTL を有効化すると、期限切れアイテムをサービス側で自動削除
- 削除はバックグラウンドで実行（通常数分〜48時間以内）

### メリット
- Lambda / EventBridge Scheduler が不要（インフラ削減）
- テーブルのフルスキャンが発生しない（コスト削減）
- DynamoDB Streams と組み合わせることで削除イベントの検知も可能

### 設定
```
テーブル: swipework_timeline_events
TTL属性名: ttl
値の型: Number（Unix timestamp 秒）
設定方法: Terraform aws_dynamodb_table の ttl ブロックで有効化
```

---

## SERVICE-06: PWA Push Notification Service（SNS）

### 概要
AI実行完了・承認要求・返信検知などのリアルタイム通知を PWA Push として配信。

### 通知種別

| イベント | トリガー | 通知内容 |
|---|---|---|
| AI実行完了 | Step Functions SERVICE-03完了 | 「〇〇タスクがAIに完了されました」 |
| 承認要求 | Step Functions ApprovalCheck | 「確認が必要です: 〇〇を実行してよいですか？」 |
| 返信検知 | SlackIngestionWorker | 「〇〇さんから返信が届きました」 |

### 実装方式
- Lambda（SERVICE-01または各Worker）→ Amazon SNS → Web Push Protocol（RFC 8030）
- Service Worker（フロントエンド）が受信して表示

---

## Slack OAuth フロー（SERVICE-01内）

```
[Frontend]                    [SwipeWork API]              [Slack]
    │                               │                          │
    │ GET /integrations/slack/auth  │                          │
    │──────────────────────────────→│                          │
    │    redirect to Slack OAuth    │                          │
    │←──────────────────────────────│                          │
    │                               │                          │
    │─── Slackの同意画面 ──────────────────────────────────────→│
    │←── code付きリダイレクト ─────────────────────────────────│
    │                               │                          │
    │ POST /integrations/slack/oauth │                         │
    │──────────────────────────────→│                          │
    │                               │ POST /oauth.v2.access    │
    │                               │─────────────────────────→│
    │                               │←── bot_token, workspace──│
    │                               │                          │
    │                               │ bot_token を暗号化して    │
    │                               │ DynamoDB に保存          │
    │                               │                          │
    │←── { workspaceId, status }───│                          │
```
