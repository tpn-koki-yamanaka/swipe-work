# Application Design Plan — SwipeWork

**作成日**: 2026-05-07  
**フェーズ**: INCEPTION - Application Design  
**ステータス**: 完了

---

## 実行ステップ

### PART 1 — 設計質問・回答収集
- [x] Step 1: コンテキスト分析（requirements.md / stories.md 読み込み済み）
- [x] Step 2: 設計計画作成（本ファイル）
- [x] Step 3: 設計質問への回答収集（14問すべて回答済み）
- [x] Step 4: 回答の矛盾・曖昧さ分析（矛盾なし確認済み）

### PART 2 — 設計成果物生成
- [x] Step 5: components.md 生成
- [x] Step 6: component-methods.md 生成
- [x] Step 7: services.md 生成
- [x] Step 8: component-dependency.md 生成
- [x] Step 9: application-design.md（統合版）生成
- [x] Step 10: aidlc-state.md 更新

---

## 設計対象コンポーネント群（仮）

機能要件（FR-01〜FR-09）・14ストーリー・MVPスコープから導出した設計候補:

```
Frontend（PWA）
├── スワイプUI（SwipeSession）
├── タスクカード（TaskCard）
├── 担当アサイン（AssignmentSelector）
├── 連携設定（IntegrationSettings）
├── タイムライン（Timeline）
├── ダッシュボード（Dashboard）
└── タスク管理（TaskManager）

Backend（Lambda + API Gateway）
├── 認証 API（Auth）
├── タスク API（Task）
├── スワイプセッション API（SwipeSession）
├── 担当アサイン API（Assignment）
├── 連携設定 API（Integration）
├── タイムライン API（Timeline）
├── ダッシュボード API（Dashboard）
└── Slack Webhook受信（WebhookHandler）

AI・自動化層（Bedrock + Step Functions）
├── タスクカード生成エンジン（TaskCardGenerator）
├── 優先度スコアリング（PriorityScorer）
├── AI実作業実行（AITaskExecutor）
└── 自動化提案エンジン（AutomationProposer）

外部連携層
├── Slack Events API 受信処理（SlackEventProcessor）
├── Slack メッセージ送信（SlackMessageSender）
├── Google Calendar 操作（GoogleCalendarClient）
└── Google Docs/Sheets 操作（GoogleDocsClient）

ブラウザ拡張機能
├── 操作ログ記録（OperationLogger）
└── バックエンド同期（BackendSyncer）
```

---

## 設計判断質問

以下の質問に [Answer]: タグで回答してください。

---

### セクション1: フロントエンド技術

#### Question 1
PWAフロントエンドのUIフレームワークはどれを採用しますか？

A) React（Create React App / Vite）  
B) Vue 3（Vite）  
C) Next.js（React + SSR/SSG、Vercelも選択肢）  
D) Svelte / SvelteKit  
E) Other (please describe after [Answer]: tag below)

[Answer]: A

---

#### Question 2
PWAアプリのホスティング方法はどれを採用しますか？

A) Amazon S3 + CloudFront（静的ホスティング、フルAWS構成）  
B) AWS Amplify Hosting（CI/CDを含む統合環境）  
C) その他のホスティングサービス（Vercel / Netlify等）  
D) Other (please describe after [Answer]: tag below)

[Answer]: A

---

### セクション2: バックエンド・API設計

#### Question 3
API GatewayのAPIタイプはどちらを採用しますか？

A) HTTP API（低コスト・低レイテンシ、Lambdaプロキシ統合）  
B) REST API（豊富な機能：リクエスト変換・APIキー・使用量プランなど）  
C) Other (please describe after [Answer]: tag below)

[Answer]: A

---

#### Question 4
Lambda関数のデプロイモデルはどちらを採用しますか？

A) モノリシックLambda（1つのLambdaですべてのAPIルートを処理。Express.js等のルーターを使用）  
B) マイクロ関数（API/機能ごとに個別のLambda関数。例: auth-lambda, task-lambda等）  
C) 中間（機能ドメインごとにグループ化。例: auth-lambda, task-lambda, ai-lambda等）  
D) Other (please describe after [Answer]: tag below)

[Answer]: A

---

#### Question 5
DynamoDBのテーブル設計アプローチはどちらを採用しますか？

