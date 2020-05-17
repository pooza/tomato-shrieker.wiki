# tomato-toot

__現在、更新中です。__

ボット作成支援ツール。  
[[利用事例]]

## セットアップ

- [[動作環境]]
- [[設置の手順]]
- [[設定ファイル]]

## 動作モード

- [[cronモード]]
- [[スケジューラデーモンモード]]

## 操作
- [[crawl.rbコマンド]]
- [[rakeタスク]]
- WebUI 未実装

## 投稿機能

### 投稿できるもの

- [[テキストソース]] 定型文
- [[コマンドソース]] コマンドの実行結果（標準出力）
- [[フィードソース]] RSS/Atomフィードの新着エントリー

### 投稿できるタイミング

- [[at]] 指定時刻
- [[every]] 定期的
- [[cron]] cron形式

[rufus-scheduler](https://github.com/jmettraux/rufus-scheduler)に準じる。  
Mastodonの予約投稿機能は使用していない。

### 投稿先

- [[Mastodon]]
- [[Slack互換webhook]]
