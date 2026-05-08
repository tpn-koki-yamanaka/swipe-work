# Unit of Work Plan — SwipeWork

**作成日**: 2026-05-07  
**フェーズ**: INCEPTION - Units Generation  
**ステータス**: 完了

---

## 実行ステップ

### PART 1 — 計画・質問収集
- [x] Step 1: コンテキスト分析（Application Design 成果物読み込み済み）
- [x] Step 2: 分解計画作成（本ファイル）
- [x] Step 3: 質問への回答収集（全10問）
- [x] Step 4: 回答の矛盾・曖昧さ分析（Q3-FU で解消）
- [x] Step 5: ユーザー承認取得

### PART 2 — 成果物生成
- [x] Step 6: unit-of-work.md 生成
- [x] Step 7: unit-of-work-dependency.md 生成
- [x] Step 8: unit-of-work-story-map.md 生成
- [x] Step 9: aidlc-state.md 更新（承認後）

---

## 提案ユニット構成（質問回答後に確定）

Application Designの分析から、以下の7ユニット分解を仮提案する。

| ユニットID | ユニット名 | 主要コンポーネント | 対応ストーリー |
|---|---|---|---|
| UNIT-01 | Foundation & Infrastructure | Terraform+Terragrunt, 共有型定義, AWS基盤リソース | — |
| UNIT-02 | Authentication | BE-01, FE-01, Cognito | US-09 |
| UNIT-03 | Messaging Platform Integration | BE-05, BE-06, AD-01, AI-05, SV-01, FE-07 | US-14, US-12 |
| UNIT-04 | Swipe Session & Task Management | BE-02, BE-03, SV-02, SV-03（推奨のみ）, FE-02, FE-03, FE-04, FE-05（推奨表示のみ）, FE-10 | US-01, US-02, US-03, US-13 |
| UNIT-05 | Assignment & AI Execution | BE-04, SV-03（全体）, SV-04, SV-05, AI-01, AI-02, AI-03, AD-02, Step Functions, FE-05（アサイン確定）, FE-06 | US-03（アサイン確定）, US-04, US-06 |
| UNIT-06 | Timeline & Dashboard | BE-07, BE-08, SV-07, SV-08, FE-08, FE-09 | US-07, US-08 |
| UNIT-07 | Browser Extension & Automation Learning | EX-01, EX-02, EX-03, BE-09, SV-06, AI-04 | US-05, US-11 |

---

## 設計判断質問

以下の質問に [Answer]: タグで回答してください。

---

### セクション1: IaC・インフラ管理方針

#### Question 1
AWSインフラ（API Gateway、DynamoDB、Cognito、SQS、SNS、Step Functions、IAMロールなど）のTerraformコードはどのように管理しますか？

A) **専用Foundationユニット**として最初に独立して構築する（UNIT-01として先行開発）  
B) **各機能ユニットに同梱**する（UNIT-02のLambdaコードとそのインフラTerraformを一緒に開発）  
C) **ハイブリッド**（共有リソース＝Foundationユニット先行、Lambda固有IaC＝各機能ユニットに同梱）  
D) Other (please describe after [Answer]: tag below)

[Answer]:A

---

#### Question 2
Terragruntの環境構成として、どの環境を管理対象にしますか？

A) dev / prod の2環境  
B) dev / staging / prod の3環境  
C) dev のみ（MVP段階ではプロダクション環境は後回し）  
D) Other (please describe after [Answer]: tag below)

[Answer]:C

---

### セクション2: バックエンド コード構成

#### Question 3
モノリシックLambda（BE-01〜BE-09）のコード構成はどうしますか？

A) **1つのバックエンドユニット**として全BE-xx を一括開発  
B) **ドメイン別に分割**して開発（例: UNIT-02でAuthのみ、UNIT-03でSlack関連のみ実装し、最終的に1つのLambdaにバンドル）  
C) Other (please describe after [Answer]: tag below)

[Answer]:A

---

#### Question 4
TypeScriptの型定義（Task, Assignment, SwipeSession など共通型）はどう管理しますか？

