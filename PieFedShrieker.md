# PieFedShrieker

🆕 v3.9.1で追加

## 概要

PieFed APIを使用して投稿を行います。LemmyShriekerの後継として実装されました。

## 設定例

```yaml
bots:
  - bot_name: piefed_bot
    source:
      type: text
      text: "Hello from tomato-shrieker!"
    dest:
      type: piefed
      piefed:
        url: https://piefed.social
        api_version: alpha  # 既定値はalpha、通常は変更不要
        access_token: your_access_token_here
        community_name: your_community
    schedule:
      every: 1h
```

## 設定項目

### /dest/piefed/url
- PieFedインスタンスのURL
- 必須

### /dest/piefed/api_version
- PieFedのAPIバージョン
- デフォルトは`alpha`
- 通常は変更不要

### /dest/piefed/access_token
- PieFedのアクセストークン
- 必須

### /dest/piefed/community_name
- 投稿先のコミュニティ名
- 必須

## LemmyShriekerからの移行

v3.9.0でLemmyShriekerは廃止されました。PieFedShriekerへの移行を推奨します。

設定ファイルの`type: lemmy`を`type: piefed`に変更し、
`/dest/lemmy`を`/dest/piefed`に置き換えることで、同様の機能を利用できます。

## 関連項目

- [[MastodonShrieker]]
- [[MisskeyShrieker]]
