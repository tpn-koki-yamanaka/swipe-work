# SwipeWork — コンポーネント定義

**作成日**: 2026-05-07  
**更新日**: 2026-05-08（v5.1対応）  
**バージョン**: 2.0

---

## アーキテクチャ概要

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
[Monolithic Lambda (TypeScript)]  ←→  [DynamoDB (multi-table)]
          |                            [Amazon Cognito]
          |──→ [Step Functions]  ←→  [Amazon Bedrock (Claude 3.5 Sonnet)]
          |──→ [SQS]  ──→  [AI Worker Lambda]
          |──→ [Amazon SNS]  ──→  [PWA Push]
          |
[Slack Events API]  ──→  [API Gateway]  ──→  [SQS]  ──→  [Ingestion Lambda]
[Chrome Extension (MV3)]  ──→  [API Gateway]  ──→  [Monolithic Lambda]
[EventBridge Scheduler]  ──→  [Automation Learning Lambda]
```

---

## LAYER 1: フロントエンド（React/TypeScript PWA）

### FE-01: AuthPage
**責務**: ユーザー認証UI（新規登録・ログイン）  
**対応ストーリー**: US-09  
**主要機能**:
- メールアドレス＋パスワードのフォーム
- Cognito JWT トークンの取得・ローカルストレージ保存
- 7日間セッション保持

---

### FE-02: SwipeSessionPage
**責務**: スワイプ仕分けのメイン画面  
**対応ストーリー**: US-01, US-05  
**主要機能**:
- タスクカードスタックの表示・管理
- 左右スワイプジェスチャーの検知
- セッション完了メッセージ表示
- セッション中断・再開の状態管理
- 次回起動時「作業中のタスクがあります」バナー表示（US-05 シナリオ3対応）

---

### FE-03: TaskCardComponent
**責務**: 個別タスクカードの表示  
**対応ストーリー**: US-01, US-02, US-12  
**主要機能**:
- タスクタイトル・依頼元（Slack）・優先度インジケーターの表示
- タップで質問カード（QuestionCardCarousel）へ遷移（即決定フェーズ開始）
- 長押しで保留メニュー表示
- 返信由来カードの特別表示（「〇〇さんからの返信」ラベル・元依頼要約・返信内容要約）（US-12 シナリオ2対応）

---

### FE-04: QuestionCardCarousel
**責務**: タスク詳細の質問カード（1問ずつYES/NOスワイプ）  
**対応ストーリー**: US-01, US-02  
**主要機能**:
- 1問ずつ質問カードを表示（カルーセル形式）
- YES（右）/ NO（左）スワイプで回答
- 採用タグの蓄積表示
- 全問回答後にALL SETボタン表示 → SummaryScreenへ遷移
- 長押し（0.5秒）で音声補足入力モード起動（US-02 シナリオ4対応）

---

### FE-05: AssignmentSelectorModal
**責務**: AI / 手動 / 他者の担当アサイン選択UI + 高重要度タスク事前承認  
**対応ストーリー**: US-03, US-04  
**主要機能**:
- SummaryScreen EXECUTE後に呼び出し（スワイプ直後ではない）
- AI推奨担当のハイライト表示（3択ボタン）
- 「他者」選択時の依頼文プレビュー画面への遷移
- 高重要度タスク事前承認ダイアログ（「承認」/「却下」ボタン）の表示（US-04 シナリオ3対応）

---

### FE-06: DelegationPreviewModal
**責務**: 他者への依頼文プレビュー・編集・送信UI  
**対応ストーリー**: US-06  
**主要機能**:
- AI生成依頼文の表示・編集
- Slack送信 / スキップの選択
- 宛先候補（Slackユーザー）の表示
- 「＋ 新規依頼先を追加」フォーム（名前・SlackユーザーID/チャンネル名入力・登録）（US-06 シナリオ5対応）

---

### FE-07: IntegrationSettingsPage
**責務**: Slack連携設定・ブラウザ拡張インストール誘導  
**対応ストーリー**: US-14, US-11  
**主要機能**:
- Slack OAuth認証フロー開始（OAuthリダイレクト）
- Slack監視チャンネルの選択・保存
- Chrome拡張インストールページへのリンク
- 連携ステータス表示（Slack: 連携済み / 未接続、拡張機能: インストール済み / 未）
- Slack連携の解除ボタン（US-14 シナリオ5対応）

---

### FE-08: NodeGraphPage
**責務**: 意思決定ノード図の表示  
**対応ストーリー**: US-07  
**主要機能**:
- グラフィカルノード図形式の表示
- タスクノード: タスクタイトル・採用/却下・担当アサイン先
- ノード間のつながりをビジュアル化
- 過去3ヶ月のデータのみ表示
- タップで拡大・スクロール操作（US-07 シナリオ2対応）

---

### FE-09: DashboardPage
**責務**: 貢献度ダッシュボードの表示  
**対応ストーリー**: US-08  
**主要機能**:
- AI代行率（%）の表示
- 総スワイプ件数・AI処理件数・手動件数・他者依頼件数の集計
- 過去3ヶ月分のみ集計

---

### FE-10: TaskManagerPage
**責務**: 手動タスク追加・削除 + AIタスクステータス確認 + 手動作業記録  
**対応ストーリー**: US-13, US-04（シナリオ2・5）, US-05（シナリオ1・2）  
**主要機能**:
- **AIタスクステータスセクション**
  - 処理中 / 完了 / エラー のステータスバッジ付きタスク一覧
  - 処理中タスクに対する「キャンセル」ボタン
  - 完了タスクの実行結果サマリー（実行内容・対象・完了時刻）
  - エラータスクに対する「再実行」ボタン
- **手動タスクセクション**
  - 手動タスク一覧表示
  - タスク追加フォーム（タイトル・概要入力）
  - 長押し→削除確認ダイアログ
- **手動作業記録セクション（US-05 シナリオ1・2）**
  - 手動アサイン済みタスクに「作業開始」ボタン（タップでステータス「作業中」に変更・開始時刻記録）
  - 「作業中」タスクに「完了」ボタン（タップで完了時刻記録・リストから除去）

---

### FE-11: SummaryScreen
**責務**: 採用タグ一覧確認・EXECUTEボタン・アサイン選択  
**対応ストーリー**: US-01, US-02, US-03  
**主要機能**:
- スワイプ仕分けで採用されたタスクの一覧表示（採用タグ付き）
- EXECUTEボタンで確定実行
- AssignmentSelectorModal（AI / 手動 / 他者）の呼び出し
- 「他者」選択時: DelegationPreviewModalへ遷移

---

## LAYER 2: バックエンド API（Monolithic Lambda / TypeScript）

### BE-01: AuthController
**責務**: 認証・セッション管理  
**対応ストーリー**: US-09  
**エンドポイント**: `POST /auth/register`, `POST /auth/login`, `POST /auth/logout`

---

### BE-02: TaskController
**責務**: タスクCRUD・一覧取得  
**対応ストーリー**: US-13  
**エンドポイント**: `GET /tasks`, `POST /tasks`, `DELETE /tasks/:taskId`

---

### BE-03: SwipeSessionController
**責務**: スワイプセッションの作成・スワイプ記録・状態管理  
**対応ストーリー**: US-01, US-02  
**エンドポイント**: `POST /sessions`, `GET /sessions/:sessionId`, `POST /sessions/:sessionId/swipe`

---

### BE-04: AssignmentController
**責務**: 担当アサインの記録・AI推奨取得  
**対応ストーリー**: US-03, US-04, US-05  
**エンドポイント**: `POST /assignments`, `GET /assignments/recommendation/:taskId`

---

### BE-05: IntegrationController
**責務**: Slack OAuth・チャンネル設定・連携状態管理  
**対応ストーリー**: US-14  
**エンドポイント**: `POST /integrations/slack/oauth`, `PUT /integrations/slack/channels`, `DELETE /integrations/slack`, `GET /integrations/status`

---

### BE-06: WebhookController
**責務**: Slack Events API のWebhook受信（即時200 OK→SQSへ非同期）  
**対応ストーリー**: US-14, US-12  
**エンドポイント**: `POST /webhooks/slack`

---

### BE-07: TimelineController
**責務**: タイムラインイベントの取得  
**対応ストーリー**: US-07  
**エンドポイント**: `GET /timeline`

---

### BE-08: DashboardController
**責務**: ダッシュボード統計の取得  
**対応ストーリー**: US-08  
**エンドポイント**: `GET /dashboard`

---

### BE-09: OperationLogController
**責務**: ブラウザ拡張機能からの操作ログ受信  
**対応ストーリー**: US-11, US-05  
**エンドポイント**: `POST /operation-logs`

---

## LAYER 3: ドメインサービス層

### SV-01: TaskIngestionService
**責務**: Slack Events → Task への変換・重複排除  
**呼び出し元**: SlackIngestionWorker（SQS consumer）

---

### SV-02: SwipeSessionService
**責務**: セッション作成・スワイプ処理・カード順序管理  
**呼び出し元**: BE-03

---

### SV-03: AssignmentRecommendationService
**責務**: AI/手動/他者の推奨担当判定  
**呼び出し元**: BE-04

---

### SV-04: AIExecutionOrchestrator
**責務**: Step Functions ワークフローのトリガー・状態監視  
**呼び出し元**: BE-04

---

### SV-05: DelegationService
**責務**: 依頼文生成・Slackメッセージ送信  
**呼び出し元**: BE-04

---

### SV-06: AutomationLearningService
**責務**: 操作ログの学習閾値チェック・提案タスク生成  
**呼び出し元**: AutomationLearningWorker（EventBridge夜間バッチ）

---

### SV-07: TimelineService
**責務**: タイムラインイベントの記録・取得・3ヶ月プルーニング  
**呼び出し元**: BE-07, SV-02

---

### SV-08: DashboardMetricsService
**責務**: AI代行率・件数統計の計算  
**呼び出し元**: BE-08

---

## LAYER 4: AI ワーカー（Step Functions + 個別Lambda）

### AI-01: TaskAnalysisWorker Lambda
**責務**: Bedrockでタスク内容を分析し、カード用要約と推奨アクションを生成  
**トリガー**: Step Functions ステート

---

### AI-02: PriorityScorerWorker Lambda
**責務**: タスクの優先度スコアを算出（緊急キーワード・送信者重要度）  
**トリガー**: Step Functions ステート

---

### AI-03: AITaskExecutorWorker Lambda
**責務**: Bedrockで実作業を実行  
**MVPスコープ**: Slackメッセージ送信のみ（`SLACK_MESSAGE`タイプ）  
**Phase 2**: Googleカレンダー予定作成（`CALENDAR_EVENT`）、Google Docs編集（`DOCS_UPDATE`）  
**トリガー**: Step Functions ステート

---

### AI-04: AutomationProposalWorker Lambda
**責務**: 学習済みパターンから自動化提案カードを生成  
**トリガー**: EventBridge Scheduler（夜間バッチ）

---

### AI-05: SlackIngestionWorker Lambda
**責務**: SQSキューからSlackイベントを取得してタスク化  
**トリガー**: SQS (SlackEventQueue)

---

## LAYER 5: 外部連携アダプター

### AD-01: MessagingPlatformAdapter（現実装: SlackAdapter）
**責務**: メッセージング基盤の送受信・チャンネル一覧・Webhook署名検証  
**使用元**: BE-05, BE-06, SV-05, AI-05  
**注記**: アダプターパターンにより、同一インターフェースを実装することで他のメッセージングプラットフォームへの切り替えが可能。コアビジネスロジック（BE-06, SV-05, AI-05）はプラットフォーム非依存。

---

### AD-02: BedrockAdapter
**責務**: Amazon Bedrock（Claude 3.5 Sonnet）の呼び出しラッパー  
**使用元**: AI-01, AI-02, AI-03, AI-04

---

### AD-03: GoogleCalendarAdapter【Phase 2 / MVP外】
**責務**: Google Calendar API（予定登録・変更）  
**使用元**: AI-03  
**除外理由**: GCPプロジェクトでのOAuth認証情報発行が必要なため、MVPのAWS完結方針と合わない

---

### AD-04: GoogleDocsAdapter【Phase 2 / MVP外】
**責務**: Google Docs/Sheets API（文書作成・編集）  
**使用元**: AI-03  
**除外理由**: GCPプロジェクトでのOAuth認証情報発行が必要なため、MVPのAWS完結方針と合わない

---

## LAYER 6: ブラウザ拡張機能（Chrome MV3）

> **開発形態**: PWA本体とは別の独立したパッケージとして開発・配布する（別ビルド・別リポジトリまたは同リポジトリ内の別ワークスペース）。  
> **利用前提**: 拡張機能は**任意インストール**であり、本アプリ利用の前提条件ではない。  
> 拡張機能なしでもスワイプ・AI実行・他者依頼・タイムライン・ダッシュボードのすべての主要機能が使える。  
> 拡張機能をインストールすることで**自動化提案機能（US-05/US-11）が追加で有効になる**。

### EX-01: ContentScript
**責務**: アクティブページのURL・クリックイベントのキャプチャ  
**動作**: インストール済みの場合、すべてのページに自動インジェクト

---

### EX-02: BackgroundServiceWorker
**責務**: 操作ログの集約・バッファリング・SwipeWork APIへの送信（直接REST）  
**動作**: MV3 Service Worker として常駐

---

### EX-03: ExtensionPopup
**責務**: 拡張機能ポップアップ（ログイン状態・稼働状況表示）  
**動作**: ツールバーアイコンクリックで表示

---

## LAYER 7: DynamoDB テーブル群

| テーブル名 | 主キー | 主な用途 |
|---|---|---|
| `swipework_users` | userId (PK) | ユーザー情報・Cognito紐づけ |
| `swipework_tasks` | taskId (PK) / userId-createdAt (GSI) | タスク全件 |
| `swipework_swipe_sessions` | sessionId (PK) / userId-status (GSI) | スワイプセッション |
| `swipework_assignments` | assignmentId (PK) / taskId (GSI) | 担当アサイン履歴 |
| `swipework_operation_logs` | logId (PK) / userId-createdAt (GSI) | ブラウザ操作ログ |
| `swipework_automation_patterns` | userId (PK) / patternId (SK) | 学習済みパターン・自動化提案 |
| `swipework_timeline_events` | userId (PK) / createdAt (SK) | タイムラインイベント（TTL属性付き・90日で自動削除） |
| `swipework_slack_integrations` | userId (PK) | Slack Bot Token・チャンネル設定 |
