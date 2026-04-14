## 概要

iCalendar形式のカレンダー（Googleカレンダー、iCloudカレンダーなど）から予定を取得し、開始前・当日・数日前などのタイミングで投稿します。

## 設定項目

### /sources/\*/source/calendar

- iCalendar形式のカレンダーURL (.ics)。
- Googleカレンダーの場合は「設定と共有」→「カレンダーの統合」の「非公開URL (iCal形式)」から取得できます。
- `/source/ical` でも可。

### /sources/\*/source/keyword / negative_keyword

- [[キーワード]]参照。タイトル・本文に対する絞り込み。

### /sources/\*/source/days

- 何日前から投稿対象にするかを整数で指定。デフォルトは `3`。
- 例: `3` の場合、開始日の3日前から当日までの間、毎日1回投稿されます。

### /sources/\*/source/google

- Google カレンダー特有の補正（終日予定の終了日ずれ、Google Meet のリンク除去、場所のカンマ以降削除）を行うかどうか。
- 省略時は URL のホストに `google` が含まれていれば自動で有効になります。

### /sources/\*/schedule/remind/enable

- `true` にすると、開始直前のリマインド投稿を有効にします。デフォルトは `false`。
- 有効な場合、通常のスケジュール投稿とは別に、開始 N 分前にもう1度投稿します。

### /sources/\*/schedule/remind/minutes

- リマインド投稿の対象とする「開始まで残り何分以内か」を指定。デフォルトは `5`。
- この値を周期として Rufus ジョブが走り、該当する予定があれば `remind: true` 付きのテンプレートで投稿されます。

### /sources/\*/dest/template

- 既定のテンプレートは `calendar`。`/dest/template` で上書きできます。
- テンプレートから `remind` 変数を参照することで、通常投稿とリマインド投稿を書き分けられます。

## 設定例

```yaml
sources:
  - id: my-schedule
    source:
      calendar: https://calendar.google.com/calendar/ical/your_calendar_id/public/basic.ics
      days: 3
    schedule:
      every: 1d
      remind:
        enable: true
        minutes: 5
    dest:
      misskey:
        url: https://misskey.example.com/
        token: your_token
```

## 関連項目

- [[フィードソース]]
- [[Googleニュースソース]]
- [[YouTubeChannelSource]]
