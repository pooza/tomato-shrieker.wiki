## 概要

- cronライクな構文で指定。
- [[スケジューラデーモンモード]]でのみ有効。

## 設定項目

### /sources/\*/cron
- 実行の周期。
- `0 6 * * *` 毎日の6:00等。
- 指定方法は、[rufus-scheduler](https://github.com/jmettraux/rufus-scheduler)に準じる。

## 設定例
```
sources:
  - source:
      text: |
        夢みたい、恋したい、超めいっぱい。
        微笑んで、おまじない。
    cron: '0 6 * * *'
    hooks:
      - https://mstdn.example.com/mulukhiya/webhook/xxxxx
```