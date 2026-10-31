# tomato-shrieker

- 会話をしない単純なつぶやきボットを作成するツールです。
- 投稿のソース・投稿先・スケジュールの3要素を組み合わせて、定義ファイル（YAML形式）に記述します。
- 定義ファイルに複数のボットを定義し、まとめて管理することが出来ます。

## セットアップ

- [[動作環境]]
- [[設置の手順]]
- [[アップデート手順]]
- [[設定ファイル]]

## 操作
- [[コマンドラインツール]] `bin/shrieker` (Thor)
- [[rakeタスク]]
- [[監視]] Kuma 等との連携
- WebUI 未実装

## 設定

### 投稿ソース

- [[テキストソース]] 定型文
- [[コマンドソース]] コマンドの実行結果（標準出力）
- [[フィードソース]] RSS/Atomフィードの新着エントリー
- [[Googleニュースソース]] Googleニュースの新着エントリー
- [[IcalendarSource]] iCalendar形式のカレンダー
- [[YouTubeChannelSource]] YouTube特定チャンネルの新着動画
- [[GitHubリポジトリソース]] GitHubリポジトリのリリース・コミット

### スケジュール

- [[at]] 指定時刻
- [[every]] 定期的
- [[cron]] cron形式

### 投稿先

- [[MastodonShrieker]] Mastodon API
- [[MisskeyShrieker]] Misskey API
- [[WebhookShrieker]] Slack Incoming Webhooks互換webhook
- [[LineShrieker]] LINE API
- [[PieFedShrieker]] PieFed API
- [[NostrShrieker]] Nostr

### その他
- [[暗号化]]
- [[ソースID]]
- [[キーワード]]
- [[ハッシュタグ]]
- [[通知]]

### 廃止した機能
- [[ツイートタイムラインソース]]
- [[マルチエントリ]]
