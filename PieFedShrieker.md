## 概要

- [PieFed](https://piefed.social) の API でコミュニティ投稿を行います。
- v3.9 で追加された LemmyShrieker の後継で、4.0 では [ginseng-piefed](https://github.com/pooza/ginseng-piefed) gem 経由での実装に統一されています。

## 設定項目

### /sources/\*/dest/piefed/url

- PieFed インスタンスのURL。
- `/dest/piefed/host` にホスト名だけを書くこともできます（内部で `https://<host>` に変換されます）。

### /sources/\*/dest/piefed/user / user_id

- 投稿主となる PieFed ユーザー名。
- 旧バージョンとの互換のため `user_id` でも受け付けます。

### /sources/\*/dest/piefed/password

- 投稿主ユーザーのパスワード。
- [[暗号化]]で暗号化した文字列を指定できます。

### /sources/\*/dest/piefed/community_id

- 投稿先コミュニティのID（整数）。
- PieFed の API で対象コミュニティの情報を引いた際の `id` フィールドを指定します。

### /sources/\*/dest/piefed/template

- PieFed 固有のテンプレートを使いたい場合に指定。
- 省略時はソース全体の `/dest/template` がそのまま使われます。

## 投稿の形

- **タイトル**は、テンプレートの描画結果を 1 行にしたもの（長ければ末尾を `…` で切ります）。**本文**は同じ描画結果から URL を除いたもの。エントリの URL はリンクとして別に渡します。
- **タグ（[[ハッシュタグ]]の `/dest/tags`）は、本文の末尾にだけ `#tag` の形で付けます。タイトルには付けません**（4.14.0〜）。
  - 4.13.0 までは、同じソースの他の宛先しだいで変わっていました（PieFed だけなら付かない・Mastodon / Misskey と併用なら本文とタイトルの両方に付く・LINE と併用なら付かない）。
  - ⚠ PieFed 側でこの `#tag` がタグとして扱われるかは、PieFed の版によります。PieFed 1.7.14 系で確かめた範囲では、ただの文字として表示されました（調査中）。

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
sources:
  - source:
      feed: https://blog.example.com/feed
    schedule:
      every: 30m
    dest:
      piefed:
        url: https://piefed.social
        user: your_bot_account
        password: !crypt 暗号化済みパスワード
        community_id: 42
```

## LemmyShriekerからの移行

3.9 系で LemmyShrieker は廃止され、PieFedShrieker に置き換えられました。設定ファイル内の `/dest/lemmy/*` は `/dest/piefed/*` に書き換えてください。

## 関連項目

- [[MastodonShrieker]]
- [[MisskeyShrieker]]
- [[暗号化]]
