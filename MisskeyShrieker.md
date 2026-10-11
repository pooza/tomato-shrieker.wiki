## 概要

- Misskey APIにてノート投稿を行う。

## 設定項目

### /sources/\*/dest/misskey/url
- Misskey（又は互換インスタンス）のルートURLを指定。
- **リダイレクトしない最終的な URL（`https://`）を書くこと。**4.11.0 から、トークンを持つ要求はリダイレクトを追わず、3xx はエラーになる（トークンを別ホストへ送らないため）。`http://` を書いて https へリダイレクトさせている場合、投稿がすべて失敗する。
- 4.14.0 から、`bin/shrieker source validate` が `http://` の URL に WARN を出します。

### /sources/\*/dest/misskey/token
- Misskeyのアクセストークンを指定。
  - トークンに付与する必要がある権限は、 `write:notes` 。
  - 画像のアップロードを行う場合は、 `write:drive` も。

### /sources/\*/dest/mulukhiya/enable

- トゥート先サーバに拙作[モロヘイヤ](/pooza/mulukhiya-toot-proxy)がインストールされている場合、 `true` ならばそれを利用する様に。  
- デフォルトは `true` 、あえてモロヘイヤを通さない様にするなら `false` に変更。

## 設定例
```yaml
sources:
  - source:
      text: |
        「叶えたい」より
        「叶える」 私なんだ
    schedule:
      at: '2020/5/18 18:00'
    dest:
      visibility: unlisted
      misskey:
        url: https://mstdn.example.com/
        token: xxxxx
```