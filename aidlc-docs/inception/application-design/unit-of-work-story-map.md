# SwipeWork — ユニット・ストーリーマップ

**作成日**: 2026-05-07  
**更新日**: 2026-05-08（v5.1対応）  
**バージョン**: 4.0（UNIT-03E Phase2除外・コンポーネント更新）

---

## ストーリー → ユニット マッピング

| ストーリーID | タイトル | Backend | AI Worker | Frontend |
|---|---|---|---|---|
| US-09 | アカウント作成・ログイン | UNIT-02A | — | UNIT-04A |
| US-14 | Slack連携設定 | UNIT-02B | — | UNIT-04A |
| US-12 | Slack返信フォローアップ | UNIT-02B | UNIT-03A | — |
| US-01 | スワイプセッション開始・仕分け | UNIT-02C | UNIT-03B, 03C | UNIT-04B |
| US-02 | 意思決定ログ確認 | UNIT-02C | — | UNIT-04B |
| US-03 | 担当アサイン選択 | UNIT-02D | UNIT-03B, 03C | UNIT-04C |
| US-04 | AI担当タスク実行 | UNIT-02D | UNIT-03D | UNIT-04C |
| US-06 | 他者へのSlack依頼 | UNIT-02D | — | UNIT-04C |
| US-07 | 意思決定タイムライン | UNIT-02E | — | UNIT-04D |
| US-08 | 貢献度ダッシュボード | UNIT-02E | — | UNIT-04D |
| US-13 | 手動タスク管理 | UNIT-02C | — | UNIT-04E |
| US-05 | 自動化学習・提案（MVP:手動トリガーのみ） | UNIT-02F | **UNIT-03E【Phase2/MVP外】** | UNIT-05 |
| US-11 | ブラウザ拡張機能インストール | UNIT-02F | — | UNIT-05 |
| US-10 | Gmail連携設定 | **Phase 2 / MVP外** | — | — |

---

## ユニット別ストーリー一覧

### UNIT-01: Foundation
ストーリー対応なし。全ユニットのインフラ基盤。

---

### UNIT-02A: Auth Core
| ストーリー | 実装内容 |
|---|---|
| US-09（Backend部分） | AuthController（register/login/logout）、JWT検証ミドルウェア、Lambdaエントリーポイント |

---

### UNIT-02B: Messaging Integration
| ストーリー | 実装内容 |
|---|---|
| US-14（Backend部分） | IntegrationController（Slack OAuth・チャンネル設定）、MessagingPlatformAdapter |
| US-12（Backend部分） | WebhookController（即時200→SQS投入）、TaskIngestionService（返信タスク登録） |

---

### UNIT-02C: Swipe & Task API
| ストーリー | 実装内容 |
|---|---|
| US-01（Backend部分） | SwipeSessionController（セッション作成・スワイプ記録）、SwipeSessionService |
| US-02（Backend部分） | TaskController（タスク取得） |
| US-13（Backend部分） | TaskController（タスク作成・削除） |

---

### UNIT-02D: Assignment & AI Orchestration
| ストーリー | 実装内容 |
|---|---|
| US-03（Backend部分） | AssignmentController（アサイン作成・推奨取得）、AssignmentRecommendationService |
| US-04（Backend部分） | AIExecutionOrchestrator（Step Functions起動・承認フロー）、BedrockAdapter |
| US-06（Backend部分） | DelegationService（依頼文生成・Slack送信） |

---

### UNIT-02E: Analytics API
| ストーリー | 実装内容 |
|---|---|
| US-07（Backend部分） | TimelineController、TimelineService（記録・取得・TTL） |
| US-08（Backend部分） | DashboardController、DashboardMetricsService（AI代行率計算） |

---

### UNIT-02F: Operation Logs API
| ストーリー | 実装内容 |
|---|---|
| US-05（Backend部分） | OperationLogController（ログ受信）、AutomationLearningService（パターン学習） |
| US-11（Backend部分） | OperationLogController（拡張機能からの送信先エンドポイント） |

---

### UNIT-03A: Slack Ingestion Worker
| ストーリー | 実装内容 |
|---|---|
| US-12, US-14（AI部分） | AI-05: SQSからSlackイベント受信 → SV-01.ingestSlackEvent呼び出し |

---

