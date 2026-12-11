## 概要

iCalendar形式のカレンダー（Googleカレンダー、iCloudカレンダーなど）から予定を取得し、開始前・当日・数日前などのタイミングで投稿します。

4.16.0 から、URL のほかに**コマンドの出力**も読めます（下の「コマンドの出力を読む」）。

## 設定項目

### /source/calendar

- iCalendar形式のカレンダーURL (.ics)。
- Googleカレンダーの場合は「設定と共有」→「カレンダーの統合」の「非公開URL (iCal形式)」から取得できます。
- `/source/ical` でも可。
- **リダイレクト先を検証します**（4.20.0〜）。書いた URL のホストと、同じホストへのリダイレクトはそのまま追います。⚠ 別のホストへ飛ぶ先が内部ホスト（LAN・ループバックなど）なら、取りにいかずに error（`Rejected host '…'`）になります（[[フィードソース]]と同じ）。

### /source/ical/command（4.16.0〜）

- URL の代わりにコマンドを書くと、その標準出力を iCalendar として読みます。下の「コマンドの出力を読む」を参照。

### /source/keyword / negative_keyword

- [[キーワード]]参照。タイトル・本文に対する絞り込み。

### /source/days

- 何日前から投稿対象にするかを整数で指定。デフォルトは `3`。
- 例: `3` の場合、開始日の3日前から当日までの間、毎日1回投稿されます。
- `0` なら当日だけ。負の値は 4.22.0 から `bin/shrieker source validate` が NG にします。

### /source/google

- Google カレンダー特有の補正（終日予定の終了日ずれ、Google Meet のリンク除去、場所のカンマ以降削除）を行うかどうか。
- 省略時は URL のホストに `google` が含まれていれば自動で有効になります。

### /schedule/remind/enable

- `true` にすると、開始直前のリマインド投稿を有効にします。デフォルトは `false`。
- 有効な場合、通常のスケジュール投稿とは別に、開始 N 分前にもう1度投稿します。

### /schedule/remind/minutes

- リマインド投稿の対象とする「開始まで残り何分以内か」を指定。デフォルトは `5`。
- この値を周期として Rufus ジョブが走り、該当する予定があれば `remind: true` 付きのテンプレートで投稿されます。
- リマインドの失敗はログに出し、4.22.0 から Sentry にも送ります（tag `job: remind`。続けて失敗している間は最初の 1 回だけ）。[[監視]]の run の記録には入りません。

### /dest/template

- 既定のテンプレートは `calendar`。`/dest/template` で上書きできます。
- 命日など、予定の告知でない記念日には `anniversary` が使えます（4.16.1〜）。「❗️本日❗️」などの見出しと日付の行を付けず、「4月9日は、〈予定の題名〉。」と説明（DESCRIPTION）だけを投稿します。
- テンプレートから `remind` 変数を参照することで、通常投稿とリマインド投稿を書き分けられます。

### /schedule/cron

- 予定を調べて投稿する時刻。省略時は毎日 0:00（`0 0 * * *`）。
- ⚠ **時刻は [[cron]] で書きます。**このソースは既定の cron を持つので、[[every]] を書いても効きません。

### /dest/sanitize

- 既定（`fedi`）では、予定のタイトル・本文・場所にある `#タグ` や `@name` を、投稿先で意図しないハッシュタグ・メンションにならないよう `# タグ` の形に崩します（[[ハッシュタグ]]）。
- 予定の本文に書いたハッシュタグをそのまま生かしたいときは `html` を指定します。
- 宛先がすべて Mastodon なら `mastodon`（4.21.0〜）も選べます。Mastodon がリンクにする位置だけを崩します（[[ハッシュタグ]]）。⚠ 宛先に Misskey が混ざるときは使わないでください。

## コマンドの出力を読む（4.16.0〜）

`/source/ical` に URL ではなくコマンドを書くと、その標準出力を iCalendar として読みます。カレンダーを URL で配っていないデータ（手元のデータベースや API から作る記念日など）を、「数日前から当日まで毎日告知する」に乗せられます。日数・テンプレート・リマインド・[[監視]]は URL のときと同じです。

```yaml
# config/sources/anniversary.yaml
source:
  ical:
    command:          # 配列、または文字列（sh を通して実行）
      - bin/anniv.rb
      - --ics
      - numbering_title
    dir: /path/to/dqdai-anniv
    # env:            # 環境変数。資格情報はここへ
    #   API_KEY: xxxxx
  days: 3
schedule:
  cron: '5 0 * * *'
dest:
  sanitize: html      # 本文のハッシュタグを生かす
  hooks:
    - https://mstdn.example.com/mulukhiya/webhook/xxxxx
monitor:
  silence_tolerance: 120d   # 予定の間隔より少し長く
```

