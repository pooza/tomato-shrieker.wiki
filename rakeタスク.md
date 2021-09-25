rakeタスクの`*`のところには、各ソースのIDが入る。詳細は `bundle exec rake -T` 実行のこと。

## デーモンの操作

### rake restart

- tomato-shriekerを起動/再起動する。
### rake stop

- tomato-shriekerを終了する。

### rake start

- tomato-shriekerを起動する。
- ほとんどの状況で`rake restart`できる為、通常利用する必要はない。

## テキストソースの操作

### rake tomato:source:\*:shriek

- [[テキストソース]]の投稿を実行する。
- 設定されたスケジュールに関わらず、投稿を即実行する場合に使用。

## コマンドソースの操作

### rake tomato:source:\*:bundler

- [[コマンドソース]]がRubyのコマンドである場合に、その環境で`bundle install`を実行。
- [[コマンドソース]]の対象コマンドが `bundle` または `bundler` で始まる場合にのみ使用できる。
- `bundle install`はtomato-tootの権限で実行される。
- `bundle install`が必要な旨のエラーが発生する場合に、問題を解決できる場合がある。

### rake tomato:source:\*:exec

- [[コマンドソース]]の対象コマンドのみを実行する。 __投稿は行わない。__
- 実行秒数が標準エラー出力に出力される。
- コマンド部分の動作確認に使用する。

### rake tomato:source:\*:shriek

- [[コマンドソース]]の投稿を実行する。
- 設定されたスケジュールに関わらず、投稿を即実行する場合に使用。

## フィードソースの操作

[[フィードソース]]だけでなく、[[Googleニュースソース]]や[[ツイートタイムラインソース]]でも利用可。
### rake tomato:source:\*:fetch

- フィードのフェッチのみを実行。 __投稿は行わない。__
- 結果をYAMLで表示する。
- フィード自体の内容や、動作の確認に使用する。

### rake tomato:source:\*:touch

- ソースに対して現在時刻の空のエントリを登録する。
- 対象ソースの更新時刻が、現在時刻に更新される。

### rake tomato:source:\*:clear

- ソースの全エントリを削除。

### rake tomato:source:\*:purge

- ソースの古いエントリを削除。
- `/sources/*/keep/years`で指定された年数より古いエントリが削除の対象。未指定の場合はこのタスクを実行できない。
- 削除は1時間ごとに実行される為、明示的な実行は通常は不要。

### rake tomato:source:\*:shriek

- ソースの新着エントリの投稿を実行する。
- 設定されたスケジュールに関わらず、投稿を即実行する場合に使用。

## 管理

### rake test

- テストを全件実行する。
- 特定のテストケースのみ実行する場合は、[[コマンドラインツール]]の`bin/test.rb`の利用をお勧め。

### rake config:lint

- 設定ファイルの簡単なチェックを行う。
- `rake restart`時に毎回実行される為、明示的な実行は通常は不要。

### rake migration:run

- tomato-shrieker更新後の、データベースのマイグレーションを行う。
- `rake restart`時に毎回実行される為、明示的な実行は通常は不要。
