## 概要

- [PieFed](https://piefed.social) の API でコミュニティ投稿を行います。
- [ginseng-piefed](https://github.com/pooza/ginseng-piefed) gem で実装しています。
- 廃止した LemmyShrieker の後継です。`/dest/lemmy/*` が残っていれば `/dest/piefed/*` に書き換えてください。

## 設定項目

### /dest/piefed/host

- PieFed インスタンスの**ホスト名だけ**を書きます（例: `piefed.social`）。接続先は常に `https://<host>` です。
- ⚠ `https://` やポート・パスを付けると動きません。`url` というキーもありません。`bin/shrieker source validate` が NG にします。
- 日本語などのドメインは punycode（`xn--…`）で書きます。

### /dest/piefed/user_id

- 投稿主となる PieFed ユーザー名。
- ⚠ `user` というキーはありません。

### /dest/piefed/password

- 投稿主ユーザーのパスワード。
- [[暗号化]]で暗号化した文字列を指定できます。

### /dest/piefed/community_id

- 投稿先コミュニティのID（整数）。
- PieFed の API で対象コミュニティの情報を引いた際の `id` フィールドを指定します。

### /dest/piefed/api_version

- この宛先だけ、PieFed の API の版を変えるときに指定します（英数字と `.` `_` `-`。先頭に `.` は書けません。4.22.0 から `.` / `..` は `bin/shrieker source validate` が NG にします）。
- 省略時は `config/local.yaml` の `/piefed/api/version`（既定は `alpha`）。ふつうは書く必要はありません。

### /dest/piefed/template

- PieFed 固有のテンプレートを使いたい場合に指定。
- 省略時はソース全体の `/dest/template` がそのまま使われます。

## ログインの失敗の読み方（4.24.0〜）

- `Ginseng::AuthError` … 資格情報の誤り（PieFed が 400 / 401 / 403 / 422 で拒んだ）。`user_id` と `password` を確かめてください。
- `Ginseng::GatewayError` … PieFed 側の障害・タイムアウト・リダイレクトなど。4.23 までは、これも `AuthError` でした。

## 投稿の形

- **タイトル**は、テンプレートの描画結果から URL を除いて 1 行にしたもの（長ければ末尾を `…` で切ります）。本文が URL だけなら、タイトルはその URL です。**本文**は同じ描画結果から URL を除いたもの（長い URL から消します）。エントリの URL はリンクとして別に渡します。
- **タグ（[[ハッシュタグ]]の `/dest/tags`、フィードのエントリのタグ）は、PieFed のタグとして付きます。**本文にもタイトルにも `#tag` の文字は並べません。
  - 投稿を作成した直後に、編集でタグを付けます（PieFed の投稿の作成はタグを受け取らないため）。**タグがあるとき、投稿 1 件につき要求が 2 本になります。**
  - ⚠ **投稿は出た直後から「編集済み」と表示されます**（PieFed の仕様）。
  - ⚠ **タグが付かなくても、投稿は成功として数えます。**ログに `tags not attached` が残り、Sentry へも同じ文言の warning を送ります（4.19.0〜）。[[監視]]には出ないので、タグが付かないときはログを見てください。
  - PieFed 1.7.14 系で実際に投稿して確かめました。PieFed 1.6.0 以降が対象です。

## HTTP の設定（4.14.0〜）

- PieFed 宛の要求も他の宛先と同じ設定に従います。再送は `/http/retry/limit`（既定 3 回）、User-Agent は `tomato-shrieker/<版>` です。
- **投稿はリダイレクトを追いません。**接続先は常に `https://<host>` です。PieFed が 3xx を返すと、その配信は失敗します（[[監視]]の「`Bad response 3xx` の読み方」）。
- PieFed の API の版は、`config/local.yaml` の `/piefed/api/version` で変えられます（既定は `alpha`）。

```yaml
# config/local.yaml
piefed:
  api:
    version: alpha
```

## 設定例

```yaml
# config/sources/example.yaml
source:
  feed: https://blog.example.com/feed
schedule:
  every: 30m
dest:
  piefed:
    host: piefed.social
    user_id: your_bot_account
    password: !crypt 暗号化済みパスワード
    community_id: 42
```

## 関連項目

- [[MastodonShrieker]]
- [[MisskeyShrieker]]
- [[暗号化]]
