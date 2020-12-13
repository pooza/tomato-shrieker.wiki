## 概要

- cronライクな構文で指定。
- [[スケジューラデーモンモード]]でのみ有効。

## 設定項目

### /sources/\*/schedule/cron
- 実行の周期。 `0 6 * * *` （毎日の6:00）等。
- 指定方法は、[rufus-scheduler](https://github.com/jmettraux/rufus-scheduler)に準じる。

## 設定例
```yaml
sources:
  - source:
      text: |
        新しい朝がきた
        希望の麻田飴
    schedule:
      cron: '0 6 * * *'
    dest:
      hooks:
        - https://mstdn.example.com/mulukhiya/webhook/xxxxx
```