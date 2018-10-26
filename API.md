### POST /webhook/v1.0/toot/フックID

application/json形式でPOSTすると、対象インスタンスへのトゥートを行う。  
JSONの形式は、SlackやDiscordと互換性あり。（Slackを優先）  
フックのURLは、事前に `bundle exec rake server:hooks` にて確認しておくこと。

以下、実行例。

```
curl -H 'Content-Type: application/json' -X POST -d '{"text":"敵が増えてきた時に仕掛けてくるフラッシュ攻撃には気をつけろ！"}' https://mstdn.example.com/webhook/v1.0/toot/xxxx
```

実在しないフックIDには404を、JSONに適切なトゥート本文が含まれていない場合は400を返す。

### GET /webhook/v1.0/toot/フックID

フックと同じURLをGETすると、実在するフックには200を、実在しないフックには404を返す。  
フックURLの妥当性の監視に使用することを想定。

### GET /about

プログラム名とバージョン情報だけを含んだ簡単なJSON文書を出力するので、
必要に応じて監視などに使って頂くとよいと思う。  
設置先サーバにcurlがインストールされているなら、以下実行。

```
curl -i http://localhost:3009/about
```

以下、レスポンス例。

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=UTF-8
Content-Length: 114
X-Content-Type-Options: nosniff
Connection: keep-alive
Server: thin

{"mode":"webhook","request":{"path":"/about","params":{"captures":[]}},"response":{"message":"tomato-toot 2.0.0"}}
```