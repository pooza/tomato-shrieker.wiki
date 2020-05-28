## 概要

- Mastodonにてトゥートを行う。

## 設定項目

### /sources/\*/mastodon/url
- MastodonのルートURLを指定。

### /sources/\*/mastodon/token
- Mastodonのアクセストークンを指定。
  - トークンに付与する必要がある権限は、 `write:statuses` 。
  - 画像のアップロードを行う場合は、 `write:media` も。
  - 細かい指定はせずに、ざっくりと `wtite` でも可。

### /sources/\*/visibility

トゥートの「投稿のプライバシー」を指定。デフォルトは`public`。
- `direct` ダイレクト
- `private` フォロワー限定
- `unlisted` 未収載
- `public` 公開（デフォルト）

### /sources/\*/mulukhiya/enable

- トゥート先サーバに拙作[モロヘイヤ](/pooza/mulukhiya-toot-proxy)がインストールされている場合、 `true` ならばそれを利用する様に。  
- デフォルトは `true` 、あえてモロヘイヤを通さない様にするなら `false` に変更。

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