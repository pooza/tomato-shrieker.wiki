## 概要

- 一定時間ごとに投稿を行う。

## 設定項目

### /schedule/every
- 実行の周期。`1h`（1時間ごと） `1d`（1日ごと）等々。
- 指定方法は、[rufus-scheduler](https://github.com/jmettraux/rufus-scheduler)に準じる。

## 設定例
```yaml
# config/sources/example.yaml
source:
  text: |
    こころをこめて
    わたしは唄おう
schedule:
  every: 1h
dest:
  hooks:
    - https://mstdn.example.com/mulukhiya/webhook/xxxxx
```

## 失敗した実行のやり直し

`/schedule/retry` で、1 件も配信できずに失敗した実行をあとでやり直せます（4.18.0〜）。書き方は[[cron]]を参照してください。
