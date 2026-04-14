## 概要

[Nostr](https://nostr.com/) に `kind: 1` (text note) として投稿します。リレーは設定ファイルの `/nostr/relays` に列挙したもの全てに送ります。

## 設定項目

### /sources/\*/dest/nostr/private_key

- 投稿主の秘密鍵。
- `nsec1...` 形式（Bech32）と旧来の16進数文字列の両方を受け付けます。
- [[暗号化]]で暗号化した文字列を指定することも可能です（平文でそのまま書くより推奨）。

### /sources/\*/dest/nostr/relays

- このソース専用のリレーURLを配列で指定したい場合に使います。
- 省略時はアプリ全体の `/nostr/relays` が使われます。

### /nostr/relays

- アプリ全体のデフォルトリレー一覧。`config/application.yaml` または `local.yaml` に記述します。

```yaml
nostr:
  relays:
    - wss://relay.damus.io
    - wss://nos.lol
    - wss://relay.nostr.band
```

## 設定例

```yaml
sources:
  - id: daily-greeting
    source:
      text: おはようございます
    schedule:
      cron: '0 7 * * *'
    dest:
      nostr:
        private_key: !crypt 暗号化済みのnsec
```

## 関連項目

- [[MastodonShrieker]]
- [[MisskeyShrieker]]
- [[暗号化]]
