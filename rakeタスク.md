以下、主要な操作のみ。詳細は `bundle exec rake -T` 実行のこと。

## スケジューラデーモンモードむけ

[[スケジューラデーモンモード]] で使用する。

### 起動
```sh
bundle exec rake start
```

### 終了
```sh
bundle exec rake stop
```

### 再起動
```sh
bundle exec rake restart
```
- 起動してない状態からの起動も、これを使えばよい。

## クラシックモードむけ

[[クラシックモード]] で使用する。

### クロール
```sh
bundle exec rake crawl
```
- [[crawl.rbコマンド]]を実行し、登録された全てのソースをマルチスレッドで同時に解釈。
- [[フィードソース]]に対しては、登録したフィードのクロールと新着エントリの投稿を行う。
- 実行タイミングについての設定（[[at]],[[every]],[[cron]]）は無視する。

### 日付のみ更新（touch）
```sh
bundle exec rake touch
```
- [[crawl.rbコマンド]]を`--silent`オプションと共に実行。
- [[フィードソース]]に対しては、登録したフィードのクロール後、タイムスタンプの更新のみを行う。
- [[テキストソース]]や[[コマンドソース]]に対しては何も行わない。
- 実行タイミングについての設定（[[at]],[[every]],[[cron]]）は無視する。

## 管理

### 記事削除
```sh
bundle exec rake clean
```
- すべての記事を削除。
- 直後にtouchの実行を推奨。

### 古い記事の削除（パージ）
```sh
bundle exec rake tomato:purge:run
```
フィード自体のエントリ数の2倍のエントリをデータベースに残し、それより古いものを削除する。（2倍という乗数は[[/sources/\*/source/expire|フィードソース#sourcessourceexpire]]にて変更可能）  
実際には削除せず、結果だけ確認したい場合は `tomato:purge:run` ではなく `tomato:purge:dryrun` を実行。  
手動で実行しなくとも、1時間ごとに実行される。

### マイグレーション
```sh
bundle exec rake migrate
```
- DBのマイグレーションを行う。tomato-shrieker自体のアップデート時に実行。

### 設定ファイルの検証
```sh
bundle exec rake config:lint
```
- 設定ファイルの[スキーマ](https://github.com/pooza/tomato-shrieker/tree/master/config/schema)との照合を行い、必須項目や型を調べる。
- 値の妥当性までは確認しておらず、全ての設定ミスが検出できるわけではない。

### テスト
```sh
bundle exec rake test
```