### UNIT-03B: Task Analysis Worker
| ストーリー | 実装内容 |
|---|---|
| US-01（AI部分） | AI-01: タスク要約・分類生成（カード表示用summary）|
| US-03（AI部分） | AI-01: タスク種別分類（推奨アサイン判定の入力） |

---

### UNIT-03C: Priority Scorer Worker
| ストーリー | 実装内容 |
|---|---|
| US-01（AI部分） | AI-02: 優先度スコア算出（カード表示順序） |
| US-03（AI部分） | AI-02: 優先度スコア（推奨アサイン判定の入力） |

---

### UNIT-03D: Task Executor + Step Functions
| ストーリー | 実装内容 |
|---|---|
| US-04（AI部分） | AI-03: Slackメッセージ送信（AI実作業）、Step Functionsステートマシン完全実装 |

---

### UNIT-03E: Automation Proposal Worker 【Phase 2 / MVP外】
| ストーリー | 実装内容 |
|---|---|
| US-05（AI部分） | AI-04: EventBridgeバッチ、閾値到達パターンの提案カード生成。**MVP除外**—MVPではUS-05は手動トリガー（「作業開始」／「完了」ボタン）のみ実装。 |

---

### UNIT-04A: Auth & Integration UI
| ストーリー | 実装内容 |
|---|---|
| US-09（Frontend部分） | FE-01 AuthPage（ログイン・登録フォーム、JWT保存） |
| US-14（Frontend部分） | FE-07 IntegrationSettingsPage（Slack OAuth・チャンネル設定・連携状態表示） |

---

### UNIT-04B: Swipe Core UI
| ストーリー | 実装内容 |
|---|---|
| US-01（Frontend部分） | FE-02 SwipeSessionPage（スワイプジェスチャー・カードスタック・完了メッセージ） |
| US-01, 02（Frontend部分） | FE-03 TaskCardComponent（カード表示・優先度インジケーター） |
| US-01, 02（Frontend部分） | FE-04 QuestionCardCarousel（1問ずつYES/NOスワイプ・採用タグ蓄積） |
| US-01, 02, 03（Frontend部分） | FE-11 SummaryScreen（採用タグ一覧・EXECUTEボタン・アサイン選択） |

---

### UNIT-04C: Assignment & Delegation UI
| ストーリー | 実装内容 |
|---|---|
| US-03, 04（Frontend部分） | FE-05 AssignmentSelectorModal（AI/手動/他者選択・AI推奨ハイライト・SNS通知受信表示） |
| US-06（Frontend部分） | FE-06 DelegationPreviewModal（依頼文プレビュー・編集・Slack送信） |

---

### UNIT-04D: Analytics UI
| ストーリー | 実装内容 |
|---|---|
| US-07（Frontend部分） | FE-08 NodeGraphPage（グラフィカルノード図・3ヶ月分） |
| US-08（Frontend部分） | FE-09 DashboardPage（AI代行率・件数内訳） |

---

### UNIT-04E: Task Manager UI
| ストーリー | 実装内容 |
|---|---|
| US-13（Frontend部分） | FE-10 TaskManagerPage（タスク一覧・追加フォーム・長押し削除） |

---

### UNIT-05: Browser Extension
| ストーリー | 実装内容 |
|---|---|
| US-11 | EX-01〜03: 拡張機能インストール・稼働確認・操作ログ送信開始 |
| US-05 | EX-01 ContentScript（URL・クリックキャプチャ）、EX-02 BackgroundServiceWorker（バッファ・POST） |

---

## カバレッジ確認

| Epic | ストーリー | 担当ユニット |
|---|---|---|
| E0 | US-09 | 02A + 04A |
| E0 | US-14 | 02B + 04A |
| E0 | US-11 | 02F + 05 |
| E1 | US-01 | 02C + 03B + 03C + 04B |
| E1 | US-02 | 02C + 04B |
| E1 | US-03 | 02D + 03B + 03C + 04C |
| E2 | US-04 | 02D + 03D + 04C |
| E2 | US-06 | 02D + 04C |
| E2 | US-12 | 02B + 03A |
| E2 | US-05 | 02F + 03E + 05 |
| E3 | US-07 | 02E + 04D |
| E3 | US-08 | 02E + 04D |
| Cross | US-13 | 02C + 04E |
| Phase 2 | US-10 | MVP外 |

**MVP対象13ストーリー（US-10除く）すべてが18ユニットのいずれかに割り当て済み。**
