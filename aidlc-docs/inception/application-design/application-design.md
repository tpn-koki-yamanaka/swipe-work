# SwipeWork — アプリケーション設計（統合版）

**作成日**: 2026-05-07  
**更新日**: 2026-05-08（v5.1対応）  
**バージョン**: 2.0  
**フェーズ**: INCEPTION - Application Design

---

## 目次

1. [アーキテクチャ概要](#1-アーキテクチャ概要)
2. [技術スタック決定](#2-技術スタック決定)
3. [コンポーネント一覧](#3-コンポーネント一覧)
4. [サービス定義](#4-サービス定義)
5. [コンポーネントメソッド（主要抜粋）](#5-コンポーネントメソッド主要抜粋)
6. [コンポーネント依存関係](#6-コンポーネント依存関係)
7. [システムデータフロー](#7-システムデータフロー)
8. [AWSアーキテクチャ](#8-awsアーキテクチャ)
9. [詳細ドキュメント参照](#9-詳細ドキュメント参照)

---

## 1. アーキテクチャ概要

SwipeWorkは以下の6レイヤーで構成されるサーバーレスアーキテクチャを採用する。

```
[Browser / Mobile PWA]
     React + Vite (TypeScript)
     S3 + CloudFront
          |
          | HTTPS
          v
[API Gateway HTTP API]
          |
          | Lambda Proxy
          v
[Monolithic Lambda (TypeScript)]  <-->  [DynamoDB (multi-table: 8 tables)]
          |                             [Amazon Cognito]
          |---> [Step Functions]  <-->  [Amazon Bedrock (Claude 3.5 Sonnet)]
          |---> [SQS]  -->  [AI Worker Lambda]
          |---> [Amazon SNS]  -->  [PWA Push]
          |
[Slack Events API]  -->  [API Gateway]  -->  [SQS]  -->  [Ingestion Lambda]
[Chrome Extension (MV3)]  -->  [API Gateway]  -->  [Monolithic Lambda]
[EventBridge Scheduler]  -->  [Automation Learning Lambda]
```

---

## 2. 技術スタック決定

| 領域 | 技術選定 | 決定理由 |
|---|---|---|
| フロントエンド | React + Vite (TypeScript) | PWA対応・スワイプUI最適 |
| ホスティング | Amazon S3 + CloudFront | フルAWS構成・低コスト |
| API | API Gateway **HTTP API** | 低レイテンシ・低コスト（AWS REST APIとは別物。RESTful HTTPスタイルで実装） |
| バックエンド | Monolithic Lambda (TypeScript) | 開発効率・デプロイ単純化 |
| データベース | DynamoDB マルチテーブル（8テーブル） | エンティティ別管理 |
| AI オーケストレーション | AWS Step Functions | ワークフロー可視化・再試行容易 |
| AI モデル | Amazon Bedrock Claude 3.5 Sonnet | 高品質・タスク分析最適 |
| プッシュ通知 | Amazon SNS + Web Push API | PWA標準プッシュ通知 |
| Slack連携 | Bot Token (xoxb-) + Events API | ワークスペース統合 |
| Slack非同期処理 | SQS + 別Lambda | 3秒タイムアウト回避 |
| ブラウザ拡張 | Chrome MV3 | Service Worker対応 |
| 拡張同期方式 | 直接REST API | シンプル実装 |
| IaC | Terraform + Terragrunt | Terraform管理 + Terragrunt でDRY構成・環境分離 |
| Lambda言語 | TypeScript (Node.js 20.x) | フロントエンドと統一 |
| 認証 | Amazon Cognito | AWS統合・JWT発行 |
| Slack Bot Token暗号化 | AWS KMS | セキュアな資格情報管理 |
| Google API認証 | ~~OAuth 2.0 / AWS Secrets Manager~~ **Phase 2 / MVP外** | GCPプロジェクト必要のためMVP除外。AI実行はMVPではSlack送信のみ |

---

## 3. コンポーネント一覧

### LAYER 1: フロントエンド（React/TypeScript PWA）

| ID | コンポーネント | 責務 | 対応ストーリー |
|---|---|---|---|
| FE-01 | AuthPage | 認証UI（新規登録・ログイン） | US-09 |
| FE-02 | SwipeSessionPage | スワイプ仕分けメイン画面 | US-01 |
| FE-03 | TaskCardComponent | 個別タスクカード表示 | US-01, US-02 |
| FE-04 | QuestionCardCarousel | 質問カード（1問ずつYES/NOスワイプ） | US-01, US-02 |
| FE-05 | AssignmentSelectorModal | AI/手動/他者のアサイン選択 + 高重要度タスク事前承認 | US-03, US-04 |
| FE-06 | DelegationPreviewModal | 他者依頼文プレビュー・編集・送信 | US-06 |
| FE-07 | IntegrationSettingsPage | Slack連携設定・拡張機能誘導 | US-14, US-11 |
| FE-08 | NodeGraphPage | 意思決定ノード図表示 | US-07 |
| FE-09 | DashboardPage | 貢献度ダッシュボード | US-08 |
| FE-10 | TaskManagerPage | 手動タスク追加・削除 + AIタスクステータス確認 | US-13, US-04 |
| FE-11 | SummaryScreen | 採用タグ確認・EXECUTE・アサイン選択 | US-01, US-02, US-03 |

### LAYER 2: バックエンド API（Monolithic Lambda / TypeScript）

| ID | コントローラー | 責務 | エンドポイント |
|---|---|---|---|
| BE-01 | AuthController | 認証・セッション管理 | POST /auth/* |
| BE-02 | TaskController | タスクCRUD | GET/POST/DELETE /tasks |
| BE-03 | SwipeSessionController | スワイプセッション管理 | POST/GET /sessions/* |
| BE-04 | AssignmentController | 担当アサイン記録・推奨取得 | POST/GET /assignments/* |
| BE-05 | IntegrationController | Slack OAuth・チャンネル設定 | /integrations/* |
| BE-06 | WebhookController | Slack Webhook受信（即時200→SQS） | POST /webhooks/slack |
| BE-07 | TimelineController | タイムラインイベント取得 | GET /timeline |
| BE-08 | DashboardController | ダッシュボード統計取得 | GET /dashboard |
| BE-09 | OperationLogController | 操作ログ受信 | POST /operation-logs |

### LAYER 3: ドメインサービス層

| ID | サービス | 責務 | 呼び出し元 |
|---|---|---|---|
| SV-01 | TaskIngestionService | Slack Events → Task変換・重複排除 | SlackIngestionWorker |
| SV-02 | SwipeSessionService | セッション作成・スワイプ処理 | BE-03 |
| SV-03 | AssignmentRecommendationService | AI/手動/他者の推奨判定 | BE-04 |
| SV-04 | AIExecutionOrchestrator | Step Functionsトリガー・監視 | BE-04 |
| SV-05 | DelegationService | 依頼文生成・Slack送信 | BE-04 |
| SV-06 | AutomationLearningService | 操作ログ学習・提案生成 | AI-04 (EventBridge) |
| SV-07 | TimelineService | タイムラインイベント記録・取得 | BE-07, SV-02 |
| SV-08 | DashboardMetricsService | AI代行率・件数統計計算 | BE-08 |

### LAYER 4: AI ワーカー（Step Functions + 個別Lambda）

| ID | ワーカー | 責務 | トリガー |
|---|---|---|---|
| AI-01 | TaskAnalysisWorker | タスク分析・要約・推奨アクション生成 | Step Functions |
| AI-02 | PriorityScorerWorker | 優先度スコア算出（0〜100） | Step Functions |
| AI-03 | AITaskExecutorWorker | AI実作業実行（Slack/Calendar/Docs） | Step Functions |
| AI-04 | AutomationProposalWorker | 自動化提案カード生成（夜間バッチ） | EventBridge 00:00 JST |
| AI-05 | SlackIngestionWorker | SQSからSlackイベント取得・タスク化 | SQS (SlackEventQueue) |

### LAYER 5: 外部連携アダプター

| ID | アダプター | 責務 | 対象サービス |
|---|---|---|---|
| AD-01 | MessagingPlatformAdapter（現: Slack） | メッセージ送信・チャンネル一覧・Webhook署名検証 | Slack Web API（アダプター交換で他プラットフォーム対応可） |
| AD-02 | BedrockAdapter | Claude 3.5 Sonnet呼び出し | Amazon Bedrock |
| AD-03 | GoogleCalendarAdapter **【Phase 2】** | 予定登録・変更 | Google Calendar API（GCP OAuth必要のためMVP外） |
| AD-04 | GoogleDocsAdapter **【Phase 2】** | 文書作成・編集 | Google Docs API（GCP OAuth必要のためMVP外） |

### LAYER 6: ブラウザ拡張機能（Chrome MV3）

| ID | コンポーネント | 責務 |
|---|---|---|
| EX-01 | ContentScript | URL・クリックイベントキャプチャ |
| EX-02 | BackgroundServiceWorker | 操作ログ集約・バッファリング・REST送信 |
| EX-03 | ExtensionPopup | ログイン状態・稼働状況表示 |

### LAYER 7: DynamoDB テーブル群

| テーブル名 | 主キー | 主な用途 |
|---|---|---|
| `swipework_users` | userId (PK) | ユーザー情報・Cognito紐づけ |
| `swipework_tasks` | taskId (PK) / userId-createdAt (GSI) | タスク全件 |
| `swipework_swipe_sessions` | sessionId (PK) / userId-status (GSI) | スワイプセッション |
| `swipework_assignments` | assignmentId (PK) / taskId (GSI) | 担当アサイン履歴 |
| `swipework_operation_logs` | logId (PK) / userId-createdAt (GSI) | ブラウザ操作ログ |
| `swipework_automation_patterns` | userId (PK) / patternId (SK) | 学習済みパターン・提案 |
| `swipework_timeline_events` | userId (PK) / createdAt (SK) | タイムラインイベント |
| `swipework_slack_integrations` | userId (PK) | Slack Bot Token・チャンネル設定 |

---

## 4. サービス定義

### SERVICE-01: HTTP API Service（Monolithic Lambda）

すべてのフロントエンドAPIリクエストを処理するモノリシックLambda。内部でExpressライクなルーターを使用し、BE-01〜BE-09に振り分ける。

**主要ルーティング（抜粋）**:
```
POST   /auth/register|login|logout
GET/POST/DELETE /tasks, /tasks/:taskId
POST/GET /sessions, /sessions/:sessionId, /sessions/:sessionId/swipe
POST/GET /assignments, /assignments/recommendation/:taskId
POST/PUT/DELETE/GET /integrations/slack/*
POST   /webhooks/slack
GET    /timeline, /dashboard
POST   /operation-logs
```

### SERVICE-02: Slack Ingestion Service（SQS Consumer）

Slack Events APIイベントをSQSから取得しタスクに変換。BE-06 WebhookControllerとタスク生成処理を分離し3秒タイムアウト問題を回避。

**トリガー**: SQS `SwipeWorkSlackEventQueue`

### SERVICE-03: AI Task Execution Workflow（Step Functions）

AIがタスクを代行実行するワークフロー。高重要度タスクはユーザー承認を要求。

```
[Start] → [TaskContextFetch] → [ApprovalCheck]
  ├─ 高重要度 → [WaitForApproval] → [ExecuteTask]
  └─ 通常    → [ExecuteTask]
[ExecuteTask] → [RecordResult] → [SendNotification] → [End]
```

**エラーハンドリング**: 最大2回リトライ（指数バックオフ）→ FAILED後即時タスクキューに再追加

### SERVICE-04: Automation Learning Service（EventBridge夜間バッチ）

毎夜00:00 JSTに操作ログを分析し、閾値（2〜3回）到達パターンから提案カードを生成。

### SERVICE-05: Timeline Auto-Expiry（DynamoDB TTL）

EventBridge + Lambdaバッチではなく **DynamoDB TTL** を使用。  
`swipework_timeline_events` の各アイテムに `ttl = createdAt + 90日`（Unix epoch秒）を付与し、DynamoDBが自動削除。Lambda・フルスキャン不要でコスト効率的。

### SERVICE-06: PWA Push Notification Service（SNS）

| イベント | 通知内容 |
|---|---|
| AI実行完了 | 「〇〇タスクがAIに完了されました」 |
| 承認要求 | 「確認が必要です: 〇〇を実行してよいですか？」 |
| 返信検知 | 「〇〇さんから返信が届きました」 |

---

## 5. コンポーネントメソッド（主要抜粋）

```typescript
// BE-03: スワイプ記録
recordSwipe(userId, sessionId, req: { taskId: string; direction: 'RIGHT' | 'LEFT' })
  : Promise<{ nextCard: TaskCard | null; isComplete: boolean }>

// BE-04: アサイン作成
createAssignment(userId, req: { taskId: string; type: 'AI' | 'MANUAL' | 'OTHER'; delegateTo?: string })
  : Promise<Assignment>

// SV-02: 優先度順カード取得
getOrderedCards(userId: string): Promise<TaskCard[]>

// SV-04: AI実行開始
startExecution(assignment: Assignment): Promise<{ executionArn: string }>
handleApprovalResponse(executionArn, taskToken, approved: boolean): Promise<void>

// SV-05: 依頼文生成・送信
generateDelegationDraft(task, userId): Promise<DelegationDraft>
sendSlackDelegation(draft, targetSlackUserId): Promise<{ messageTs, threadTs }>

// AD-02: Bedrock呼び出し
invoke(params: { prompt, systemPrompt, maxTokens?: number, temperature?: number }): Promise<string>
// モデル: anthropic.claude-3-5-sonnet-20241022-v2:0

// EX-02: バッファ送信（30秒 or 10件）
flushBuffer(): Promise<void>  // POST /operation-logs
```

### 共通型定義

```typescript
type TaskStatus = 'PENDING' | 'SWIPED_RIGHT' | 'SWIPED_LEFT' | 'ASSIGNED' | 'COMPLETED' | 'DELETED';
type AssignmentType = 'AI' | 'MANUAL' | 'OTHER';
type SwipeDirection = 'RIGHT' | 'LEFT';
type TaskSource = 'SLACK' | 'MANUAL' | 'AUTOMATION_PROPOSAL';

interface Task {
  taskId: string; userId: string; title: string; summary: string;
  source: TaskSource; sourceMetadata?: SlackMessageMetadata;
  status: TaskStatus; priorityScore: number; createdAt: string;
  questions?: Question[];  // v5.1: 質問カード用
}

interface TaskCard {
  taskId: string; title: string; summary: string;
  sourceLabel: string; priorityScore: number; sourceUrl: string;
}
```

---

## 6. コンポーネント依存関係

### 主要依存マトリクス（抜粋）

| コンポーネント | 依存先 |
|---|---|
| BE-03 SwipeSessionController | SV-02, swipework_swipe_sessions, swipework_tasks |
| BE-04 AssignmentController | SV-03, SV-04, SV-05, swipework_assignments |
| BE-06 WebhookController | AD-01 SlackAdapter（署名検証）, SQS |
| SV-04 AIExecutionOrchestrator | Step Functions, swipework_assignments |
| SV-05 DelegationService | AD-01 SlackAdapter, AD-02 BedrockAdapter |
| AI-03 AITaskExecutorWorker | AD-01 SlackAdapter（MVP）, AD-03 GoogleCalendar【Phase 2】, AD-04 GoogleDocs【Phase 2】 |
| FE-04 QuestionCardCarousel | BE-03 SwipeSessionController（質問取得） |
| FE-11 SummaryScreen | BE-03 SwipeSessionController, FE-05 AssignmentSelectorModal |
| AI-05 SlackIngestionWorker | SV-01, SQS |
| EX-02 BackgroundServiceWorker | BE-09 OperationLogController（直接REST） |

### 通信プロトコル

| 送信元 | 送信先 | プロトコル | 認証 |
|---|---|---|---|
| React PWA | API Gateway | HTTPS/REST | Cognito JWT |
| Chrome Extension | API Gateway | HTTPS/REST | Cognito JWT |
| Slack Events API | API Gateway | HTTPS/POST | Slack Signature |
| Monolithic Lambda | DynamoDB / Step Functions / SQS / SNS | AWS SDK | IAM Role |
| AI-03 Worker | Slack Web API / Google APIs | HTTPS/REST | Bot Token / OAuth 2.0 |
| AD-02 BedrockAdapter | Amazon Bedrock | AWS SDK | IAM Role |

---

## 7. システムデータフロー

### フロー1: Slackタスク取り込み → スワイプ仕分け

```
[Slack] --メンション/DM--> [Slack Events API] --POST /webhooks/slack-->
[BE-06 WebhookController] --即時200 OK--> [SQS: SlackEventQueue] -->
[AI-05 SlackIngestionWorker] --> [SV-01 TaskIngestionService] -->
[swipework_tasks (PENDING)] --> [Step Functions: AI-01 + AI-02] -->
[swipework_tasks (priorityScore更新)] --> [FE-02 SwipeSessionPage]
```

### フロー2: タスクタップ → 質問カード → EXECUTE → AI担当 → 実行 → 通知

```
[タスクタップ] --> [FE-04 QuestionCardCarousel] --> [ALL SET]
--> [FE-11 SummaryScreen] --> [EXECUTE] --> [FE-05 AssignmentSelectorModal]
[「AI」選択 POST /assignments] --> [BE-04] --> [SV-04.startExecution]
--> [Step Functions] --> [ApprovalCheck]
  ├─ 高重要度: [WaitForTaskToken] --> ユーザー承認待ち
  └─ 通常: [AI-03 AITaskExecutorWorker] --> Slackメッセージ送信（MVP）
--> [RecordResult] --> [SNS Push通知] --> [FE-02/FE-08 完了表示]
```

### フロー3: 他者アサイン → Slack依頼 → 返信フォローアップ

```
[「他者」選択] --> [FE-06 DelegationPreviewModal]
[POST /assignments {type:'OTHER'}] --> [BE-04] --> [SV-05]
--> [Slack: 依頼メッセージ送信] --> (宛先ユーザー返信)
--> [Slack Events API: thread_ts一致] --> [AI-05 --> SV-01]
--> [swipework_tasks: 返信由来タスク登録] --> [SNS Push通知]
--> [翌スワイプセッション: 返信カード表示]
```

### フロー4: ブラウザ拡張 → 操作ログ → 自動化提案

```
[ユーザー手動作業] --> [EX-01 ContentScript] --> [EX-02 BackgroundServiceWorker]
--> [POST /operation-logs] --> [swipework_operation_logs]
--> (EventBridge 00:00) --> [AI-04 AutomationProposalWorker]
--> [SV-06.checkThreshold: 2〜3回?] --> [Bedrock: 提案文生成]
--> [swipework_tasks: 翌日提案カード登録]
--> [翌スワイプセッション: 「AIが自動化できます」カード表示]
```

---

## 8. AWSアーキテクチャ

```
+-----------------------------------------------------------+
|                       AWS Cloud                           |
|                                                           |
|  Frontend Hosting                                         |
|  CloudFront Distribution + S3 Bucket (React PWA Build)   |
|                     | HTTPS                               |
|                     v                                     |
|  API Gateway HTTP API                                     |
|  /auth /tasks /sessions /assignments /integrations        |
|  /webhooks/slack /timeline /dashboard /operation-logs     |
|  Cognito JWT Authorizer                                   |
|                     |                                     |
|         +-----------+-----------+                         |
|         |                       |                         |
|         v                       v                         |
|  Monolithic Lambda (TS)   SQS: SlackEventQueue            |
|  BE-01 ~ BE-09           --> AI-05 SlackIngestionWorker  |
|         |                                                 |
|         +---> SNS (PWA Push Notification)                 |
|         |                                                 |
|         +---> Step Functions State Machine                |
|         |       +--> AI-01 TaskAnalysisWorker             |
|         |       +--> AI-02 PriorityScorerWorker           |
|         |       +--> AI-03 AITaskExecutorWorker           |
|         |                 +--> Amazon Bedrock             |
|         |                 +--> Slack Web API              |
|         |                 +--> Google Calendar API        |
|         |                 +--> Google Docs API            |
|         |                                                 |
|         +---> DynamoDB (8 Tables)                        |
|                                                           |
|  EventBridge Scheduler                                    |
|  00:00 JST --> AI-04 AutomationProposalWorker             |
|                                                           |
|  DynamoDB TTL: swipework_timeline_events                  |
|  ttl = createdAt+90日 で期限切れアイテムを自動削除          |
|                                                           |
|  Amazon Cognito User Pool (認証)                          |
|  AWS KMS (Slack Bot Token暗号化)                           |
|  AWS Secrets Manager (Google API認証情報)                  |
+-----------------------------------------------------------+

[Chrome MV3 Extension]
  EX-01 ContentScript
  EX-02 BackgroundServiceWorker --> POST /operation-logs

[Slack Workspace]
  Events API --> POST /webhooks/slack
```

---

## 9. 詳細ドキュメント参照

| ドキュメント | 内容 | パス |
|---|---|---|
| components.md | 全コンポーネント詳細定義（7レイヤー） | `application-design/components.md` |
| component-methods.md | TypeScriptメソッドシグネチャ全定義 | `application-design/component-methods.md` |
| services.md | サービス定義・フロー図・Slack OAuthフロー | `application-design/services.md` |
| component-dependency.md | 依存関係マトリクス・AWSアーキテクチャ詳細図 | `application-design/component-dependency.md` |

---

## スコープ確認

### MVPスコープ内
- Slack連携（Events API、Bot Token、OAuth）
- スワイプ仕分けUI
- AI担当実行（Step Functions）— Slackメッセージ送信のみ
- 他者アサイン（Slack依頼のみ）
- ブラウザ拡張（Chrome MV3）— **任意インストール。本アプリ利用の前提条件ではない**
- 自動化提案（夜間バッチ）— 拡張機能インストール時のみ有効
- タイムライン・ダッシュボード

### Phase 2（MVP外）
- Gmail連携（OAuth、タスク取り込み、メール送信）
- SNSシェア機能
- Google Calendar API連携（AD-03）— GCP OAuth必要
- Google Docs API連携（AD-04）— GCP OAuth必要
