# SwipeWork ユーザーストーリー 詳細確認質問（統合版）

**作成日**: 2026-05-07  
**目的**: ユーザーストーリーの受け入れ条件を具体的に定義するための確認質問  
**ステータス**: Q1〜Q20 回答済み / Q21〜Q35 回答待ち

各質問の [Answer]: タグに回答を記入してください。  
選択肢に合わない場合は最後の「Other」を選び、[Answer]: タグ以降に自由記述してください。

---

## セクション1: タスクの入力元・連携サービス

### Question 1
SwipeWorkに「未処理タスク」はどこから取り込まれますか？（複数選択可）

A) メール（GmailやOutlook等）から自動取り込み  
B) Slack等チャットツールのメンションや依頼から自動取り込み  
C) ユーザーが手入力でタスクを登録する  
D) Jira / Asana / Notionなど既存タスク管理ツールから連携  
E) Other (please describe after [Answer]: tag below)

[Answer]: A、B、C混合、かつ、PCの操作を読み取り自動でタスク生成

---

### Question 2
MVPとしてタスク連携を最初に対応させる外部サービスはどれですか？（複数選択可）

A) Gmail（メール）  
B) Slack  
C) 手入力のみ（外部連携はMVP後）  
D) MicrosoftTeams  
E) Other (please describe after [Answer]: tag below)

[Answer]: A、B

---

### Question 3
タスクカードに表示される「依頼元」情報とは何を指しますか？

A) 連携ツール名のみ（例：「Gmailから」）  
B) 送信者名・件名など元メッセージの情報  
C) 連携ツール名＋送信者名＋元メッセージの概要  
D) Other (please describe after [Answer]: tag below)

[Answer]: B

---

## セクション2: スワイプ仕分けの詳細挙動（第1回）

### Question 4
1回のスワイプセッションで表示されるカードの上限は設けますか？

A) 上限なし（未処理タスク全件を表示）  
B) 1日あたり最大10〜20枚程度に絞る  
C) AIが優先度を判断して上位N件のみ表示する（件数はAIが決める）  
D) Other (please describe after [Answer]: tag below)

[Answer]: A。ユーザの仕様に応じて自動で優先度をつけてください。ただし、ユーザ表示は必要なく、裏で保持するのみで良いです

---

### Question 5
左スワイプ（別案要望）したとき、AIの別案はいつ生成・表示されますか？

A) 即座に別案カードを生成して次のカードとして追加（リアルタイム）  
B) 現在のセッションが終わった後にまとめて追加  
C) 翌日のスワイプセッションで再提示  
D) Other (please describe after [Answer]: tag below)

[Answer]: B

---

### Question 6
スワイプを途中でアプリを閉じた場合、進捗はどう扱いますか？

A) 途中まで完了したスワイプ結果を保存し、次回起動時に続きから再開  
B) 途中まで完了した結果を保存し、次回は最初から（保存結果は別途確認可）  
C) 途中の結果は破棄し、次回は最初からやり直し  
D) Other (please describe after [Answer]: tag below)

[Answer]: A

---

### Question 7
同一タスクが複数ソース（例：メールとSlack両方）から重複して取り込まれた場合、どう処理しますか？

A) AIが自動で重複を検出・統合し、1枚のカードにまとめる  
B) 重複をそのまま別カードとして表示し、ユーザーが判断する  
C) ユーザーに「重複の可能性あり」と警告してから表示する  
D) Other (please describe after [Answer]: tag below)

[Answer]: A

---

## セクション3: AIが実行できる「実作業」の範囲

### Question 8
AIが「実作業」として自律的に実行できるタスクの種類はどれですか？（複数選択可）

A) メールの返信・作成・送信  
B) Slack / チャットへの返信・投稿  
C) Googleドキュメント / スプレッドシートの作成・編集  
D) カレンダーへの予定登録・調整  
E) Other (please describe after [Answer]: tag below)