A) **共有パッケージ**（`packages/shared` など）として独立管理し、frontend/backend/extensionが参照  
B) **バックエンドに定義**し、フロントエンドは別途定義（型重複を許容）  
C) **フロントエンドに定義**し、バックエンドは参照  
D) Other (please describe after [Answer]: tag below)

[Answer]:A

---

### セクション3: コード構成（ディレクトリ構造）

#### Question 5
プロジェクトのルートディレクトリ構成はどちらを採用しますか？

A) **フラット構成**（トップレベルに `frontend/`, `backend/`, `workers/`, `extension/`, `infrastructure/` を並べる）  
B) **pnpm/yarn ワークスペース Monorepo**（`packages/frontend/`, `packages/backend/`, `packages/workers/`, `packages/shared/`, `infrastructure/`）  
C) Other (please describe after [Answer]: tag below)

[Answer]:src/配下にAのフラット構成で並べてください

---

### 追加確認 — Q3とQ6の矛盾について

#### Question 3-FU (Follow-up)
Q3=A（「1つのバックエンドユニットとして全BE-xxを一括開発」）とQ6=B（「AI-01/02をUNIT-05に含める」）が矛盾しています。  
Q3=Aのご意図はどちらですか？

A) **Construction Phaseのユニットを1つにまとめる**（バックエンド全体を1回のCode Generationサイクルで開発）。この場合、ユニット構成は全体で4ユニットになります：UNIT-01 Foundation / UNIT-02 Backend（全BE+Worker+SV） / UNIT-03 Frontend PWA / UNIT-04 Browser Extension  

B) **バックエンドコードは1ディレクトリ（src/backend/）に置く**が、開発は機能ドメイン別の複数ユニットに分ける（Q6の「UNIT-05にAI-01/02を入れる」という回答に沿う）。この場合、元の7ユニット構成を維持します

[Answer]:7ユニット構成に合わせます。

---

### セクション4: AI ワーカーのユニット割り当て

#### Question 6
AI分析・優先度スコアリングワーカー（AI-01 TaskAnalysisWorker、AI-02 PriorityScorerWorker）はどのユニットに含めますか？

A) **UNIT-03 Messaging Platform Integration** に含める（Slackタスク取り込みの延長として）  
B) **UNIT-05 Assignment & AI Execution** に含める（他のAIワーカーと揃える）  
C) **独立ユニット** として分離する  
D) Other (please describe after [Answer]: tag below)

[Answer]:B

---

### セクション5: 開発順序・依存関係

#### Question 7
ユニットの開発順序として優先するアプローチはどれですか？

A) **依存関係順**（インフラ → Auth → Slack連携 → Swipe → AI実行 → Timeline/Dashboard → Extension の順）  
B) **MVPコアファースト**（スワイプ機能を最初に動かせる状態にし、Slack連携・AI実行を後続で追加）  
C) **フロントエンド・バックエンド並行**（FEとBEを同時に進め、最後に統合）  
D) Other (please describe after [Answer]: tag below)

[Answer]:B

---

### セクション6: Chrome拡張機能の開発タイミング

#### Question 8
Chrome拡張機能（UNIT-07）の開発タイミングはどうしますか？

A) **他のユニットと並行**して開発する（モノレポ内の独立パッケージとして同時進行）  
B) **コアバックエンドが完成後**に着手する（BE-09 OperationLogControllerが実装済みであることが前提）  
C) **最後に追加**する（US-05/US-11はオプション機能のため優先度低め）  
D) Other (please describe after [Answer]: tag below)

[Answer]:B

---

### セクション7: チーム・実装体制

#### Question 9
実装体制はどのようなイメージですか？（ユニット並行開発の可能性に影響します）

A) **1人またはソロ開発**（ユニットは必ず順次処理）  
B) **小チーム（2〜3名）**（一部ユニットを並行できる）  
C) **複数チーム（4名以上）**（複数ユニットを同時並行）  
D) Other (please describe after [Answer]: tag below)

[Answer]:B

---
