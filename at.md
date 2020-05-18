## 概要

- 指定時刻に投稿を行う。
- [[スケジューラデーモンモード]]でのみ有効。

## 設定項目

### /sources/*/at
- ソースの解釈を行う時刻。サーバのローカルタイムで。
- `post_at` でも可。

## 設定例
```
sources:
  - source:
      text: |
        夢みたい、恋したい、超めいっぱい。
        微笑んで、おまじない。
    at: '2020/5/18 18:00'
    hooks:
      - https://mstdn.example.com/mulukhiya/webhook/xxxxx
```