rakeタスクは管理系の補助用途に絞られました。詳細は `bundle exec rake -T` 実行のこと。

> [!IMPORTANT]
> 4.0 で変更がありました。
> - __デーモンの起動/停止__ (`rake start` / `rake stop` / `rake restart`) は廃止されました。`systemd` / `rc.d` から `bin/scheduler_daemon.rb` を直接起動してください。
> - __ソース単位の操作__ (`rake tomato:source:*:shriek` など) は廃止され、[[コマンドラインツール]]の `bin/shrieker source` サブコマンドに置き換えられました。

## 管理

### rake test

- テストを全件実行する。
- 特定のテストケースのみ実行する場合は、[[コマンドラインツール]]`test.rb`の利用をお勧め。

### rake config:lint

- 設定ファイルの簡単なチェックを行う。
- `rake restart`時に毎回実行される為、明示的な実行は通常は不要。

### rake migration:run

- tomato-shrieker更新後の、データベースのマイグレーションを行う。
- `rake restart`時に毎回実行される為、明示的な実行は通常は不要。
