## 概要

- GitHub リポジトリのリリースやコミットの新着を投稿。
- 中身は [[フィードソース]] で、リポジトリの Atom フィードを読みます。[[キーワード]]利用可。

## 設定項目

### /source/github/repository

- `pooza/tomato-shrieker` の形で指定。
- `/source/github/repos` でも可。

### /source/github/timeline

- `releases` か `commits`。デフォルトは `releases`。

### /source/negative_keyword

- デフォルトは `Merge pull request`（マージコミットを投稿しない）。
- 指定すると置き換わります。

### /dest/account/bot

- デフォルトは `false`。

## 設定例

```yaml
# config/sources/tomato-shrieker-releases.yaml
source:
  github:
    repository: pooza/tomato-shrieker
    timeline: releases
dest:
  hooks:
    - https://mstdn.example.com/mulukhiya/webhook/xxxxx
```
