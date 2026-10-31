## 概要

- Mastodon APIにてトゥートを行う。
- Pleroma等、互換APIをもつサービスも含む。

## 設定項目

### /dest/mastodon/url
- MastodonのルートURLを指定。
- **リダイレクトしない最終的な URL（`https://`）を書くこと。**4.11.0 から、トークンを持つ要求はリダイレクトを追わず、3xx はエラーになる（トークンを別ホストへ送らないため）。`http://` を書いて https へリダイレクトさせている場合、投稿がすべて失敗する。
- 4.14.0 から、`bin/shrieker source validate` が `http://` の URL に WARN を出します。

### /dest/mastodon/token
- Mastodonのアクセストークンを指定。
  - トークンに付与する必要がある権限は、 `write:statuses` 。
  - 画像のアップロードを行う場合は、 `write:media` も。
  - 細かい指定はせずに、ざっくりと `write` でも可。

### 添付画像（4.15.0〜）

フィードのエントリに添付（enclosure）があれば、先頭 4 件までを取得して投稿に付けます。

- **取得する先のホストを検証します**（4.15.0〜）。次の URL の画像は付きません: IP アドレスを直に書いた URL（公開のアドレスでも）／`localhost` などドットを含まない名前／内部のアドレスに解決される名前／解決できない名前（一時的な失敗を含む。再送しません）／それらへリダイレクトする URL／`/etc/hosts` にしか無い名前。フィードの書き手が内部のホストを指す URL を書いたとき、その応答が投稿に添付されるのを防ぐためです。
- 🔴 **プロキシ環境（`http_proxy` / `https_proxy`）では、添付画像がすべて付きません**（検証したアドレスへ接続を固定できないため）。
- **取れなかった画像は落として、本文だけ投稿します**（4.15.0〜）。4.14.0 までは、画像が 1 枚でも取れないと投稿ごと失敗していました。
- ⚠ **画像が付かなくても、投稿は成功として数えます。**ログに `attachment dropped`（取得先のホスト名まで）が残り、Sentry へも同じ文言の warning を送ります（4.19.0〜）。[[監視]]には出ないので、画像が付かないときはログを見てください。

### /dest/mulukhiya/enable

- トゥート先サーバに拙作[モロヘイヤ](/pooza/mulukhiya-toot-proxy)がインストールされている場合、 `true` ならばそれを利用する様に。  
- デフォルトは `false` 。モロヘイヤを通すなら `true` を指定。

### /dest/visibility

- 公開範囲。デフォルトは `public`。

### /dest/spoiler_text

- 投稿に付ける CW の文言。デフォルトは無し。

## 設定例
```yaml
# config/sources/example.yaml
source:
  text: |
    「叶えたい」より
    「叶える」 私なんだ
schedule:
  at: '2020/5/18 18:00'
dest:
  visibility: unlisted
  mastodon:
    url: https://mstdn.example.com/
    token: xxxxx
```