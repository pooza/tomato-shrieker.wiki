以下、主要な操作のみ。詳細は `bundle exec rake -T` 実行のこと。

## bundle exec rake start
- スケジューラデーモンに対する、起動。

## bundle exec rake stop
- スケジューラデーモンに対する、終了。

## bundle exec rake restart
- スケジューラデーモンに対する、再起動。

## bundle exec rake crawl

- `bin/crawl.rb` を実行し、登録したフィードのクロールと新着エントリのトゥートを行う。

## bundle exec rake touch

- `bin/crawl.rb --silence` を実行。登録したフィードのクロール後、タイムスタンプの更新のみを行う。

## bundle exec rake clean

- 過去記事を削除。
- 直後に `bundle exec rake touch` の実行を推奨。

## bundle exec rake migrate

- DBのマイグレーションを行う。アップデート時に実行。

## bundle exec rake test

- テストを実行。
