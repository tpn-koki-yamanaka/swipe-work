# SwipeWork — ユニット依存関係

**作成日**: 2026-05-07  
**更新日**: 2026-05-08（v5.1対応・クロストラック依存追加）  
**バージョン**: 5.0（クロストラック依存整備・AWSリソース表修正）

---

## 依存関係サマリー

```
UNIT-01（Foundation）
  │
  ├── Backend Track ─────────────────────────────────
  │   UNIT-02A（Auth Core）← 先行推奨
  │     ├── UNIT-02B（Messaging Integration）
  │     ├── UNIT-02C（Swipe & Task API）
  │     │     └── UNIT-02D（Assignment & AI Orch）
  │     ├── UNIT-02E（Analytics API）
  │     └── UNIT-02F（Operation Logs API）
  │
  ├── AI Workers Track ──────────────────────────────
  │   UNIT-03A, 03B, 03C, 03D, 03E（全て独立・完全並行）
  │
  ├── Frontend Track ────────────────────────────────
  │   UNIT-04A（Auth & Integration UI）← 先行推奨
  │     ├── UNIT-04B（Swipe Core UI）← 統合時は UNIT-02C 完了が必要（セッション再開）
  │     ├── UNIT-04C（Assignment & Delegation UI）
  │     ├── UNIT-04D（Analytics UI）
  │     └── UNIT-04E（Task Manager UI）← 統合時は UNIT-02D/02F 完了が必要
  │   ※ UNIT-04A も統合時は UNIT-02D 完了が必要（Service Worker → approve API）
  │
  └── UNIT-05（Browser Extension）← UNIT-02F完了後
```

---

## 詳細依存マトリクス

### Backend Track 内依存

| ユニット | UNIT-01 | 02A | 02B | 02C | 02D | 02E | 02F |
|---|---|---|---|---|---|---|---|
| **02A** | ✅ | — | — | — | — | — | — |
| **02B** | ✅ | ✅ | — | — | — | — | — |
| **02C** | ✅ | ✅ | — | — | — | — | — |
| **02D** | ✅ | ✅ | — | ✅ | — | — | — |
| **02E** | ✅ | ✅ | — | — | — | — | — |
| **02F** | ✅ | ✅ | — | — | — | — | — |

> **02A依存の理由**: `router.ts` と JWT ミドルウェアを 02A で確立するため、他の全コントローラーはこれに routes を追加する形で実装する。  
> **02D → 02C の理由**: AssignmentControllerが扱う `taskId` はSwipeSession経由で生成されるタスクのIDであり、Taskテーブル設計（02C）が先に確定している必要がある。

### AI Workers Track 内依存（全て独立）

| ユニット | UNIT-01 | 03A | 03B | 03C | 03D | 03E |
|---|---|---|---|---|---|---|
| **03A** | ✅ | — | — | — | — | — |
| **03B** | ✅ | — | — | — | — | — |
| **03C** | ✅ | — | — | — | — | — |
| **03D** | ✅ | — | — | — | — | — |
| **03E** | ✅ | — | — | — | — | — |

> AI Workerは各々独立したLambda関数のため、全て UNIT-01 のみに依存。0㨃A〜03D（MVP）は4ユニット完全並行可能　2E-03EはPhase 2/MVP外。

### Frontend Track 内依存

| ユニット | UNIT-01 | 04A | 04B | 04C | 04D | 04E |
|---|---|---|---|---|---|---|
| **04A** | ✅ | — | — | — | — | — |
| **04B** | ✅ | — | — | — | — | — |
| **04C** | ✅ | — | — | — | — | — |
| **04D** | ✅ | — | — | — | — | — |
| **04E** | ✅ | — | — | — | — | — |

> Frontendは全ユニットがMSW Mockで独立動作するため、04A〜04Eは**開発フェーズでは**全て並行可能。  
> 04A（APIクライアント・認証state管理の基盤）を先行させると他の04xの開発がスムーズになるため推奨するが、必須ではない。  
> **例外**: UNIT-04E は実際のAPI統合（キャンセル/再実行・手動作業記録）に UNIT-02D および UNIT-02F の完了が必要。開発中は MSW Mock で代替可能。

### クロストラック依存（Frontend → Backend）

