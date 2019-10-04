## 開発手順概要（提言）
1. Projects(kanban)のTodoにタスクを作成
1. 作成したタスクからconvert to issues
1. issues番号でブランチを作成（from develop to feature/~~）
1. 開発（コミット＆プッシュ）
1. プルリクエスト作成
1. コードレビュー＆マージ

### 細かい話
- プルリクエスト内のbodyやコメントに#issues番号を入れると相互リンクされる([参考](https://qiita.com/suzuki-hoge/items/3a568dff36fd981082ba#issue-link-pull-request-link-issue%E3%82%84pullrequest%E3%82%92%E7%B4%90%E4%BB%98%E3%81%91%E3%82%8B))
- プルリクエストのコメントまたはコミットメッセージにfix #1やresolve #1とすると、自動でissuesがクローズする([参考](https://qiita.com/suzuki-hoge/items/3a568dff36fd981082ba#fixes-commit-pullrequest%E3%81%AE%E3%83%9E%E3%83%BC%E3%82%B8%E6%99%82%E3%81%ABissue%E3%82%92%E8%87%AA%E5%8B%95%E7%9A%84%E3%81%AB%E3%82%AF%E3%83%AD%E3%83%BC%E3%82%BA%E3%81%99%E3%82%8B))
- issuesがクローズすると、自動でkanbanがDoneに移動するように設定済み([参考](https://help.github.com/ja/articles/configuring-automation-for-project-boards))
- プルリクエストを作成したら、Github Actionsが起動して、テスト実行する（希望）
- テスト結果をSlack通知したい（遠い未来）
- issuesにマイルストーンやlabelを設定すると進捗度が見れていい感じになる

## ブランチフロー
### 各ブランチ役割
- `master` 本番環境に上げれる状態（リリース可能）
- `develop` ステージング環境に上げれる状態（動作可能）
- `fix` 既存部分の修正
- `feature` 追加機能の実装
`develop`を基軸に`fix`または`feature`ブランチを切っていく

### 作業フロー
- `develop`から`fix`または`feature`を切る（`fix/issues番号`または`feature/issues番号`など）
  - ~ブランチ名がfeature/1, feature/#1, feature/login#1とかいろいろ候補あり~
- 作業を進めながらcommitを作成する（コミットメッセージは要検討）
- 実装が完了したら`% git pull --rebase origin develop`してからリモートにpush
  - コマンドについては--no-commitとかもあるから要検討
- 作成したブランチから`develop`に対してプルリクエストを作成
- レビュー後に`develop`にマージ

## コミット

### コミットメッセージ
[verb] [object]

#### verb
* 普段使う
  * add：新規追加（ファイルor機能）
  * fix：バグ修正
  * update：機能修正（バグではない）
  * remove：削除（ファイル）
* 特別な時に使う
  * rename:改名
  * move:移動
  * gitコマンド: merge, rebase, revert...

#### object 
変更差分を具体的にかつ１行にまとめる。
* ファイル名
* 詳細機能名
* 変更内容

#### 記載例
〇
* fix test.py bugs about logout
* add docler-compose.yml of mysql
* update 

×
* fix test.py
* add new.py
* update redis

### コミット単位
* 基本は機能や修正ごと（コミットメッセージが書けることを意識）
* モブプロのときは、ドライバー交代時にも
