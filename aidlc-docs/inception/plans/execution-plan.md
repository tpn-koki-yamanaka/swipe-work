# Execution Plan — SwipeWork

**作成日**: 2026-05-07  
**更新日**: 2026-05-08（v5.1 ユーザーストーリー更新に伴う再実行）  
**プロジェクト種別**: Greenfield  
**リスクレベル**: MEDIUM（Gmail/GCPクロスクラウド統合をPhase 2に除外、Slack単体構成に絞り込み）

---

## 詳細分析サマリー

### ユーザーストーリー v5.1 変更の技術影響

| 変更 | 影響範囲 |
|---|---|
| **US-01** スワイプ単位が「タスク」→「質問カード」 | Taskに`questions[]`追加。SwipeSessionが質問レベルで進捗管理 |
| **US-02** タップ→即決定フェーズ（詳細モーダルなし） | `TaskDetailModal`削除。`QuestionCardCarousel`・`SummaryScreen`が必要 |
| **US-03** EXECUTE後にアサイン（Summary画面） | `AssignmentSelectorModal`のトリガー変更 |
| **US-05** 手動トリガーのみ（自動化提案はPhase 2） | `AutomationProposalWorker`（UNIT-03E）→ Phase 2除外 |
| **US-06** Slack専用（Gmail当出はPhase 2） | `DelegationService`からGmail送信ロジック削除 |
| **US-07** ノード図（タイムライン延送） | `TimelinePage`→`NodeGraphPage`に変更。表示コンポーネント再設計 |
| **US-12 新規** Slack返信フォローアップ | `WebhookController`+`SlackIngestionWorker`にスレッド返信検知を追加 |
| **US-13 新規** 手動タスク追加・削除 | `TaskController`に`source: 'slack' | 'manual'`対応追加 |
| **US-14 新規** Slack連携チャンネル指定 | `IntegrationController`にチャンネル選択API追加 |
| **Gmail → Phase 2** | US-10・AI実作業のメール送信・DelegationServiceのSlack化 |

### Change Impact Assessment

| 影響領域 | 有無 | 詳細 |
|---|---|---|
| ユーザー向け変更 | YES | 全機能が新規。PWAモバイルウェブアプリ |
| 構造変更 | YES | AWSサーバーレス新規構築（Lambda + API Gateway + DynamoDB） |
| データモデル変更 | YES | Taskに`questions[]`追加、SwipeSessionに`currentQuestionIndex`追加、TaskSourceに`manual`追加 |
| API変更 | YES | 新規REST API（認証・タスク・スワイプ・AI実行・ノード図）＋ Slack Webhook受信・返信検知 |
| NFR影響 | YES | リアルタイム処理（Webhook）・Cognito認証・Slack OAuth・3ヶ月データ保持・PWAプッシュ通知 |

### リスク評価

| 項目 | 評価 |
|---|---|
| リスクレベル | MEDIUM |
| 根拠 | AI連携（Amazon Bedrock）・Slack OAuth・リアルタイムWebhook（Slack Events API）・ブラウザ拡張・Step Functionsワークフロー。Gmail/GCPクロスクラウド統合をPhase 2に移動しリスク低減。UNIT-03E（AutomationProposalWorker）をPhase 2除外。 |
| ロールバック複雑度 | Moderate（サーバーレス各コンポーネントは独立デプロイ可能） |
| テスト複雑度 | Complex（Slack API統合・AI非同期処理・ブラウザ拡張連携） |

---

## ワークフロー可視化

### Mermaid ダイアグラム

