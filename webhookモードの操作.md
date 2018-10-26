### bundle exec rake server:hooks

全てのwebhookのURLを表示する。[[設定ファイル]]の `/root_url` や `/salt` が影響。  
URLを知られてしまったら、誰でもトゥートが行える。__パスワード同様の厳重な管理を！__  

### bundle exec rake server:start

デーモン起動。 `bundle exec rake start` でも可。

### bundle exec rake server:stop

デーモン停止。 `bundle exec rake stop` でも可。

### bundle exec rake server:restart

デーモン再起動。 `bundle exec rake restart` でも可。
