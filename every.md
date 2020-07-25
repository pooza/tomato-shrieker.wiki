## 概要

- 一定時間ごとに投稿を行う。
- [[スケジューラデーモンモード]]でのみ有効。

## 設定項目

### /sources/\*/schedule/every
- 実行の周期。`1h`（1時間ごと） `1d`（1日ごと）等々。
- 指定方法は、[rufus-scheduler](https://github.com/jmettraux/rufus-scheduler)に準じる。
- `period` でも可。

## 設定例
```
sources:
  - source:
      text: |
        こころをこめて
        わたしは唄おう
    schedule:
      every: 1h
    dest:
      hooks:
        - https://mstdn.example.com/mulukhiya/webhook/xxxxx
```