### /source/ical/command

- 実行するコマンド。配列または文字列で、書き方は[[コマンドソース]]の `/source/command` と同じです（配列を勧めます）。
- 空のコマンドは error になります。

### /source/ical/dir

- コマンドを実行するディレクトリ。省略時は tomato-shrieker の設置先。
- ⚠ `/source/dir` ではありません（そちらは[[コマンドソース]]のもの）。

### /source/ical/env

- 実行時の環境変数。ここに書いた値は、ログとエラーメッセージで `[FILTERED]` に置き換わります（[[コマンドソース]]の「資格情報の扱い」と同じ）。

### コマンドが返すもの

- 標準出力に iCalendar（`BEGIN:VCALENDAR` 〜 `END:VCALENDAR`）を出し、0 で終了します。
- **「今日のぶん」ではなく、先の予定まで返してください。**`/source/days` 日前から拾うので、年をまたぐなら来年のぶんも要ります。
- 終日の予定は `DTSTART;VALUE=DATE:20260927` の形で、**`DTEND` は書かないのが簡単です**（開始日と同じ日として扱います）。⚠ `DTEND` を書くなら、規格どおり「翌日」にすると 2 日にまたがる予定として出ます（1 日戻すのは Google カレンダーのときだけ。`/source/google: true` で揃えられます）。
- 繰り返し（`RRULE`）を使うなら、`DTEND` も書いてください。

### 失敗と「該当なし」

| コマンドの結果 | 扱い |
|---|---|
| 0 で終了・予定あり | 該当する予定を投稿 |
| 0 で終了・**出力が空**、または予定 0 件のカレンダー | **該当なしとして正常**（何も投稿しない） |
| 0 で終了・空でないのに iCalendar として読めない | 失敗（`invalid iCalendar output: …`） |
| 0 で終了・出力が `END:VCALENDAR` で終わらない（途中で切れた・4.22.0〜） | 失敗（`invalid iCalendar output`）。4.21.0 までは読めたぶんだけ投稿していました |
| 0 以外で終了 | 失敗（理由は標準エラー出力） |

- ⚠ **「何も返さなくなった」コマンドは、正常のまま気づけません。**`monitor.silence_tolerance`（[[監視]]の「サイレント不発」）を、予定の間隔より少し長い値で必ず付けてください。
- **4.18.0 から、コマンドに締切があります**（既定 600 秒）。ソースごとに変えるなら `/source/ical/timeout`（`/source/timeout` ではありません）。書き方と止め方は[[コマンドソース]]と同じです。⚠ 4.17 までは締切が無く、戻らないコマンドはそのソースの以後の実行（リマインドを含む）を塞いでいました。
- **4.23.0 から、コマンドの出力にも上限があります**（既定 1 MiB・`/command/max_bytes`）。[[コマンドソース]]と同じです。
- ⚠ **リマインド（`/schedule/remind/enable: true`）を有効にすると、コマンドがその間隔（既定 5 分）ごとにも実行されます。**重いコマンド・副作用のあるコマンドでは有効にしないでください。

### 同じコマンドの出力を分ける

[[キーワード]]で、1 つのコマンドの出力をソースごとに分けられます。たとえば誕生日は 3 日前から、命日は当日だけ告知する場合:

```yaml
# config/sources/birthday.yaml
source:
  ical:
    command: [bin/anniv.rb, --ics, character]
    dir: /path/to/dqdai-anniv
  keyword: 誕生日
  days: 3
dest:
  sanitize: html
  hooks:
    - https://mstdn.example.com/mulukhiya/webhook/xxxxx
```

```yaml
# config/sources/deathday.yaml
source:
  ical:
    command: [bin/anniv.rb, --ics, character]
    dir: /path/to/dqdai-anniv
  keyword: 命日
  days: 0           # 当日だけ
dest:
  sanitize: html
  hooks:
    - https://mstdn.example.com/mulukhiya/webhook/xxxxx
```

## 設定例

```yaml
# config/sources/my-schedule.yaml
source:
  calendar: https://calendar.google.com/calendar/ical/your_calendar_id/public/basic.ics
  days: 3
schedule:
  cron: '0 7 * * *'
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
