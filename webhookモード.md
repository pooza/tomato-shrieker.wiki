Slack/Discord互換のwebhookを提供。  

## 利用までの流れ

1. 設定ファイルを編集。（[[webhookモードの設定項目]]）
1. 必要ならば[[リバースプロキシ]]を設定。
1. `bundle exec rake server:hooks` を実行し、webhookのURLを確認。
1. `bundle exec rake server:start` を実行し、デーモン起動。
1. あなたのアプリから、 `/webhook/v1.0/toot/hoge` （確認したURL）へPOST。

- [[webhookモードの設定項目]]
- [[リバースプロキシ]]
- [[webhookモードの操作]]
- [[API]]