```mermaid
flowchart TD
    Start(["User Request"])

    subgraph INCEPTION["INCEPTION PHASE"]
        WD["Workspace Detection<br/><b>COMPLETED</b>"]
        RE["Reverse Engineering<br/><b>SKIPPED</b><br/>Greenfield"]
        RA["Requirements Analysis<br/><b>COMPLETED</b>"]
        US["User Stories<br/><b>COMPLETED v5.1</b>"]
        WP["Workflow Planning<br/><b>COMPLETED&#40;再&#41;</b>"]
        AD["Application Design<br/><b>UPDATE REQUIRED</b>"]
        UG["Units Generation<br/><b>UPDATE REQUIRED</b>"]
    end

    subgraph CONSTRUCTION["CONSTRUCTION PHASE - per unit"]
        FD["Functional Design<br/><b>EXECUTE</b>"]
        NFRR["NFR Requirements<br/><b>EXECUTE</b>"]
        NFRD["NFR Design<br/><b>EXECUTE</b>"]
        ID["Infrastructure Design<br/><b>EXECUTE</b>"]
        CG["Code Generation<br/><b>EXECUTE</b>"]
        BT["Build and Test<br/><b>EXECUTE</b>"]
    end

    subgraph OPERATIONS["OPERATIONS PHASE"]
        OPS["Operations<br/><b>PLACEHOLDER</b>"]
    end

    Start --> WD
    WD --> RE
    RE --> RA
    RA --> US
    US --> WP
    WP --> AD
    AD --> UG
    UG --> FD
    FD --> NFRR
    NFRR --> NFRD
    NFRD --> ID
    ID --> CG
    CG --> BT
    BT --> OPS
    OPS --> End(["Complete"])

    style WD fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style RA fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style US fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style WP fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style BT fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style RE fill:#BDBDBD,stroke:#424242,stroke-width:2px,stroke-dasharray: 5 5,color:#000
    style AD fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style UG fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style FD fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style NFRR fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style NFRD fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style ID fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style CG fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style OPS fill:#BDBDBD,stroke:#424242,stroke-width:2px,stroke-dasharray: 5 5,color:#000
    style Start fill:#CE93D8,stroke:#6A1B9A,stroke-width:3px,color:#000
    style End fill:#CE93D8,stroke:#6A1B9A,stroke-width:3px,color:#000

    linkStyle default stroke:#333,stroke-width:2px
```

### テキスト代替表示

```
INCEPTION PHASE
  ✅ Workspace Detection     — COMPLETED
  ⏭️  Reverse Engineering    — SKIPPED（Greenfield）
  ✅ Requirements Analysis   — COMPLETED
  ✅ User Stories            — COMPLETED v5.1（14ストーリー・46シナリオ）
  ✅ Workflow Planning       — COMPLETED（再実行 2026-05-08）
  ⚠️  Application Design     — UPDATE REQUIRED（v5.1対応）
  ⚠️  Units Generation       — UPDATE REQUIRED（UNIT-03E除外他）

CONSTRUCTION PHASE（ユニットごとに繰り返し）
  ▶️  Functional Design      — EXECUTE（per unit）
  ▶️  NFR Requirements       — EXECUTE（per unit）
  ▶️  NFR Design             — EXECUTE（per unit）
  ▶️  Infrastructure Design  — EXECUTE（per unit）
  ▶️  Code Generation        — EXECUTE（per unit / ALWAYS）
  ▶️  Build and Test         — EXECUTE（ALWAYS）

OPERATIONS PHASE
  📋 Operations              — PLACEHOLDER
```

---

## フェーズ実行計画

### INCEPTION PHASE

- [x] Workspace Detection — **COMPLETED** 2026-05-07T09:00:00Z
- [~] Reverse Engineering — **SKIPPED**（Greenfield）
- [x] Requirements Analysis — **COMPLETED** 2026-05-07T09:02:00Z
- [x] User Stories — **COMPLETED** 2026-05-07T09:07:00Z（14ストーリー / 46シナリオ、v5.1に更新済み）
- [x] Workflow Planning — **COMPLETED** 2026-05-08T00:00:00Z（再実行）
- [ ] Application Design — **UPDATE REQUIRED**
  - 根拠: v5.1対応。TaskDetailModal削除・QuestionCardCarousel/SummaryScreen/NodeGraphPage追加・DelegationService Slack化・WebhookControllerスレッド返信検知追加
