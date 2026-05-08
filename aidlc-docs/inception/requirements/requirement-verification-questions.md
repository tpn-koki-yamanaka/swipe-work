# SwipeWork 要件確認質問

**作成日**: 2026-05-07  
**フェーズ**: INCEPTION - Requirements Analysis

各質問の [Answer]: タグに回答を記入してください。

---

## Extension Opt-In

### Question: Security Extensions
セキュリティ拡張ルールをこのプロジェクトに適用しますか？

A) Yes — すべてのSECURITYルールをブロッキング制約として適用（本番グレードのアプリケーションに推奨）  
B) No — すべてのSECURITYルールをスキップ（PoC・プロトタイプ・実験的プロジェクトに適合）  
X) Other (please describe after [Answer]: tag below)

[Answer]: B

---

### Question: Property-Based Testing Extension
プロパティベーステスト（PBT）ルールをこのプロジェクトに適用しますか？

A) Yes — すべてのPBTルールをブロッキング制約として適用（ビジネスロジック・データ変換・シリアライズ・ステートフルコンポーネントを持つプロジェクトに推奨）  
B) Partial — 純粋関数とシリアライズのラウンドトリップにのみPBTルールを適用  
C) No — すべてのPBTルールをスキップ（シンプルなCRUD・UIのみ・薄い統合レイヤーに適合）  
X) Other (please describe after [Answer]: tag below)

[Answer]: B

---

## 要件確認

### Question 1
本プロジェクトはどのフェーズを対象としていますか？

A) MVP（最小実行可能プロダクト）としてのリリースを目標とする  
B) 概念実証（PoC）・デモ用途  
C) 本番運用を前提とした完全なプロダクト開発  
X) Other (please describe after [Answer]: tag below)

[Answer]: B

---

### Question 2
ユーザー数・スケールの想定はどの程度ですか？

A) 小規模（〜100ユーザー）  
B) 中規模（100〜10,000ユーザー）  
C) 大規模（10,000ユーザー以上）  
X) Other (please describe after [Answer]: tag below)

[Answer]: B

---

### Question 3
今回のタスクの成果物として求めているものはどれですか？

A) ユーザーストーリー（実装の契約ドキュメント）のみ  
B) ユーザーストーリー＋要件定義書  
C) ユーザーストーリー＋要件定義書＋実装コード  
X) Other (please describe after [Answer]: tag below)

[Answer]: A
