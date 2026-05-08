# SwipeWork — コンポーネント依存関係

**作成日**: 2026-05-07  
**更新日**: 2026-05-08（v5.1対応）  
**バージョン**: 2.0

---

## 依存関係マトリクス

| コンポーネント | 依存先 |
|---|---|
| FE-01〜FE-11（Frontend） | API Gateway → Monolithic Lambda |
| BE-01 AuthController | Cognito |
| BE-02 TaskController | swipework_tasks |
| BE-03 SwipeSessionController | SV-02, swipework_swipe_sessions, swipework_tasks |
| BE-04 AssignmentController | SV-03, SV-04, SV-05, swipework_assignments |
| BE-05 IntegrationController | AD-01 SlackAdapter, swipework_slack_integrations |
| BE-06 WebhookController | AD-01 SlackAdapter (署名検証), SQS (SlackEventQueue) |
| BE-07 TimelineController | SV-07, swipework_timeline_events |
| BE-08 DashboardController | SV-08, swipework_assignments, swipework_timeline_events |
| BE-09 OperationLogController | swipework_operation_logs |
| SV-01 TaskIngestionService | swipework_tasks, swipework_slack_integrations, Step Functions |
| SV-02 SwipeSessionService | swipework_swipe_sessions, swipework_tasks |
| SV-03 AssignmentRecommendationService | swipework_assignments, swipework_automation_patterns, AD-02 BedrockAdapter |
| SV-04 AIExecutionOrchestrator | Step Functions, swipework_assignments |
| SV-05 DelegationService | AD-01 SlackAdapter, AD-02 BedrockAdapter, swipework_slack_integrations |
| SV-06 AutomationLearningService | swipework_automation_patterns, swipework_operation_logs, swipework_tasks |
| SV-07 TimelineService | swipework_timeline_events |
| SV-08 DashboardMetricsService | swipework_assignments, swipework_timeline_events |
| AI-01 TaskAnalysisWorker | AD-02 BedrockAdapter |
| AI-02 PriorityScorerWorker | AD-02 BedrockAdapter |
| AI-03 AITaskExecutorWorker | AD-01 SlackAdapter, swipework_assignments（MVP）/ AD-03 GoogleCalendarAdapter, AD-04 GoogleDocsAdapter（Phase 2） |
| AI-04 AutomationProposalWorker | AD-02 BedrockAdapter, swipework_automation_patterns, swipework_tasks |
| AI-05 SlackIngestionWorker | SV-01, SQS |
| EX-01 ContentScript | EX-02 BackgroundServiceWorker（メッセージ送信） |
| EX-02 BackgroundServiceWorker | BE-09 OperationLogController（直接REST） |

---

## システム全体データフロー図

### フロー1: Slackタスク取り込み → スワイプ仕分け

```
[Slack]
  │ メンション/DM
  ▼
[Slack Events API]
  │ POST /webhooks/slack
  ▼
[API Gateway]
  │
  ▼
[BE-06 WebhookController]  →  即時 200 OK
  │
  │ SQS.sendMessage
  ▼
[SQS: SlackEventQueue]
  │
  ▼
[AI-05 SlackIngestionWorker]
  │ SV-01.ingestSlackEvent
  ▼
[SV-01 TaskIngestionService]
  │ DynamoDB Write
  ▼
[swipework_tasks (PENDING)]
  │
  │ Step Functions起動（TaskAnalysis + PriorityScorer）
  ▼
[AI-01 TaskAnalysisWorker] ──→ [AD-02 BedrockAdapter]
  │ summary, suggestedAction
  ▼
[AI-02 PriorityScorerWorker] ──→ [AD-02 BedrockAdapter]
  │ priorityScore
  ▼
[swipework_tasks (PENDING + priorityScore更新)]
  │
  │ (ユーザーがアプリ起動)
  ▼
[FE-02 SwipeSessionPage]
  │ POST /sessions
  ▼
[BE-03 SwipeSessionController]
  │ SV-02.getOrderedCards（priorityScore順）
  ▼
[FE-03 TaskCardComponent 表示]
```

---

### フロー2: タスクタップ → QuestionCardCarousel → SummaryScreen → EXECUTE → AI担当 → 実行 → 通知