[Answer]: A、B、C、D

---

### Question 9
AIが実作業を実行する際、ユーザーへの確認なしで「完全自動」実行しますか？

A) 完全自動（確認なしで即実行）  
B) 実行前に「これを実行します」とプレビューを見せてユーザーが承認する  
C) デフォルトは自動実行だが、重要度が高いタスクだけ承認を求める  
D) Other (please describe after [Answer]: tag below)

[Answer]: C

---

### Question 10
AIが実作業を失敗・エラーした場合、どのように扱いますか？

A) ユーザーに通知して手動対応を依頼する  
B) AIが自動でリトライし、それでも失敗したらユーザーに通知する  
C) エラー内容を記録して次回のスワイプカードとして再提示する  
D) Other (please describe after [Answer]: tag below)

[Answer]: C

---

## セクション4: PC操作ログ・学習の仕組み（第1回）

### Question 11
「手動作業のAI学習」において、AIはどのようにユーザーの作業を把握しますか？

A) デスクトップアプリ（PC側エージェント）がスクリーン操作を記録する  
B) ブラウザ拡張機能がWebブラウザ上の操作を記録する  
C) ユーザーがSwipeWork上で「作業内容テキスト」を入力して学習させる  
D) Other (please describe after [Answer]: tag below)

[Answer]: 可能ならA、難しければMVPではBでよし

---

### Question 12
AIが学習して「自動化提案」を出すまでに、何回の手動実施が必要ですか？

A) 1回（1度手動でやれば翌日に提案）  
B) 2〜3回（繰り返しパターンを確認してから提案）  
C) AIが統計的に判断（固定回数なし）  
D) Other (please describe after [Answer]: tag below)

[Answer]: B

---

### Question 13
手動作業の学習データ（操作ログ等）はどこに保存されますか？

A) AWSクラウド上（ユーザーアカウントに紐づいて保存）  
B) ユーザーのデバイスローカルのみ（クラウドには上げない）  
C) ローカルに保存し、学習モデルのみクラウドに同期  
D) Other (please describe after [Answer]: tag below)

[Answer]: C

---

## セクション5: 他者への依頼チャネル

### Question 14
「他者」アサイン時にAIが依頼を送信するチャネルはMVPでどれを対応しますか？

A) メール（Gmail / Outlook）のみ  
B) Slackのみ  
C) メール と Slack の両方  
D) ユーザーが依頼先ごとにチャネルを選択する  
E) Other (please describe after [Answer]: tag below)

[Answer]: C

---

### Question 15
AIが生成した依頼文に対して、送信前にユーザーが内容を編集できますか？

A) 編集不可（プレビュー確認のみで即送信）  
B) 編集可能（プレビュー画面でテキストを修正してから送信）  
C) 編集可能で、かつ送信をスキップ（却下）もできる  
D) Other (please describe after [Answer]: tag below)

[Answer]: C

---

## セクション6: 通知

### Question 16
AI実行完了などの通知はどのような方法で行いますか？

A) PWAプッシュ通知のみ（ブラウザの通知機能）  
B) メール通知のみ  
C) PWAプッシュ通知 ＋ メール通知（ユーザーが選択可）  
D) アプリを開いたときのみアプリ内通知（プッシュなし）  
E) Other (please describe after [Answer]: tag below)

[Answer]: A

---

## セクション7: 認証・ログイン（第1回）

### Question 17
ユーザーのログイン方法はどれを採用しますか？

A) Googleアカウントによるソーシャルログイン（OAuth）  
B) メールアドレス＋パスワードによる独自認証  
C) Googleログイン ＋ メール認証の両対応  
D) 企業向けSAML/SSO対応  
E) Other (please describe after [Answer]: tag below)

[Answer]: B

---

## セクション8: フロー図・ダッシュボードの表示詳細（第1回）

### Question 18
意思決定フロー図（US-07）のモバイル画面での表示形式はどれが望ましいですか？

