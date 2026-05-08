# SwipeWork — 画面遷移図

**作成日**: 2026-05-08  
**バージョン**: 1.0（v5.1 対応）  
**フェーズ**: INCEPTION - Application Design

---

## 画面遷移図（Mermaid）

```mermaid
flowchart TD
    Auth["🔐 AuthPage\nログイン / 新規登録"]

    subgraph NAV["BottomNav — メイン画面（切り替え自由）"]
        direction LR
        Swipe["🃏 SwipeSessionPage"]
        Graph["🗺️ NodeGraphPage"]
        Dash["📊 DashboardPage"]
        TaskMgr["✅ TaskManagerPage"]
        Settings["⚙️ IntegrationSettingsPage"]
    end

    QCard["❓ QuestionCardCarousel\n質問 YES / NO スワイプ"]
    Summary["📋 SummaryScreen\n採用タグ一覧 + EXECUTE"]
    Assign["👥 AssignmentSelectorModal\nAI / 手動 / 他者"]
    Deleg["✉️ DelegationPreviewModal\nSlack 依頼文プレビュー"]

    Auth -->|"ログイン成功"| Swipe

    Swipe -->|"タスクカードタップ"| QCard
    QCard -->|"ALL SET"| Summary
    Summary -->|"EXECUTE"| Assign
    Assign -->|"AI または手動"| Swipe
    Assign -->|"他者"| Deleg
    Deleg -->|"送信 / スキップ"| Swipe

    Swipe <-->|"BottomNav"| Graph
    Swipe <-->|"BottomNav"| Dash
    Swipe <-->|"BottomNav"| TaskMgr
    Swipe <-->|"BottomNav"| Settings

    style Auth fill:#e3f2fd,stroke:#1565c0,color:#0d2a4d
    style QCard fill:#fff8e1,stroke:#f9a825,color:#4a3500
    style Summary fill:#fff8e1,stroke:#f9a825,color:#4a3500
    style Assign fill:#fff8e1,stroke:#f9a825,color:#4a3500
    style Deleg fill:#fff8e1,stroke:#f9a825,color:#4a3500
```

---

## テキスト代替（画面遷移サマリー）

### 起点
- **AuthPage** → ログイン / 新規登録成功 → **SwipeSessionPage**

### スワイプ決定フロー（黄色ノード）
1. **SwipeSessionPage** — タスクカードタップ → **QuestionCardCarousel**
2. **QuestionCardCarousel** — 1問ずつ YES/NO スワイプ、ALL SET → **SummaryScreen**
3. **SummaryScreen** — 採用タグ確認 → EXECUTE → **AssignmentSelectorModal**
4. **AssignmentSelectorModal** — AI または手動を選択 → **SwipeSessionPage**  
   **AssignmentSelectorModal** — 他者を選択 → **DelegationPreviewModal**
5. **DelegationPreviewModal** — 送信 または スキップ → **SwipeSessionPage**

### BottomNav（双方向・自由遷移）
- SwipeSessionPage ↔ NodeGraphPage（意思決定ノード図）
- SwipeSessionPage ↔ DashboardPage（AI 代行率ダッシュボード）
- SwipeSessionPage ↔ TaskManagerPage（手動タスク追加・削除）
- SwipeSessionPage ↔ IntegrationSettingsPage（Slack 連携設定）

---

## コンポーネント対応表

| 画面 | コンポーネント ID | 対応ストーリー |
|---|---|---|
| AuthPage | FE-01 | US-09 |
| SwipeSessionPage | FE-02 | US-01 |
| QuestionCardCarousel | FE-04 | US-01, US-02 |
| SummaryScreen | FE-11 | US-01, US-02, US-03 |
| AssignmentSelectorModal | FE-05 | US-03 |
| DelegationPreviewModal | FE-06 | US-06 |
| NodeGraphPage | FE-08 | US-07 |
| DashboardPage | FE-09 | US-08 |
| TaskManagerPage | FE-10 | US-13 |
| IntegrationSettingsPage | FE-07 | US-14, US-11 |