```
[FE-02 SwipeSessionPage]
  │ タスクカードタップ
  ▼
[FE-04 QuestionCardCarousel]
  │ 1問ずつ YES/NO スワイプ
  │ 採用タグ蓄積
  │ ALL SET ボタン
  ▼
[FE-11 SummaryScreen]
  │ EXECUTE ボタン
  │ POST /sessions/:id/execute
  ▼
[BE-03 SwipeSessionController]
  │ → FE-05 AssignmentSelectorModal 表示
  │
  │ POST /assignments { type: 'AI' }
  ▼
[BE-04 AssignmentController]
  │ SV-04.startExecution
  ▼
[SV-04 AIExecutionOrchestrator]
  │ Step Functions StartExecution
  ▼
[Step Functions: AI Task Execution Workflow]
  │
  ├─→ [ApprovalCheck]
  │       │ 高重要度?
  │       ├─ Yes → WaitForTaskToken (SNS通知) → ユーザー承認待ち
  │       └─ No  → [AI-03 AITaskExecutorWorker]
  │                    │
  │                    ├─→ [AD-01 SlackAdapter] (Slack送信 MVP)
  │                    ├─→ [AD-03 GoogleCalendarAdapter] 【Phase 2 / MVP外】
  │                    └─→ [AD-04 GoogleDocsAdapter] 【Phase 2 / MVP外】
  │
  └─→ [RecordResult]
          │ DynamoDB: Assignment完了
          │ SV-07.recordSwipeEvent → TimelineEvent
          ▼
      [SNS → PWA Push通知]
          │
          ▼
      [FE-02/FE-08: 完了通知表示]
```

---

### フロー3: 他者アサイン → Slack依頼送信 → 返信フォローアップ

```
[FE-05 AssignmentSelectorModal]
  │ 「他者」選択
  │ GET /assignments/recommendation → SV-03
  ▼
[FE-06 DelegationPreviewModal]
  │ AI生成依頼文表示
  │ POST /assignments { type: 'OTHER', delegateTo: slackUserId }
  ▼
[BE-04 AssignmentController]
  │ SV-05.generateDelegationDraft（BedrockAdapter使用）
  │ SV-05.sendSlackDelegation（SlackAdapter使用）
  ▼
[Slack: 依頼メッセージ送信]
  │
  │ (宛先ユーザーがスレッド返信)
  ▼
[Slack Events API: message event (thread_ts一致)]
  │
  ▼
[AI-05 SlackIngestionWorker → SV-01]
  │ source: SLACK, parentThreadTs一致
  ▼
[swipework_tasks: 新タスク（返信由来）登録]
  │
  ▼
[SNS → PWA Push通知: 「〇〇さんから返信が届きました」]
  │
  ▼
[翌スワイプセッション: 返信カード表示]
```

---

### フロー4: ブラウザ拡張 → 操作ログ → 自動化提案

```
[ユーザーがPCで手動作業]
  │
  ▼
[EX-01 ContentScript]
  │ URL・クリック情報をキャプチャ
  │ chrome.runtime.sendMessage
  ▼
[EX-02 BackgroundServiceWorker]
  │ バッファに蓄積（30秒 or 10件で送信）
  │ POST /operation-logs (JWT付き)
  ▼
[BE-09 OperationLogController]
  │ DynamoDB Write
  ▼
[swipework_operation_logs]
  │
  │ (毎夜00:00 EventBridge)
  ▼
[AI-04 AutomationProposalWorker]
  │ SV-06.checkThreshold（2〜3回到達？）
  │ BedrockAdapter: 提案文生成
  ▼
[swipework_tasks: 翌日の提案カード登録]
  │
  ▼
[翌スワイプセッション: 「この作業AIが自動化できます」カード表示]
```

---

### フロー5: AI実行キャンセル / 再実行（US-04 シナリオ2・6）

```
[FE-10 TaskManagerPage]
  │ 処理中タスクの「キャンセル」ボタンタップ
  │ DELETE /assignments/:id/execution
  ▼
[BE-04 AssignmentController]
  │ SV-04.cancelExecution(executionArn)
  ▼
[SV-04 AIExecutionOrchestrator]
  │ Step Functions StopExecution API
  ▼
[Step Functions: 実行中止]
  │
  ▼
[swipework_assignments: status=CANCELLED 更新]
  │
  ▼
[FE-10: バッジ「キャンセル済み」に更新]

（エラー終了後の再実行）
[FE-10 TaskManagerPage]
  │ エラータスクの「再実行」ボタンタップ
  │ POST /assignments/:id/retry
  ▼
[BE-04 AssignmentController]
  │ SV-04.retryExecution(assignment)
  ▼
[SV-04 AIExecutionOrchestrator]
  │ Step Functions StartExecution（新規実行ARN）
  ▼
[Step Functions: AI Task Execution Workflow（再実行）]
  │
  └─→ 通常実行フロー（フロー2）と同一
```

---

### フロー6: 手動タスク作業開始 / 完了記録（US-05 シナリオ1・2）

```
[FE-10 TaskManagerPage]
  │ 手動アサイン済みタスクの「作業開始」ボタンタップ
  │ POST /operation-logs { type: 'WORK_START', assignmentId }
  ▼
[BE-09 OperationLogController]
  │ DynamoDB Write（開始時刻）
  ▼
[swipework_operation_logs]
  │
  ▼
[FE-10: ステータス「作業中」・開始時刻表示に更新]

  │ 「完了」ボタンタップ
  │ POST /operation-logs { type: 'WORK_COMPLETE', assignmentId }
  ▼
[BE-09 OperationLogController]
  │ DynamoDB Write（完了時刻）
  │ SV-06.processOperationLog() → パターン抽出
  ▼
[FE-10: タスクをリストから除去 / タイムライン記録]
```

