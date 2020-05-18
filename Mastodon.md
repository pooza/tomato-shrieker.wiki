## 概要

- Mastodonにてトゥートを行う。

## 設定項目

### /sources/\*/mastodon/url
- MastodonのURLを指定。

### /sources/\*/mastodon/token
- Mastodonのアクセストークンを指定。
- トークンに付与する権限は、`wtite`又は、`write:statuses`と`write:media`

### /sources/\*/visibility

トゥートの「投稿のプライバシー」を指定。デフォルトは`public`。
- `direct` ダイレクト
- `private` フォロワー限定
- `unlisted` 未収載
- `public` 公開（デフォルト）

## 設定例
```
sources:
  - source:
      text: |
        「叶えたい」より
        「叶える」 私なんだ
    at: '2020/5/18 18:00'
    visibility: unlisted
    mastodon:
      url: https://mstdn.example.com/
      token: xxxxx
```