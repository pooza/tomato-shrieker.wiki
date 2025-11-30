# YouTubeChannelSource

🆕 v3.9.0で追加

## 概要

YouTube特定チャンネルの新着動画を通知します。

## 設定例

```yaml
bots:
  - bot_name: youtube_notifier
    source:
      type: youtube_channel
      youtube_channel:
        channel_id: UCXxxxxxxxxxxxxxx  # YouTubeチャンネルID
        keyword: ダイの大冒険  # オプション: 特定キーワードを含む動画のみ
    dest:
      type: mastodon
      mastodon:
        url: https://mastodon.example.com/
        access_token: your_token
    schedule:
      every: 30m  # 30分ごとにチェック
```

## 設定項目

### /source/youtube_channel/channel_id
- YouTubeチャンネルのID
- 必須
- チャンネルページのURLから確認できます
  - 例: `https://www.youtube.com/channel/UCXxxxxxxxxxxxxxx` の `UCXxxxxxxxxxxxxxx` 部分

### /source/youtube_channel/keyword
- 特定のキーワードを含む動画のみを対象にする
- オプション
- 複数のキーワードを指定したい場合は、正規表現も使用可能

## チャンネルIDの調べ方

1. YouTubeでチャンネルページを開く
2. URLを確認:
   - 新形式: `https://www.youtube.com/@チャンネル名` の場合、ページのソースから`channel_id`を探す
   - 旧形式: `https://www.youtube.com/channel/UCxxxxxx` の場合、そのまま使用

3. または、[YouTube Channel ID Finder](https://www.google.com/search?q=youtube+channel+id+finder)などのツールを使用

## 使用例

最強ジャンプチャンネルの、ダイの大冒険関連動画を通知:

```yaml
source:
  type: youtube_channel
  youtube_channel:
    channel_id: UCxxxxxxxxxxxx  # 最強ジャンプのチャンネルID
    keyword: ダイの大冒険
```

## 関連項目

- [[フィードソース]]
- [[Googleニュースソース]]
- [[IcalendarSource]]
