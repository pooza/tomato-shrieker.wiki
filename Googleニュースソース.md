## 概要

- Googleニュースで検索を行い、その新着記事を投稿する。
- 内部的には[[フィードソース]]の一種であるため、[[フィードソース]]を対象とした設定項目はほぼ利用可。
- [[キーワード]]利用可。

## 設定項目

### /sources/\*/source/news/phrase
- Googleニュースで検索を行うフレーズ。

### /sources/\*/source/news/url
- `phrase` の代わりに、Googleニュースの検索結果RSSのURLを直接指定することもできます。

### /sources/\*/source/news/dedupe
- 類似タイトル記事の重複投稿抑止。デフォルトは `true` （有効）。
- 直近48時間の投稿済みエントリに対して、タイトルのバイグラムJaccard類似度が 0.4 以上であれば投稿をスキップします。
- Googleニュースは同じ話題を微妙に異なる見出しで複数回流してくることがあるため、既定で有効にしています。無効化したい場合のみ `false` を指定。

### /sources/\*/source/news/cleaner/url
- [google-news-rss-cleaner](https://github.com/pooza/google-news-rss-cleaner) など、Googleニュースの中間URL (`https://news.google.com/...`) を元記事URLに解決するプロキシのURLを指定。
- 設定するとフィードのフェッチ先がプロキシに切り替わり、エントリが元記事URLで得られるようになります。
- アプリ全体のデフォルトは `/google/news/cleaner/url` で指定でき、ソース単位で上書き可能です。
- `phrase` 指定時のみ有効。`url` 指定ソースには効きません。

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
