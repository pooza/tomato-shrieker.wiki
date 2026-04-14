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
