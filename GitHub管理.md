# 開発手順
## 概要（提言）
1. Projects(kanban)のTodoにタスクを作成
1. 作成したタスクからconvert to issues
1. issues番号でブランチを作成（from develop to feature/~~）
1. 開発（コミット＆プッシュ）
1. プルリクエスト作成
1. コードレビュー＆マージ

## 細かい話
- プルリクエスト内のコメントや#issues番号を入れると相互リンクされる
- プルリクエストのコメントまたはコミットメッセージにfix #1やresolve #1とすると、自動でissuesがクローズする
- issuesがクローズすると、自動でkanbanがDoneに移動するように設定済み
- プルリクエストを作成したら、Github Actionsが起動して、テスト実行する（希望）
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
 - ブランチ名がfeature/1, feature/#1, feature/login#1とかいろいろ候補あり
- 作業を進めながらcommitを作成する（コミットメッセージは要検討）
- 実装が完了したら`% git pull --rebase origin develop`してからリモートにpush
 - コマンドについては--no-commitとかもあるから要検討
- 作成したブランチから`develop`に対してプルリクエストを作成
- レビュー後に`develop`にマージ