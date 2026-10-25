## 概要

[Nostr](https://nostr.com/) に `kind: 1` (text note) として投稿します。リレーは設定ファイルの `/nostr/relays` に列挙したもの全てに送ります。

**4.18.0 から、リレーが受理（NIP-20 の `OK`）を返したときだけ配信できたとみなします。**どれか 1 つのリレーが受理すれば成功、どのリレーも受理しなければ配信の失敗です。返事を待つのは `/nostr/publish/timeout/seconds`（既定 10 秒）まで。⚠ 4.17 までは送っただけで成功に数えていたので、リレーが受理していなくても[[監視]]は緑でした。⚠ 使っている nostr gem がリレーの TLS 証明書を検証しない問題があります（[#1740](https://github.com/pooza/tomato-shrieker/issues/1740)）。

## 設定項目

### /dest/nostr/private_key

- 投稿主の秘密鍵。
- `nsec1...` 形式（Bech32）と旧来の16進数文字列の両方を受け付けます。
- [[暗号化]]で暗号化した文字列を指定することも可能です（平文でそのまま書くより推奨）。

### /dest/nostr/relays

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
# config/sources/daily-greeting.yaml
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
