# SwipeWork — コンポーネントメソッド定義

**作成日**: 2026-05-07  
**バージョン**: 1.0  
**注意**: 詳細なビジネスロジックはCONSTRUCTION Functional Designフェーズで定義

---

## BE-01: AuthController

```typescript
// POST /auth/register
register(req: { email: string; password: string }): Promise<{ userId: string; token: string }>

// POST /auth/login
login(req: { email: string; password: string }): Promise<{ token: string; expiresAt: string }>

// POST /auth/logout
logout(req: { token: string }): Promise<{ success: boolean }>

// POST /auth/confirm  (US-09 シナリオ2: Cognitoメール確認完了)
confirmSignUp(req: { email: string; code: string }): Promise<{ success: boolean }>
// 注: Cognito confirmSignUp APIを呼び出し、メール確認コードを検証。成功時はホーム画面へリダイレクト。
```

---

## BE-02: TaskController

```typescript
// GET /tasks?status=pending|completed|deleted
listTasks(userId: string, status?: TaskStatus): Promise<Task[]>

// POST /tasks
createTask(userId: string, req: { title: string; description: string; source: 'MANUAL' }): Promise<Task>

// DELETE /tasks/:taskId
deleteTask(userId: string, taskId: string): Promise<{ success: boolean }>
```

---

## BE-03: SwipeSessionController

```typescript
// POST /sessions
createSession(userId: string): Promise<{ sessionId: string; cards: TaskCard[] }>

// GET /sessions/:sessionId
getSession(userId: string, sessionId: string): Promise<{ session: SwipeSession; remainingCards: TaskCard[] }>

// POST /sessions/:sessionId/swipe
recordSwipe(
  userId: string,
  sessionId: string,
  req: { taskId: string; direction: 'RIGHT' | 'LEFT' }
): Promise<{ nextCard: TaskCard | null; isComplete: boolean }>
```

---

## BE-04: AssignmentController

```typescript
// POST /assignments
createAssignment(
  userId: string,
  req: { taskId: string; type: 'AI' | 'MANUAL' | 'OTHER'; delegateTo?: string }
): Promise<Assignment>

// GET /assignments?type=AI|MANUAL|OTHER&status=IN_PROGRESS|COMPLETED|FAILED|WORK_IN_PROGRESS  (US-04 シナリオ2・5 ・ US-05 シナリオ3)
listAssignments(userId: string, filters?: { type?: AssignmentType; status?: AssignmentStatus[] }): Promise<Assignment[]>

// GET /assignments/recommendation/:taskId
getRecommendation(userId: string, taskId: string): Promise<{
  recommendedType: 'AI' | 'MANUAL' | 'OTHER';
  confidence: number;
  reasons: string[];
}>

// DELETE /assignments/:id/execution  (US-04 シナリオ2: AI実行中止)
cancelExecution(userId: string, assignmentId: string): Promise<{ success: boolean }>

// POST /assignments/:id/retry  (US-04 シナリオ6: エラー後再実行)
retryExecution(userId: string, assignmentId: string): Promise<Assignment>

// POST /assignments/:id/approve  (US-04 シナリオ3: Step Functions waitForTaskToken 承認レスポンス)
approveExecution(userId: string, assignmentId: string, req: { approved: boolean }): Promise<{ success: boolean }>
// 注: サーバー側でtaskTokenを取得しSV-04.handleApprovalResponseへ委譲。taskTokenはクライアントに公開しない。

// POST /delegations/recipients  (US-06 シナリオ5: 依頼先新規登録)
addDelegationRecipient(
  userId: string,
  req: { slackUserId: string; displayName: string }
): Promise<{ recipientId: string }>

// GET /delegations/recipients  (依頼先候補一覧取得)
listDelegationRecipients(userId: string): Promise<Array<{ slackUserId: string; displayName: string }>>
```

---

## BE-05: IntegrationController

```typescript
// POST /integrations/slack/oauth  (Slack OAuthコールバック)
handleSlackOAuth(userId: string, req: { code: string; state: string }): Promise<{
  workspaceId: string;
  workspaceName: string;
  status: 'connected';
}>

// PUT /integrations/slack/channels
updateSlackChannels(userId: string, req: { channelIds: string[] }): Promise<{ success: boolean }>

// DELETE /integrations/slack
disconnectSlack(userId: string): Promise<{ success: boolean }>

// GET /integrations/status
getIntegrationStatus(userId: string): Promise<{
  slack: { connected: boolean; workspaceName?: string; channelCount: number };
  extension: { installed: boolean };
}>
```

---

## BE-06: WebhookController

```typescript
// POST /webhooks/slack  (即時200 OK → SQSへ非同期)
handleSlackEvent(
  headers: SlackWebhookHeaders,
  body: SlackEventPayload
): Promise<{ ok: true } | { challenge: string }>
// 注: URL verification challenge には即時応答。それ以外はSQSへ投入後に200 OK返却。
```

---

## BE-07: TimelineController

```typescript
// GET /timeline?from=ISO8601&to=ISO8601
getTimeline(
  userId: string,
  from?: string,
  to?: string
): Promise<TimelineEvent[]>
// 注: デフォルトは直近3ヶ月。3ヶ月超のデータは返さない。
```

