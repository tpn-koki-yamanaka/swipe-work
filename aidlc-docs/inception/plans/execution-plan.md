# Execution Plan — SwipeWork

**作成日**: 2026-05-07  
**プロジェクト種別**: Greenfield  
**リスクレベル**: MEDIUM（Gmail/GCPクロスクラウド統合を除外したため低減）

---

## 詳細分析サマリー

### Change Impact Assessment

| 影響領域 | 有無 | 詳細 |
|---|---|---|
| ユーザー向け変更 | YES | 全機能が新規。PWAモバイルWebアプリ |
| 構造変更 | YES | AWSサーバーレス新規構築（Lambda + API Gateway + DynamoDB） |
| データモデル変更 | YES | 新規スキーマ（User / Task / SwipeSession / AutomationLog / Timeline） |
| API変更 | YES | 新規REST API（認証・タスク・スワイプ・AI実行・タイムライン）＋ Webhook受信（Gmail/Slack） |
| NFR影響 | YES | リアルタイム処理（Webhook）・Cognito認証・Gmail/Slack OAuth・3ヶ月データ保持・PWAプッシュ通知 |

### リスク評価

| 項目 | 評価 |
|---|---|
| リスクレベル | MEDIUM |
| 根拠 | AI連携（Amazon Bedrock）・Slack OAuth・リアルタイムWebhook（Slack Events API）・ブラウザ拡張・Step Functionsワークフロー。Gmail/GCPクロスクラウド統合をPhase 2に移動しリスク低減。 |
| ロールバック複雑度 | Moderate（サーバーレス各コンポーネントは独立デプロイ可能） |
| テスト複雑度 | Complex（複数外部API統合・AI非同期処理・ブラウザ拡張連携） |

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
        US["User Stories<br/><b>COMPLETED</b>"]
        WP["Workflow Planning<br/><b>COMPLETED</b>"]
        AD["Application Design<br/><b>EXECUTE</b>"]
        UG["Units Generation<br/><b>EXECUTE</b>"]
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
  ✅ User Stories            — COMPLETED（14ストーリー）
  ✅ Workflow Planning       — COMPLETED
  ▶️  Application Design     — EXECUTE
  ▶️  Units Generation       — EXECUTE

CONSTRUCTION PHASE（ユニットごとに繰り返し）
  ▶️  Functional Design      — EXECUTE（per unit）
  ▶️  NFR Requirements       — EXECUTE（per unit）
  ▶️  NFR Design             — EXECUTE（per unit）
  ▶️  Infrastructure Design  — EXECUTE（per unit）
  ▶️  Code Generation        — EXECUTE（per unit / ALWAYS）
  ✅ Build and Test          — EXECUTE（ALWAYS）

OPERATIONS PHASE
  📋 Operations              — PLACEHOLDER
```

---

## フェーズ実行計画

### INCEPTION PHASE

- [x] Workspace Detection — **COMPLETED** 2026-05-07T09:00:00Z
- [~] Reverse Engineering — **SKIPPED**（Greenfield）
- [x] Requirements Analysis — **COMPLETED** 2026-05-07T09:02:00Z
- [x] User Stories — **COMPLETED** 2026-05-07T09:07:00Z（14ストーリー / 44シナリオ）
- [x] Workflow Planning — **COMPLETED** 2026-05-07T09:08:00Z
- [ ] Application Design — **EXECUTE**
  - 根拠: 新規コンポーネント多数（PWAフロントエンド・API Gateway・Lambda・Bedrock・Step Functions・ブラウザ拡張）。サービスレイヤー設計・コンポーネント依存関係の定義が必要
- [ ] Units Generation — **EXECUTE**
  - 根拠: 複数サービスへの分解が必要（フロントエンド / API / AI実行エンジン / 外部連携 / ブラウザ拡張 / インフラ）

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

## 想定ユニット（Units Generation で確定）

Units Generationフェーズで最終確定するが、現時点の想定:

| Unit | 名称 | 対応ストーリー |
|---|---|---|
| Unit-01 | 認証・ユーザー管理 | US-09 |
| Unit-02 | 外部連携（Slack Webhook） | US-14（US-10はPhase 2） |
| Unit-03 | スワイプセッション・タスク管理 | US-01, US-02, US-03, US-13 |
| Unit-04 | AI実行エンジン・学習サイクル | US-04, US-05 |
| Unit-05 | 他者依頼・返信フォローアップ | US-06, US-12 |
| Unit-06 | タイムライン・ダッシュボード | US-07, US-08 |
| Unit-07 | ブラウザ拡張機能 | US-11 |
| Unit-08 | AWSインフラ（IaC） | 横断 |

---

## 推定タイムライン

| フェーズ | 推定セッション数 |
|---|---|
| Application Design | 1セッション |
| Units Generation | 1セッション |
| Construction per unit（8ユニット × 4ステージ） | 16〜24セッション |
| Build and Test | 1〜2セッション |
| **合計** | **19〜28セッション** |

---

## 成功基準

| 項目 | 内容 |
|---|---|
| 主目標 | SwipeWork PoCの完全実装仕様定義とコード生成 |
| 主要成果物 | 14ユーザーストーリーを満たすPWA・APIサーバー・ブラウザ拡張・AWS IaC |
| 品質ゲート | 全受け入れ条件（44シナリオ）のテストコード生成・INVEST基準適合・AWS Well-Architectured準拠 |
