## 概要

- Slack互換webhookにPOSTを行う。
- 「Slack互換webhook」には、例えば以下が該当。
  - Slack
  - Discord
    - Discordネイティブのwebhookの末尾に `/slack` を加える。
  - 拙作[モロヘイヤ](https://github.com/pooza/mulukhiya-toot-proxy)がインストールされた、MastodonやMisskey。

## 設定項目

### /sources/\*/hooks
- webhookのURLを配列で指定。

## 設定例
```
sources:
  - source:
      text: |
        夢みたい、恋したい、超めいっぱい。
        微笑んで、おまじない。
    at: '2020/5/18 18:00'
    hooks:
      - https://mstdn.example.com/mulukhiya/webhook/xxxxx
      - https://discordapp.com/api/webhooks/xxxxx/xxxxx/slack
```