A) グラフィカルなノード図（タップで拡大・スクロール可能）  
B) 縦スクロールのタイムライン形式（ノード図より操作が簡単）  
C) リスト形式（採用/却下/担当をシンプルに一覧表示）  
D) Other (please describe after [Answer]: tag below)

[Answer]: A。

---

### Question 19
ダッシュボードの「AI代行率」はどのように計算しますか？

A) 件数ベース（AI完了件数 ÷ 全タスク件数）  
B) 推定時間ベース（AIが節約した推定時間 ÷ 全タスクの推定時間）  
C) 両方を表示する  
D) Other (please describe after [Answer]: tag below)

[Answer]: A

---

### Question 20
ダッシュボードおよびフロー図の履歴データは最大どのくらいの期間遡れますか？

A) 1週間  
B) 1ヶ月  
C) 3ヶ月  
D) 無期限（ストレージ上限まで）  
E) Other (please describe after [Answer]: tag below)

[Answer]: C

---

## セクション9: タスク連携サービスの詳細

### Question 21
SwipeWorkにタスクとして取り込むメッセージの対象はどれですか？

A) 未読メッセージ全件（メール・チャット問わず）  
B) AIが「対応が必要そう」と判断したメッセージのみ（自動フィルタ）  
C) ユーザーが指定したラベル・チャンネルのメッセージのみ  
D) Other (please describe after [Answer]: tag below)

[Answer]: C

---

### Question 22
タスク連携サービスからの取り込みはいつ実行されますか？

A) アプリを開いたときのみ（オンデマンド）  
B) 定期的にバックグラウンドで同期（例：30分おき）  
C) メッセージ受信をリアルタイムで検知して即時取り込み（Webhook / Push通知連携）  
D) Other (please describe after [Answer]: tag below)

[Answer]: C

---

### Question 23
元メッセージの内容はスワイプカードやタスク詳細でどのように表示しますか？（※US-02はタップ→即決定フェーズ遷移のため詳細モーダルなし）

A) AIが要約した概要のみ表示（元のメッセージは非表示）＋元メッセージへのリンク  
B) 元メッセージの全文をそのまま表示  
C) AIの要約 ＋ 「全文を見る」ボタンで元メッセージに展開できる  
D) Other (please describe after [Answer]: tag below)

[Answer]: A

---

## セクション10: スワイプUIの詳細挙動（第2回）

### Question 24
右/左スワイプ以外に「保留（後で判断）」操作を設けますか？

A) 設けない（右か左の二択のみ）  
B) 上スワイプで「保留」にして後回しにできる  
C) カードを長押しして「保留」メニューを出す  
D) Other (please describe after [Answer]: tag below)

[Answer]: C

---

### Question 25
左スワイプ（別案要望）したとき、AIが生成する「別案」の内容はどのような形式ですか？

A) 同じ目的を達成する別のアプローチ案（例：「直接返信」→「要約してから返信」）  
B) タスクを分割した複数の小タスク案  
C) 担当者を変えた別案（例：「自分でやる」→「部下に依頼」）  
D) Other (please describe after [Answer]: tag below)

[Answer]: A

---

### Question 26
AIがタスクカードの優先度を判定するときの基準はどれを使いますか？（複数選択可）

A) メールの件名に含まれる緊急キーワード（「至急」「ASAP」等）  
B) 送信者の重要度（上司・頻繁にやり取りする相手等）  
C) メール受信からの経過時間（古いほど優先度が上がる等）  
D) AIがメール本文から期限・緊急度を読み取る  
E) Other (please describe after [Answer]: tag below)

[Answer]: A、B

---

## セクション11: AIのアサイン推奨とタスク実行の詳細

### Question 27
AIが「推奨担当」（AI/手動/他者）を判定するときの基準はどれですか？（複数選択可）

