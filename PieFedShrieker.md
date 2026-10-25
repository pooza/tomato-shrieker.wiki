## 概要

- [PieFed](https://piefed.social) の API でコミュニティ投稿を行います。
- v3.9 で追加された LemmyShrieker の後継で、4.0 では [ginseng-piefed](https://github.com/pooza/ginseng-piefed) gem 経由での実装に統一されています。

## 設定項目

### /dest/piefed/host

- PieFed インスタンスの**ホスト名だけ**を書きます（例: `piefed.social`）。接続先は常に `https://<host>` です。
- ⚠ `https://` やポート・パスを付けると動きません。`url` というキーもありません。4.16.0 から、`bin/shrieker source validate` が NG にします。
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

- この宛先だけ、PieFed の API の版を変えるときに指定します（英数字と `.` `_` `-`）。
- 省略時は `config/local.yaml` の `/piefed/api/version`（既定は `alpha`）。ふつうは書く必要はありません。

### /dest/piefed/template

- PieFed 固有のテンプレートを使いたい場合に指定。
- 省略時はソース全体の `/dest/template` がそのまま使われます。

## 投稿の形

- **タイトル**は、テンプレートの描画結果から URL を除いて 1 行にしたもの（長ければ末尾を `…` で切ります）。本文が URL だけなら、タイトルはその URL です。**本文**は同じ描画結果から URL を除いたもの（長い URL から消します）。エントリの URL はリンクとして別に渡します。⚠ 4.17 まではタイトルに URL が残り、上限で URL の途中に `…` が入っていました（4.18.0 で修正）。
- **タグ（[[ハッシュタグ]]の `/dest/tags`、フィードのエントリのタグ）は、PieFed のタグとして付きます**（4.15.0〜）。本文にもタイトルにも `#tag` の文字は並べません。
  - 投稿を作成した直後に、編集でタグを付けます（PieFed の投稿の作成はタグを受け取らないため）。**タグがあるとき、投稿 1 件につき要求が 2 本になります。**
  - ⚠ **投稿は出た直後から「編集済み」と表示されます**（PieFed の仕様）。
  - ⚠ **タグが付かなくても、投稿は成功として数えます。**ログに `tags not attached` が残ります。[[監視]]には出ないので、タグが付かないときはログを見てください。
  - PieFed 1.7.14 系で実際に投稿して確かめました。PieFed 1.6.0 以降が対象です。
  - 経緯: 4.14.0 は本文の末尾に `#tag` の文字を付けていましたが、PieFed 側ではタグとして扱われませんでした。4.13.0 までは、同じソースの他の宛先しだいで変わっていました（PieFed だけなら付かない・Mastodon / Misskey と併用なら本文とタイトルの両方に付く・LINE と併用なら付かない）。

## HTTP の設定（4.14.0〜）

- 4.14.0 から、PieFed 宛の要求も他の宛先と同じ設定に従います。再送は `/http/retry/limit`（既定 3 回。4.13.0 までは 5 回）、User-Agent は `tomato-shrieker/<版>` です。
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

## LemmyShriekerからの移行

3.9 系で LemmyShrieker は廃止され、PieFedShrieker に置き換えられました。設定ファイル内の `/dest/lemmy/*` は `/dest/piefed/*` に書き換えてください。

## 関連項目

- [[MastodonShrieker]]
- [[MisskeyShrieker]]
- [[暗号化]]
