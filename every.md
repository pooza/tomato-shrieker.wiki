## 概要

- 指定時刻に投稿を行う。
- [[スケジューラデーモンモード]]でのみ有効。

## 設定項目

### /sources/*/every
- 実行の周期。
- `1h`（1時間ごと） `1d`（1日ごと）等々。
- その他の指定方法は、[rufus-scheduler](https://github.com/jmettraux/rufus-scheduler)に準じる。
- `period` でも可。

## 設定例
```
sources:
  - source:
      text: |
        夢みたい、恋したい、超めいっぱい。
        微笑んで、おまじない。
    every: 1h
    hooks:
      - https://mstdn.example.com/mulukhiya/webhook/xxxxx
```