- [ ] Units Generation — **UPDATE REQUIRED**
  - 根拠: UNIT-03E（AutomationProposalWorker）をPhase 2除外。UNIT-02B/02C/03A/04B/04Dのスコープ変更。MVPユニット数 18→**17**に変更

### CONSTRUCTION PHASE（per unit）

- [ ] Functional Design — **EXECUTE**（per unit）
  - 根拠: 新規データモデル・複雑なビジネスロジック（スワイプ判定・AI学習サイクル・優先度スコアリング）
- [ ] NFR Requirements — **EXECUTE**（per unit）
  - 根拠: リアルタイム処理要件・Cognito/OAuth認証・スケーラビリティ（100〜10,000ユーザー）
- [ ] NFR Design — **EXECUTE**（per unit）
  - 根拠: NFR Requirementsを実行するため自動的に実行
- [ ] Infrastructure Design — **EXECUTE**（per unit）
  - 根拠: AWS Bedrock・Step Functions・Lambda・DynamoDB・API Gateway・Cognitoのマッピングが必要
- [ ] Code Generation — **EXECUTE**（per unit / ALWAYS）
  - 根拠: 実装計画とコード生成が必要
- [ ] Build and Test — **EXECUTE**（ALWAYS）
  - 根拠: ビルド・テスト・検証手順の生成が必要

### OPERATIONS PHASE

- [ ] Operations — **PLACEHOLDER**
  - 根拠: 将来のデプロイ・監視ワークフロー用プレースホルダー

---

## 情定ユニット（Units Generation で更新予定）

Units Generationフェーズで最終確定するが、v5.1反映後の情定（17ユニット）:

| Unit | 名称 | 主要変更 |
|---|---|---|
| UNIT-01 | Foundation & Infrastructure | 変更なし |
| UNIT-02A | Auth Core | 変更なし |
| UNIT-02B | Messaging Integration | Slackスレッド返信検知・US-14チャンネル指定API追加 |
| UNIT-02C | Swipe & Task API | `questions[]`対応・`source:'manual'`追加 |
| UNIT-02D | Assignment & AI Orchestration | DelegationService Slack専用化 |
| UNIT-02E | Analytics API | 変更なし |
| UNIT-02F | Operation Logs API | 変更なし |
| UNIT-03A | Slack Ingestion Worker | スレッド返信検知ロジック追加 |
| UNIT-03B | Task Analysis Worker | 変更なし |
| UNIT-03C | Priority Scorer Worker | 変更なし |
| UNIT-03D | Task Executor + Step Functions | 変更なし |
| ~~UNIT-03E~~ | ~~AutomationProposalWorker~~ | **Phase 2除外**（US-05 MVPは手動トリガーのみ） |
| UNIT-04A | Auth & Integration UI | 変更なし |
| UNIT-04B | Swipe Core UI | TaskDetailModal削除・QuestionCardCarousel/SummaryScreen追加 |
| UNIT-04C | Assignment & Delegation UI | 変更なし |
| UNIT-04D | Analytics UI | TimelinePage→NodeGraphPage変更 |
| UNIT-04E | Task Manager UI | 手動タスク追加・削除（US-13）対応追加 |
| UNIT-05 | Browser Extension | 変更なし |

---

## 推定タイムライン

| フェーズ | 推定セッション数 |
|---|---|
| Application Design（更新） | 1セッション |
| Units Generation（更新） | 1セッション |
| Construction per unit（17ユニット × 4ステージ） | 34～51セッション |
| Build and Test | 1～2セッション |
| **合計** | **37～55セッション** |

---

## 成功基準

| 項目 | 内容 |
|---|---|
| 主目標 | SwipeWorkのPWA完全実装仕様定義とコード生成 |
| 主要成果物 | 14ユーザーストーリーを満たすPWA・APIサーバー・ブラウザ拡張・AWS IaC |
| 品質ゲート | 全受け入れ条件（46シナリオ）のテストコード生成・INVEST基準適合・AWS Well-Architected準拠 |
