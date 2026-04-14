## 概要

YouTubeの特定チャンネルの新着動画を通知します。

内部的には[[フィードソース]]の一種で、チャンネルの RSS フィード (`https://www.youtube.com/feeds/videos.xml?channel_id=...`) を読み込んでいます。[[キーワード]]・`keep/years` 等、フィードソースの設定項目はほぼそのまま利用可能です。

## 設定項目

### /sources/\*/source/youtube/channel/id

- YouTubeチャンネルのID（`UC` で始まる文字列）。
- 例: `https://www.youtube.com/channel/UCxxxxxxxxxxxx` の `UCxxxxxxxxxxxx` 部分。

### /sources/\*/source/youtube/channel/url

- `/source/youtube/channel/id` の代わりにチャンネルページのURLを直接指定することもできます。`@ハンドル` 形式のURLも解釈可能。
- `id` と `url` はどちらか片方だけ指定します。両方ある場合は `url` が優先されます。

### /sources/\*/source/keyword / negative_keyword

- [[キーワード]]参照。動画タイトルや概要でのフィルタリングに使用。

## 設定例

```yaml
sources:
  - id: dai-no-daibouken
    source:
      youtube:
        channel:
          url: https://www.youtube.com/@saikyojump
      keyword: ダイの大冒険
    schedule:
      every: 30m
    dest:
      mastodon:
        url: https://mstdn.example.com/
        token: your_token
```

## 関連項目

- [[フィードソース]]
- [[Googleニュースソース]]
- [[IcalendarSource]]
