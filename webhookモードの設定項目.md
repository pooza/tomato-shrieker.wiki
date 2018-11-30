## 設定例

```
root_url: https://mstdn.example.com/
salt: 群れをなして襲い掛かってくるつかみ男たち
entries:
  - webhook: true
    mastodon:
      url: https://mstdn.example.com
      token: hogehoge
    toot:
      tags:
        - tag
        - 日本語のタグ
  - webhook: true
    mastodon:
      url: https://another.mstdn.example.com
      token: hogehoge
  - webhook: true
    mastodon:
      url: https://another.mstdn.example.com
      token: hogehoge
    visibility: unlisted
slack:
  hooks:
    - https://hooks.slack.com/services/xxxxx
    - https://discordapp.com/api/webhooks/xxxxx/slack
    - https://mstdn.b-shock.org/webhook/v1.0/toot/xxxxx
```

## 要素の説明

以下、YPath表記。

### /root_url

`bundle exec rake server:hooks` を実行した時に、このURLがベースとなる。  
省略した場合は設置環境から自動的に生成されるが、あまりあてにならないので明示的な指定を推奨。
[[リバースプロキシ]]を使用する場合は、設定必須。

### /salt

webhookのURLを決定する際に、ソルトとして使用される。省略可能だが非推奨。  
省略した場合はlocal.yaml全体がソルトとして使われ、[[設定ファイル]]を少しでも
書き換えたら、その度にwebhookのURLが変更されるモードになる。  
__ソルトは、パスワード同様の厳重な管理を！__

### /entries/*/webhook

サーバモードのためのエントリーである場合は、必ず `true` 。

### /entries/*/mastodon/url

トゥート先MastodonインスタンスのルートURL。

### /entries/*/mastodon/token

ユーザー設定→開発（ `/settings/applications` ）で作成できる。  
webhookモードの場合、アクセス権は `write:statuses` を設定。（単に `write` でも可）

### /entries/*/visibility

トゥートの「投稿のプライバシー」を指定。
- `direct` ダイレクト
- `private` フォロワー限定
- `unlisted` 未収載
- `public` 公開（デフォルト）

### /entries/*/toot/tags

トゥートにハッシュタグを加えるときに、ハッシュタグの配列を指定。省略可。

### /slack/hooks/*

例外発生時の通知先。  
Slackのwebhookと互換性のあるURLを列挙。（省略可）