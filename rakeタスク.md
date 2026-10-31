rakeタスクは管理系の補助用途に絞っています。一覧は `bundle exec rake -T` で確認できます。

> [!IMPORTANT]
> - __デーモンの起動/停止__ は rake にありません。`systemd` / `rc.d` から `bin/scheduler_daemon.rb` を起動してください。
> - __ソース単位の操作__ は、[[コマンドラインツール]]の `bin/shrieker source` サブコマンドで行います。

## 管理

### rake test

- テストを全件実行する。
- 特定のテストケースのみ実行する場合は、[[コマンドラインツール]]`test.rb`の利用をお勧め。

### rake config:lint

- 設定ファイルの簡単なチェックを行う。
- 設定ファイルを書き換えたら、再起動の前に実行することを推奨。

### rake migration:run / rake migrate

- データベースのマイグレーションを行う。`rake migrate` は `rake migration:run` の別名。
- 未適用のマイグレーションはデーモンの起動時に自動で適用されるため、明示的な実行は通常は不要。

### rake bundle:check

- gem が新しいかを確かめる。古ければ `gems is not fresh.` を出して終了コード 1 で終わる。

### rake bundle:update

- `bundle update` を実行する。

### rake cert:check

- CA 証明書のバンドル（`cert/cacert.pem`）が新しいかを確かめる。古ければ `is not fresh.` を出して終了コード 1 で終わる。

### rake cert:update

- CA 証明書のバンドルを取得し直す。
