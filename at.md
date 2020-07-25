## 概要

- 指定時刻に投稿を行う。
- [[スケジューラデーモンモード]]でのみ有効。

## 設定項目

### /sources/\*/schedule/at
- ソースの解釈を行う時刻。サーバのローカルタイムで。
- 指定方法は、[rufus-scheduler](https://github.com/jmettraux/rufus-scheduler)に準じる。
- `post_at` でも可。

## 設定例
```
sources:
  - source:
      text: |
        みんなは光る宝石
        輝くいのちそのもの
    schedule:
      at: '2020/5/18 18:00'
    dest:
      hooks:
        - https://mstdn.example.com/mulukhiya/webhook/xxxxx
```