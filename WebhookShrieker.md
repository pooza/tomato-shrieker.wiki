## 概要

- Slack Incoming Webhooks互換webhookにPOSTを行う。

## 互換性のあるwebhookの例
- Slack
- Discord
  - Discordのネイティブwebhookをまず作成し、末尾に `/slack` を加える。
- 拙作[モロヘイヤ](https://github.com/pooza/mulukhiya-toot-proxy)がインストールされたFediverseインスタンス。
- [tsunagal/matrix-webhook](https://github.com/tsunagal/matrix-webhook) が置かれた Matrix ホームサーバー（4.7.0〜。後述の `type: tsunagal`）

> [!IMPORTANT]
> **4.14.0 から、投稿はリダイレクトを追いません。webhook の URL は、リダイレクトしない最終的な URL（`https://`）を書いてください。**webhook が 3xx を返すと、その配信は `Ginseng::GatewayError: Bad response 301`（など）で失敗します。4.13.0 までは 301 / 302 を追って GET に化け、本文が落ちたまま「成功」と数えていました。転送先の調べ方は[[監視]]の「`Bad response 3xx` の読み方」を参照。`bin/shrieker source validate` は `http://` の webhook を WARN します。

## 設定項目

### /dest/hooks
- webhookのURLを配列で指定。
- 各要素は **URL 文字列**か**オブジェクト**のどちらでも書けます。

| キー | 必須 | 内容 |
|------|------|------|
| `url` | 必須 | 送信先 webhook の URL |
| `type` | 任意 | 宛先の種別。いまのところ `tsunagal` のみ。省略すると Slack 互換の素の webhook 扱い（4.7.0〜） |
| `channel` | 任意 | Matrix のルームエイリアス（`#name:server` 形式） |
| `room_id` | 任意 | Matrix のルーム ID（`!xxxx:server` 形式。`channel` との択一） |

> [!NOTE]
> `channel` / `room_id` は matrix-webhook 側の解釈です。Slack / Discord / モロヘイヤ宛に書いても無視されます。

## 設定例
```yaml
# config/sources/example.yaml
source:
  text: |
    高くかざしたHOLY SWORD
    また明日を切り拓いていく
schedule:
  at: '2020/5/18 18:00'
dest:
  hooks:
    - https://mstdn.example.com/mulukhiya/webhook/xxxxx
    - https://discordapp.com/api/webhooks/xxxxx/xxxxx/slack
    - url: https://synapse.example.com/webhook
      type: tsunagal
      channel: '#news:synapse.example.com'
```

## /dest/spoiler_text

- 投稿に付ける CW の文言。デフォルトは無し。受け取った側が対応していなければ無視されます。

## 添付

フィードのエントリに添付があれば、`attachments` に `image_url` として URL を渡します（[[フィードソース]]）。tomato-shrieker は取得せず、どう扱うかは受け取った側しだいです。4.24.0 から http / https の URL だけを渡します。

## 全員宛てのメンションの区切り（4.24.0〜）

フィードや予定のエントリに書かれた `<!channel>` / `<!group>` / `<!here>` / `<!everyone>` / `<!subteam^…>` は、`< !channel>` の形に区切って送ります。配信元が Slack の全員へ通知を飛ばせないようにするためです。

- [[テキストソース]]や[[コマンドソース]]に自分で書いたものは、そのまま送ります。
- 個人宛て（`<@U123>`）は区切りません。

## Matrix（matrix-webhook）宛の指定 — `type: tsunagal`（4.7.0〜）

Matrix へ投稿する場合は、`type: tsunagal` を明示してください。

> [!IMPORTANT]
> **`type` を書かないと CW（`spoiler_text`）が黙って落ちます。**matrix-webhook は `text` / `channel` / `room_id` / `format` しか見ないため、未知のフィールドは**エラーにもならずに無視される**からです。同じソースをモロヘイヤと matrix-webhook の両方へ流すと、Matrix 宛だけ内容が欠けます。

`type: tsunagal` を書くと、CW を**本文の先頭へ畳んで**送ります（CW ＋ 空行 ＋ 本文）。Matrix には CW の標準が無いため、これは tomato-shrieker 独自の見せ方です。

4.22.0 から、エントリのあるソース（フィードなど）では記事の題を `title` で送ります（`[prefix] 記事の題`）。matrix-webhook はこれを投稿ごとのスレッドのタイトルにします（長さの切り詰めは matrix-webhook 側）。エントリの無いソース（[[テキストソース]]・[[コマンドソース]]）や題が空のときは送らず、従来どおり本文の 1 行目がタイトルになります。

> [!NOTE]
> `room_id` や `channel` の有無で自動判定はしません。`channel` は Slack でも意味を持つ名前で、判定に使うと取り違えるためです。**必ず `type` を明示してください。**
