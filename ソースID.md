## 概要

- 各々のソースを見分ける一意な名前。[[コマンドラインツール]]の `bin/shrieker source …` や、[[監視]]の `/healthz/source/:id` で使います。
- **ソース定義のファイル名が ID になります**（4.3.0〜）。`config/sources/good-text.yaml` に書いたソースの ID は `good-text` です。
  - ファイルの中に `id` は書きません。
  - 拡張子は `.yaml` / `.yml` のどちらでも読みます。同じ名前で両方を置かないでください。
- ID に使えるのは英数字と `_` `.` `-` です。
- ⚠ **ID を変える（ファイル名を変える）と、別のソースとして扱われます。**投稿済みの記録や実行の履歴は引き継がれません。

## 設定例

```yaml
# config/sources/good-text.yaml（ID は good-text）
source:
  text: |
    こういうこともあろうかと、ちゃんと勉強してきたの。
    お茶わんは、回すの！
schedule:
  at: '2020/5/18 18:00'
dest:
  tags:
    - tag1
    - 'tag 2'
  hooks:
    - https://mstdn.example.com/mulukhiya/webhook/xxxxx
    - https://discordapp.com/api/webhooks/xxxxx/xxxxx/slack
```

```sh
bin/shrieker source list                 # ID の一覧
bin/shrieker source validate good-text   # この 1 件を検証
```

## 旧形式（`local.yaml` の `sources:`）での ID

4.2 までは、`config/local.yaml` の `sources:` 配列にまとめて書いていました。この形式もまだ読めますが、[[コマンドラインツール]]の `bin/migrate_sources.rb` で 1 ファイル = 1 ソースの形へ移すことを勧めます。

- 旧形式では、各ソースに `id:` を書きます。
- 書かなかった場合は、ソースの設定全体から計算したダイジェストが ID になります。**設定を変えるたびに別の値になる**ので、ID を固定したいときは明示してください。