---

## BE-08: DashboardController

```typescript
// GET /dashboard
getDashboard(userId: string): Promise<{
  aiRate: number;          // AI完了件数 ÷ 全タスク件数 (%)
  totalTasks: number;
  aiTasks: number;
  manualTasks: number;
  otherTasks: number;
  periodFrom: string;      // 集計開始日 (3ヶ月前)
  periodTo: string;        // 集計終了日 (今日)
}>
```

---

## BE-09: OperationLogController

```typescript
// POST /operation-logs
receiveOperationLog(
  userId: string,
  req: { url: string; clicks: ClickEvent[]; capturedAt: string }
): Promise<{ logId: string }>
```

---

## SV-01: TaskIngestionService

```typescript
ingestSlackEvent(slackEvent: SlackMessageEvent, userId: string): Promise<Task>

deduplicateTasks(userId: string, newTask: Task): Promise<Task>
// 重複検出: 同一slackMessageTsのタスクが既存の場合はマージ
```

---

## SV-02: SwipeSessionService

```typescript
createSession(userId: string): Promise<SwipeSession>

getOrderedCards(userId: string): Promise<TaskCard[]>
// AIが優先度スコア順に並び替えたTaskCard配列を返す

recordSwipe(sessionId: string, taskId: string, direction: SwipeDirection): Promise<SwipeResult>

pauseSession(sessionId: string): Promise<void>

resumeSession(sessionId: string): Promise<{ session: SwipeSession; remainingCards: TaskCard[] }>
```

---

## SV-03: AssignmentRecommendationService

```typescript
recommend(task: Task, userId: string): Promise<AssignmentRecommendation>
// 判定基準: 過去AI成功実績 / 学習済みパターン / タスク種別 / 人間的判断要否

hasAISuccessHistory(userId: string, taskType: string): Promise<boolean>

hasLearnedPattern(userId: string, taskPattern: string): Promise<boolean>
```

---

## SV-04: AIExecutionOrchestrator

```typescript
startExecution(assignment: Assignment): Promise<{ executionArn: string }>
// Step Functions ステートマシンを起動

getExecutionStatus(executionArn: string): Promise<ExecutionStatus>

handleApprovalResponse(executionArn: string, taskToken: string, approved: boolean): Promise<void>
// Step Functions の waitForTaskToken パターンで承認レスポンスを処理

cancelExecution(executionArn: string): Promise<{ success: boolean }>
// Step Functions 実行を強制中止（US-04 シナリオ2）

retryExecution(assignment: Assignment): Promise<{ executionArn: string }>
// エラー終了後に新規 Step Functions 実行を起動（US-04 シナリオ6）
```

---

## SV-05: DelegationService

```typescript
generateDelegationDraft(task: Task, userId: string): Promise<DelegationDraft>
// Bedrockで依頼文を生成。宛先候補も含む。

sendSlackDelegation(draft: DelegationDraft, targetSlackUserId: string): Promise<{
  messageTs: string;
  threadTs: string;
}>

addRecipient(userId: string, recipientData: { slackUserId: string; displayName: string }): Promise<{ recipientId: string }>
// 依頼先を新規登録（US-06 シナリオ5）

listRecipients(userId: string): Promise<Array<{ slackUserId: string; displayName: string }>>
// 登録済み依頼先一覧を取得（FE-06 宛先プルダウン用）
```

---

## SV-06: AutomationLearningService

```typescript
processOperationLog(log: OperationLog): Promise<void>
// パターン抽出・カウント更新

checkThreshold(userId: string, patternKey: string): Promise<{
  count: number;
  thresholdMet: boolean;  // 2〜3回で true
}>

generateAutomationProposal(userId: string, pattern: AutomationPattern): Promise<Task>
// 提案カードをswipework_tasksに翌日分として登録
```

---

## SV-07: TimelineService

```typescript
recordSwipeEvent(userId: string, swipe: SwipeRecord): Promise<TimelineEvent>

getTimeline(userId: string, from: Date, to: Date): Promise<TimelineEvent[]>

pruneOldEvents(userId: string): Promise<{ deletedCount: number }>
// 3ヶ月超のイベントを削除
```

---

## SV-08: DashboardMetricsService

```typescript
calculateMetrics(userId: string): Promise<DashboardMetrics>
// 過去3ヶ月を集計期間として計算
```

---

## AI-01: TaskAnalysisWorker Lambda

```typescript
// Step Functions Input
handler(event: {
  taskId: string;
  content: string;
  source: 'SLACK';
  sourceMetadata: SlackMessageMetadata;
}): Promise<{
  summary: string;           // AI生成要約（カード表示用）
  suggestedAction: string;   // 推奨アクション
  taskType: string;          // 分類（返信 / 作成 / 登録 / その他）
}>
```

---

## AI-02: PriorityScorerWorker Lambda

```typescript
// Step Functions Input
handler(event: {
  taskId: string;
  task: Task;
  userProfile: UserProfile;
}): Promise<{
  score: number;             // 0〜100
  factors: PriorityFactor[]; // スコア根拠
}>
```

