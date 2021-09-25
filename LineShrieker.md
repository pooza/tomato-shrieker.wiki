## 概要

- LINEアカウントにPOSTを行う。
- [公式ドキュメント](https://developers.line.biz/ja/docs/)も参照。

## 設定項目

### /sources/\*/dest/line/user_id
- 宛先のユーザーID / グループIDを指定。

### /sources/\*/dest/line/token
- チャンネルアクセストークン（長期）を指定。

## 設定例
```yaml
sources:
  - source:
      text: |
        高くかざしたHOLY SWORD
        また明日を切り拓いていく
    schedule:
      at: '2020/5/18 18:00'
    dest:
      line:
        user_id: your_user_id
        token: your_token
```