| Frontend ユニット | 必要 Backend ユニット | 統合内容 |
|---|---|---|
| UNIT-04A | UNIT-02D | Service Worker通知アクション（「承認」/「却下」）が `POST /assignments/:id/approve` を呼び出す（US-04 シナリオ3） |
| UNIT-04B | UNIT-02C | セッション再開時に `GET /sessions/:sessionId` から残りカードを復元（US-01 シナリオ5） |
| UNIT-04E | UNIT-02D | `GET /assignments`（AI処理タスク一覧）・`DELETE /assignments/:id/execution`（キャンセル）・`POST /assignments/:id/retry`（再実行）API |
| UNIT-04E | UNIT-02F | 手動作業記録 API（作業開始・完了タイムスタンプ保存） |

> 開発フェーズは MSW Mock で代替可能。統合テスト（Build and Test フェーズ）では上記 Backend ユニットの完了が前提。
> なお UNIT-04A は Service Worker から直接 API を呼ぶため、統合テスト時に UNIT-02D の完了が必須。

### Phase 3

| ユニット | UNIT-01 | UNIT-02F | UNIT-04A |
|---|---|---|---|
| **UNIT-05** | ✅ | ✅ | — |

> UNIT-05（拡張機能）はBE-09エンドポイント（UNIT-02F）の実装完了を前提とする。

---

## 最大並行度

| フェーズ | 並行実行可能なユニット数 | 備考 |
|---|---|---|
| Phase 1 | 1 | UNIT-01のみ |
| Phase 2 | **最大13（MVP）** | 02B/C/E/F + 全MVP 03x4 + 全 04x5（02A, 04A先行後） |
| Phase 2（02A/04A後） | **13** | 02B, 02C, 02E, 02F, 03A〜03D, 04B〜04E が完全独立 |
| Phase 3 | 1 | UNIT-05のみ |

3名チームでの実用的な最大並行数は **1人あたり4〜5ユニット** を順次担当するイメージ。

---

## 遅延発生時の再配分ガイド

### Backend担当が遅延した場合

| 遅延ユニット | フォロー可能な作業 | 誰でも担当できる理由 |
|---|---|---|
| 02B（Messaging） | 02E, 02F を先にPickup | 02Bとの依存なし |
| 02C（Swipe&Task） | 02B, 02E, 02F を先にPickup | 02Cとの依存なし |
| 02D（Assignment） | 他の02xが全て終わっていれば03xや04xへ合流 | 最後に残せる |

### AI Workers担当が遅延した場合

03A〜03DはMVP実装対象で全て独立。他の担当者が任意WorkerをPickupできる。Lambda単体なのでコンテキスト取得コストが低い。
（03EはPhase 2/MVP外のためMVP開発中はスキップ）

### Frontend担当が遅延した場合

04A〜04Eは全て独立のため、任意の画面を他担当者がPickupできる。MSW Mockで動作確認できるため孤立した作業が可能。

---

## AWSリソース依存

| AWSリソース | 作成 | 使用するユニット |
|---|---|---|
| DynamoDB（全8テーブル） | UNIT-01 | 02A〜02F |
| API Gateway HTTP API | UNIT-01 | 02A（ルート実装開始） |
| Amazon Cognito User Pool | UNIT-01 | 02A（認証実装）, UNIT-05（JWT） |
| SQS SlackEventQueue | UNIT-01 | 02B（投入）, 03A（消費） |
| Amazon SNS | UNIT-01 | 02D（通知送信）, 04A（Service Worker受信・承認アクション） |
| Step Functions State Machine | UNIT-01（スタブ）| 02D（起動）, 03D（ステート実装） |
| EventBridge Scheduler | UNIT-01 | 03E（AI-04トリガー・**Phase 2/MVP外**） |
| AWS KMS | UNIT-01 | 02B（Slack Token暗号化） |
| IAM ロール | UNIT-01 | 02A〜02F, 03A〜03E |

---

## 並行開発のための事前合意（UNIT-01完了時に定義）

`src/shared/types/` に以下を定義することで、全トラックが独立して開発を開始できる:

```typescript
// Step Functions I/O（02D ↔ 03B/03C/03D の境界）
interface TaskAnalysisInput { taskId: string; content: string; source: 'SLACK'; }
interface TaskAnalysisOutput { summary: string; suggestedAction: string; taskType: string; }
interface PriorityScoringInput { taskId: string; task: Task; userProfile: UserProfile; }
interface PriorityScoringOutput { score: number; factors: PriorityFactor[]; }
interface AIExecutionInput { assignmentId: string; task: Task; executionType: 'SLACK_MESSAGE'; requiresApproval: boolean; }

// MSW Mock 用（04A〜04E が使用する API レスポンス型）
// ← src/shared/types/ の Task, Assignment, SwipeSession, TimelineEvent, DashboardMetrics 型を参照
```
