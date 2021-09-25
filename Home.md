# tomato-shrieker

ボット作成支援ツール。

## セットアップ

- [[動作環境]]
- [[設置の手順]]
- [[設定ファイル]]

## 操作
- [[rakeタスク]]
- [[コマンドラインツール]]
- WebUI 未実装

## 設定

### 投稿ソース

- [[テキストソース]] 定型文
- [[コマンドソース]] コマンドの実行結果（標準出力）
- [[フィードソース]] RSS/Atomフィードの新着エントリー
  - [[マルチエントリ]]
- [[Googleニュースソース]] Googleニュースの新着エントリー
- [[ツイートタイムラインソース]] Twitterタイムラインの新着ツイート

### 投稿できるタイミング

- [[at]] 指定時刻
- [[every]] 定期的
- [[cron]] cron形式

### 投稿先

- [[MastodonShrieker]] Mastodon API
- [[MisskeyShrieker]] Misskey API
- [[WebhookShrieker]] Slack Incoming Webhooks互換webhook
- [[LineShrieker]] LINE API
- [[LemmyShrieker]] Lemmy API

### その他
- [[暗号化]]
- [[ソースID]]
- [[キーワード]]
- [[ハッシュタグ]]
- [[通知]]
