# IcalendarSource

🆕 v3.9.0で追加

## 概要

iCalendar形式のカレンダー（Googleカレンダー、iCloudカレンダーなど）からイベント情報を取得し、投稿します。

## 設定例

### Googleカレンダーの例

```yaml
bots:
  - bot_name: calendar_notifier
    source:
      type: icalendar
      icalendar:
        url: https://calendar.google.com/calendar/ical/your_calendar_id/public/basic.ics
        keyword: イベント  # オプション: 特定キーワードを含むイベントのみ
    dest:
      type: misskey
      misskey:
        url: https://misskey.example.com/
        access_token: your_token
    schedule:
      every: 5m  # 5分ごとにチェック
```

## 機能

- 5分ごとに、5分以内に開始するイベントを通知（v3.9.0以降）
- イベントの日時に応じて、適切な文言で通知：
  - 直前（5分以内）: 「！このあとすぐ！」
  - 当日: 「！本日！」  
  - それ以外: 「○日前」（v3.9.3以降）

## 設定項目

### /source/icalendar/url
- iCalendar形式のカレンダーURL（.ics）
- 必須
- Googleカレンダーの場合: カレンダー設定の「非公開アドレス」から取得

### /source/icalendar/keyword
- 特定のキーワードを含むイベントのみを対象にする
- オプション

## 通知タイミングの変更履歴

- v3.9.0: 5分以内に開始するイベントを通知する機能を実装
- v3.9.1: 直前通知の文言を「！本日！」から「！このあとすぐ！」へ変更
- v3.9.2: 「本日」でも「このあとすぐ」でもない場合は「予定」と出力
- v3.9.3: 「！本日！」ではない場合は、「○日前」と出力

## 関連項目

- [[フィードソース]]
- [[Googleニュースソース]]
