## 設定項目

### /sources/\*/id

- 各々のソースの一意なID。指定は任意。
- 指定しない場合は、ソースの設定全体からのダイジェストをIDとする。
  - 設定を変更する度に別の値になる。
- 設定変更を行う度にIDが変わるのが望ましくない場合、明示的な指定を行う。

## 設定例
```yaml
sources:
  - id: good-text
    source:
      text: |
        こういうこともあろうかと、ちゃんと勉強してきたの。
        お茶わんは、回すの！
    schedule:
      at: '2020/5/18 18:00'
    dest:
      tags:
        - tag1
        - 'tag 2'
      hooks:
        - https://mstdn.example.com/mulukhiya/webhook/xxxxx
        - https://discordapp.com/api/webhooks/xxxxx/xxxxx/slack
```