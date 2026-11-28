## 概要

- Googleニュースで検索を行い、その新着記事を投稿する。
- 内部的には[[フィードソース]]の一種であるため、[[フィードソース]]を対象とした設定項目はほぼ利用可。
- [[キーワード]]利用可。

## 設定項目

### /source/news/phrase
- Googleニュースで検索を行うフレーズ。
- 4.16.0 から、空文字・空白だけの値は `bin/shrieker source validate` が NG にします。

### /source/news/url
- `phrase` の代わりに、Googleニュースの検索結果RSSのURLを直接指定することもできます。

### /source/news/dedupe
- 類似タイトル記事の重複投稿抑止。デフォルトは `true` （有効）。
- 直近48時間の投稿済みエントリに対して、タイトルのバイグラムJaccard類似度が 0.4 以上であれば投稿をスキップします。
- Googleニュースは同じ話題を微妙に異なる見出しで複数回流してくることがあるため、既定で有効にしています。無効化したい場合のみ `false` を指定。
- 4.22.0 から、**同じ取得で先に通した候補**とも比べます。同じ見出しが一度に何件も来ても 1 件になります（4.21.0 までは投稿済みのエントリとだけ比べていました）。
- ⚠ **このソースとして読まれているときだけ効きます。**`/source/feed` にクリーナーの URL（`…/clean?q=…`）を直に書くと[[フィードソース]]になり、類似判定は掛かりません。`/source/news/phrase` と `/source/news/cleaner/url` で書いてください。

### /source/news/cleaner/url
- [google-news-rss-cleaner](https://github.com/pooza/google-news-rss-cleaner) など、Googleニュースの中間URL (`https://news.google.com/...`) を元記事URLに解決するプロキシのURLを指定。
- 設定するとフィードのフェッチ先がプロキシに切り替わり、エントリが元記事URLで得られるようになります。
- アプリ全体のデフォルトは `/google/news/cleaner/url` で指定でき、ソース単位で上書き可能です。⚠ `/google/news` の下の綴りを誤る（`cleaner/uri` など）と黙って直接読みに倒れるので、`rake config:lint` が NG にします（4.20.0〜）。使わないなら `cleaner: null` とも書けます（4.21.0〜）。登録のたびにログへ `cleaner: true/false` が出ます。
- **どちらも書かなければ、Googleニュースの RSS を直接読みます**（エントリの URL は Googleニュースの中間 URL になります）。⚠ 4.15.0 までは、どちらも書いていないとソースを作れませんでした（4.16.0 で修正）。
- `phrase` 指定時のみ有効。`url` 指定ソースには効きません。

## 設定例
```yaml
# config/sources/masuko.yaml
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
    - https://mstdn.example.com/mulukhiya/webhook/xxxxx
  tags:
    - サンクルミエール通信
  mulukhiya:
    enable: true
    url: https://mstdn.example.com/
    tagging:
      enable: true
```
