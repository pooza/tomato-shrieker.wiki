## 概要

- Googleニュースで検索を行い、その新着記事を投稿する。
- 内部的には[[フィードソース]]の一種であるため、[[フィードソース]]を対象とした設定項目はほぼ利用可。
- [[キーワード]]利用可。

## 設定項目

### /sources/\*/source/news/phrase
- Googleニュースで検索を行うフレーズ。

## 設定例
```yaml
sources:
  - id: masuko
    source:
      news:
        phrase: プリキュア
      negative_keyword: まいじつ
    keep:
      years: 1
    dest:
      account:
        bot: true
      hooks:
        - https://precure.ml/mulukhiya/webhook/xxxxx
      tags:
        - サンクルミエール通信
      mulukhiya:
        url: https://precure.ml/
        tagging:
          enable: true
```