---

## AI-03: AITaskExecutorWorker Lambda

```typescript
// Step Functions Input
// MVP: executionType は 'SLACK_MESSAGE' のみ
// Phase 2: 'CALENDAR_EVENT' | 'DOCS_UPDATE' を追加
handler(event: {
  assignmentId: string;
  task: Task;
  executionType: 'SLACK_MESSAGE';  // MVP scope
  requiresApproval: boolean;
}): Promise<ExecutionResult>

executeSlackMessage(params: SlackMessageParams): Promise<{ ts: string }>

// executeCalendarEvent / executeDocsUpdate は Phase 2（GCP OAuth要件のためMVP外）
```

---

## AI-04: AutomationProposalWorker Lambda

```typescript
// EventBridge Scheduler (夜間バッチ)
handler(event: ScheduledEvent): Promise<void>
// swipework_automation_patternsを全ユーザー走査し、閾値到達パターンの提案カードを生成
```

---

## AI-05: SlackIngestionWorker Lambda

```typescript
// SQS Consumer
handler(event: SQSEvent): Promise<void>
// SQSバッチからSlackイベントを取得 → SV-01.ingestSlackEvent を呼び出し
```

---

## AD-01: SlackAdapter

```typescript
sendMessage(botToken: string, channel: string, text: string, threadTs?: string): Promise<{ ts: string }>

listChannels(botToken: string): Promise<SlackChannel[]>

getUserList(botToken: string): Promise<SlackUser[]>

verifyRequestSignature(signingSecret: string, headers: SlackWebhookHeaders, rawBody: string): boolean
```

---

## AD-02: BedrockAdapter

```typescript
invoke(params: {
  prompt: string;
  systemPrompt: string;
  maxTokens?: number;    // デフォルト: 1024
  temperature?: number;  // デフォルト: 0.3
}): Promise<string>
// モデル: anthropic.claude-3-5-sonnet-20241022-v2:0
```

---

## AD-03: GoogleCalendarAdapter【Phase 2 / MVP外】

> GCPプロジェクトでのOAuth 2.0認証情報発行が必要なためMVP除外。

```typescript
// Phase 2 実装予定
createEvent(accessToken: string, event: {
  summary: string;
  startTime: string;  // ISO 8601
  endTime: string;
  attendees?: string[];
  description?: string;
}): Promise<{ eventId: string; htmlLink: string }>

updateEvent(accessToken: string, eventId: string, updates: Partial<CalendarEvent>): Promise<void>
```

---

## AD-04: GoogleDocsAdapter【Phase 2 / MVP外】

> GCPプロジェクトでのOAuth 2.0認証情報発行が必要なためMVP除外。

```typescript
// Phase 2 実装予定
createDocument(accessToken: string, params: {
  title: string;
  content: string;
  folderId?: string;
}): Promise<{ documentId: string; webViewLink: string }>

updateDocument(accessToken: string, documentId: string, content: string): Promise<void>
```

---

## EX-01: ContentScript（ブラウザ拡張）

```typescript
// ページロード時に自動実行
capturePageVisit(): void
// window.location.href をBackgroundServiceWorkerへ送信

captureClickEvent(element: HTMLElement): void
// クリック対象のselector / textをBackgroundServiceWorkerへ送信
```

---

## EX-02: BackgroundServiceWorker（ブラウザ拡張）

```typescript
// ContentScriptからのメッセージ受信
onMessage(message: OperationLogMessage): void

// バッファ送信（30秒ごと、またはバッファが10件以上になったら送信）
flushBuffer(): Promise<void>
// BE-09 POST /operation-logs を直接REST呼び出し

getAuthToken(): Promise<string | null>
// chrome.storage.local からJWT取得
```

---

## 共通型定義（抜粋）

```typescript
type TaskStatus = 'PENDING' | 'SWIPED_RIGHT' | 'SWIPED_LEFT' | 'ASSIGNED' | 'COMPLETED' | 'DELETED';
type AssignmentType = 'AI' | 'MANUAL' | 'OTHER';
type SwipeDirection = 'RIGHT' | 'LEFT';
type TaskSource = 'SLACK' | 'MANUAL' | 'AUTOMATION_PROPOSAL';

interface Task {
  taskId: string;
  userId: string;
  title: string;
  summary: string;          // AI生成
  source: TaskSource;
  sourceMetadata?: SlackMessageMetadata;
  status: TaskStatus;
  priorityScore: number;
  createdAt: string;        // ISO 8601
}

interface TaskCard {
  taskId: string;
  title: string;
  summary: string;
  sourceLabel: string;      // 例: "#general - @tanaka_san"
  priorityScore: number;
  sourceUrl: string;        // 元Slackメッセージへのリンク
}

interface TimelineEvent {
  eventId: string;
  userId: string;
  createdAt: string;
  taskTitle: string;
  swipeDirection: SwipeDirection;
  assignmentType: AssignmentType;
}

interface DashboardMetrics {
  aiRate: number;
  totalTasks: number;
  aiTasks: number;
  manualTasks: number;
  otherTasks: number;
  periodFrom: string;
  periodTo: string;
}
```