---

## AWSアーキテクチャ コンポーネントマップ

```
+──────────────────────────────────────────────────────────+
│                    AWS Cloud                              │
│                                                           │
│  +──────────────────────────────────────────────────+    │
│  │ Frontend Hosting                                  │    │
│  │  CloudFront Distribution                         │    │
│  │  S3 Bucket (React PWA Build)                     │    │
│  +──────────────────────────────────────────────────+    │
│                           |                               │
│                           | HTTPS                         │
│                           v                               │
│  +──────────────────────────────────────────────────+    │
│  │ API Layer                                         │    │
│  │  API Gateway (HTTP API)                          │    │
│  │  ├── /auth, /tasks, /sessions, ...               │    │
│  │  ├── /webhooks/slack                             │    │
│  │  └── Cognito JWT Authorizer                      │    │
│  +──────────────────────────────────────────────────+    │
│                           |                               │
│              +────────────+────────────+                  │
│              |                         |                  │
│              v                         v                  │
│  +────────────────────+   +──────────────────────────+   │
│  │ Monolithic Lambda   │   │ SQS: SlackEventQueue     │   │
│  │ (TypeScript)        │──→│                          │   │
│  │ BE-01 〜 BE-09      │   +──────────────────────────+   │
│  +────────────────────+              |                    │
│         |  |  |                      v                    │
│         |  |  |           +──────────────────────────+   │
│         |  |  |           │ AI-05 SlackIngestionWorker│   │
│         |  |  |           +──────────────────────────+   │
│         |  |  |                                           │
│         |  |  +──→ Amazon SNS (PWA Push)                 │
│         |  |                                              │
│         |  +──→ Step Functions                           │
│         |         State Machine                           │
│         |           |                                     │
│         |           +──→ AI-01 TaskAnalysisWorker         │
│         |           +──→ AI-02 PriorityScorerWorker       │
│         |           +──→ AI-03 AITaskExecutorWorker       │
│         |                    |                            │
│         |                    +──→ Amazon Bedrock          │
│         |                    +──→ Slack Web API (MVP)     │
│         |                    +──→ Google Calendar API (Phase 2)│
│         |                    +──→ Google Docs API (Phase 2)│
│         |                                                 │
│         +──→ DynamoDB (8 Tables)                         │
│              ├── swipework_users                          │
│              ├── swipework_tasks                          │
│              ├── swipework_swipe_sessions                 │
│              ├── swipework_assignments                    │
│              ├── swipework_operation_logs                 │
│              ├── swipework_automation_patterns            │
│              ├── swipework_timeline_events                │
│              └── swipework_slack_integrations             │
│                                                           │
│  EventBridge Scheduler                                    │
│  └── 00:00 JST → AI-04 AutomationProposalWorker          │
│                                                           │
│  DynamoDB TTL (swipework_timeline_events)                 │
│  └── ttl属性（createdAt+90日）で期限切れアイテムを自動削除   │
│                                                           │
│  Amazon Cognito User Pool (認証)                          │
│  AWS KMS (Slack Bot Token暗号化)                           │
│  AWS Secrets Manager (Google API認証情報)                  │
+──────────────────────────────────────────────────────────+

[Chrome MV3 Extension]
  EX-01 ContentScript
  EX-02 BackgroundServiceWorker ──→ POST /operation-logs
  EX-03 ExtensionPopup

[Slack Workspace]
  Events API ──→ POST /webhooks/slack
```

---

## 通信プロトコル一覧

| 送信元 | 送信先 | プロトコル | 認証 |
|---|---|---|---|
| React PWA | API Gateway | HTTPS/REST | Cognito JWT (Authorization header) |
| Chrome Extension | API Gateway | HTTPS/REST | Cognito JWT |
| Slack Events API | API Gateway | HTTPS/POST | Slack Signature (X-Slack-Signature) |
| Monolithic Lambda | DynamoDB | AWS SDK | IAM Role |
| Monolithic Lambda | Step Functions | AWS SDK | IAM Role |
| Monolithic Lambda | SQS | AWS SDK | IAM Role |
| Monolithic Lambda | SNS | AWS SDK | IAM Role |
| AI-03 Worker Lambda | Slack Web API | HTTPS/REST | Bot Token (xoxb-) |
| AI-03 Worker Lambda | Google APIs | HTTPS/REST | OAuth 2.0 Access Token |
| AD-02 BedrockAdapter | Amazon Bedrock | AWS SDK | IAM Role |