A) 過去にAIが正常実行できた種類のタスクはAI推奨  
B) 過去にユーザーが手動で実施したパターンはAI推奨（学習済みの場合）  
C) タスクの種類が「メール返信・文書作成・カレンダー登録」ならAI推奨  
D) タスクの種類が人間的判断を要する（交渉・相談等）なら手動推奨  
E) Other (please describe after [Answer]: tag below)

[Answer]: A、B、C、D

---

### Question 28
AIが「高重要度タスク」と判定して実行前に承認を求める具体的な条件はどれですか？（複数選択可）

A) 外部（社外）へのメール送信  
B) ファイルの上書き・削除を伴う操作  
C) カレンダーへの予定登録（参加者への招待メール送信が発生する場合）  
D) Googleドキュメント/スプレッドシートの新規作成（共有設定が発生する場合）  
E) Other (please describe after [Answer]: tag below)

[Answer]: A、B

---

## セクション12: PC操作学習の詳細（第2回）

### Question 29
ブラウザ拡張機能が「手動作業」として記録するデータはどのレベルまでですか？

A) アクセスしたURLと滞在時間のみ  
B) URL ＋ クリック操作（どのボタン・リンクを押したか）  
C) URL ＋ クリック ＋ フォームへのテキスト入力内容  
D) Other (please describe after [Answer]: tag below)

[Answer]: C希望。実装として難しければ、MVPではBまでという判断も可能とします

---

### Question 30
学習モデルのクラウドへの同期タイミングはいつですか？

A) 手動タスクを完了マークしたとき（タスク完了即時）  
B) その日のスワイプセッション完了後にまとめて同期  
C) 夜間バッチ（深夜に自動同期）  
D) Other (please describe after [Answer]: tag below)

[Answer]: C

---

## セクション13: 手動タスク追加

### Question 31
スワイプ仕分けセッション外で、ユーザーが自分でタスクを手入力で追加する機能はMVPに含めますか？

A) 含める（スワイプ画面とは別に「タスク追加」ボタンから入力できる）  
B) 含めない（タスク追加はGmailや操作ログからのみ）  
C) 含める（ただし追加したタスクも翌日のスワイプカードとして出てくる）  
D) Other (please describe after [Answer]: tag below)

[Answer]: C、タスク削除機能も追加

---

## セクション14: アクセス環境・セッション

### Question 32
PCのWebブラウザからSwipeWorkにアクセスすることはMVPで対応しますか？

A) 対応しない（スマホのみ）  
B) 対応する（PCブラウザでもレスポンシブに表示できる）  
C) 対応するが、スワイプ仕分けはスマホ専用でPCは閲覧のみ  
D) Other (please describe after [Answer]: tag below)

[Answer]: B。テストが容易なため。

---

### Question 33
ログイン後のセッションはどのくらいの期間保持しますか？

A) 7日間（1週間）  
B) 30日間（1ヶ月）  
C) 無期限（明示的にログアウトするまで）  
D) Other (please describe after [Answer]: tag below)

[Answer]: A

---

## セクション15: タイムラインのシェア

### Question 34
意思決定タイムライン（US-07）のシェア先として対応するSNS・ツールはどれですか？（複数選択可）

A) X（旧Twitter）  
B) LINE  
C) Slack  
D) 画像をクリップボードにコピー（任意のアプリにペースト可能）  
E) Other (please describe after [Answer]: tag below)

[Answer]: 必要なし

---

## セクション16: 他者依頼のフォローアップ

### Question 35
「他者」に依頼したメッセージへの返信が届いた場合（メール返信 / Slackスレッド返信）、SwipeWorkはどう扱いますか？

A) 返信を新しいタスクカードとして自動生成する  
B) 該当依頼タスクの「返信あり」フラグを立て、ユーザーに通知する  
C) 特に何もしない（返信はメール/Slackで直接確認）  
D) Other (please describe after [Answer]: tag below)

[Answer]:A