A) シングルテーブル設計（すべてのエンティティを1テーブルに格納。PK/SKのパターンで区別）  
B) エンティティ別マルチテーブル（User / Task / Session / Timeline などテーブルを分割）  
C) Other (please describe after [Answer]: tag below)

[Answer]: B

---

### セクション3: AI・非同期処理

#### Question 6
AI担当タスクのバックグラウンド実行（US-04）のオーケストレーションはどれを採用しますか？

A) AWS Step Functions（ワークフロー全体を状態機械で管理。可視化・再試行が容易）  
B) SQS + Lambda（シンプルキューイング。Step Functionsより軽量）  
C) EventBridge Pipes（イベント駆動でLambdaへ直接ルーティング）  
D) Other (please describe after [Answer]: tag below)

[Answer]: A

---

#### Question 7
AI実作業（Bedrock）に使用するモデルはどれを採用しますか？

A) Claude 3.5 Sonnet（高品質・バランス型。タスク分析・文章生成に最適）  
B) Claude 3 Haiku（低コスト・高速。シンプルなタスク分析向き）  
C) Claude 3 Opus（最高品質。複雑な業務判断向き）  
D) タスク種別ごとに使い分ける（例: 分析にSonnet、文章生成にHaiku等）  
E) Other (please describe after [Answer]: tag below)

[Answer]: A

---

### セクション4: リアルタイム通知

#### Question 8
AI実行完了などのリアルタイム通知（US-04）の実装方式はどれを採用しますか？

A) PWAプッシュ通知のみ（Web Push API + Service Worker。バックエンドからSNS経由で送信）  
B) WebSocket（API Gateway WebSocket API）＋ PWAプッシュ通知のハイブリッド  
C) ポーリング（フロントエンドが定期的にAPIを確認）＋ PWAプッシュ通知  
D) Other (please describe after [Answer]: tag below)

[Answer]: A

---

### セクション5: Slack連携

#### Question 9
SlackのBotトークンタイプはどちらを使用しますか？

A) Bot Token（`xoxb-`）のみ。SlackアプリがワークスペースにインストールされたBot権限で動作  
B) User Token（`xoxp-`）も取得。ユーザー本人として送信・受信が可能  
C) Other (please describe after [Answer]: tag below)

[Answer]: A

---

#### Question 10
Slack Webhook受信（Events API）で3秒タイムアウト問題を回避する非同期処理パターンはどれを採用しますか？

A) Lambda → 即時200 OK返却 → SQSに非同期プッシュ → 別Lambda処理  
B) Lambda → 即時200 OK返却 → EventBridgeイベント発行 → 別Lambda処理  
C) Lambda → 即時200 OK返却 → Step Functions起動  
D) Other (please describe after [Answer]: tag below)

[Answer]: A

---

### セクション6: ブラウザ拡張機能

#### Question 11
ブラウザ拡張機能（US-11）のサポート対象ブラウザはどれですか？（複数選択可）

A) Google Chrome（Manifest V3）  
B) Microsoft Edge（Chromium系・Chrome拡張と互換性あり）  
C) Firefox  
D) Other (please describe after [Answer]: tag below)

[Answer]: A

---

#### Question 12
ブラウザ拡張機能のバックエンド同期方式はどちらを採用しますか？

A) 直接REST API呼び出し（拡張機能からSwipeWork APIへ直接送信）  
B) ローカルストレージに蓄積 → 拡張機能のバックグラウンドサービスが定期的にAPI送信  
C) Other (please describe after [Answer]: tag below)

[Answer]: A

---

### セクション7: インフラ・IaC

#### Question 13
AWSインフラのIaC（Infrastructure as Code）はどのツールを使用しますか？

A) AWS CDK（TypeScript）  
B) AWS SAM（Serverless Application Model）  
C) Terraform  
D) CloudFormation（生YAML/JSON）  
E) Other (please describe after [Answer]: tag below)

[Answer]: C

---

#### Question 14
Lambda関数の実装言語はどれを採用しますか？

A) TypeScript（Node.js 20.x）  
B) Python 3.12  
C) フロントエンドと同じ言語に統一（Question 1の選択に合わせる）  
D) Other (please describe after [Answer]: tag below)

[Answer]: C

---
