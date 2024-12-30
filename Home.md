# HTTPリクエスト

HTTPリクエストについて見解を記します。
初学者にとってわかりにくいGET、POSTといったメソッドの概念と
ステータス301、302のリダイレクトレスポンスを記します。


### HTTPリクエストの役割

HTTPリクエストの主な役割は、クライアントがサーバーに対して特定の処理を要求することです。
クライアントからサーバーに対しHTTPリクエストを送信することで処理を要求し、
サーバーはクライアントにHTTPレスポンスを送信することで要求された処理の結果を返します。

![test](https://github.com/S-Yajima/httprequest/wiki/img/01_HTTP.png)


サーバーに要求するクライアント側のアプリケーションはEdgeやChromeなどブラウザとは限りません。
LINE、Teamsなど世間一般に出回っているメッセンジャーアプリや、
その他さまざまなアプリケーション、デーモンがHTTPを利用しています。

例えば、様々なアプリケーションが新規バージョンの存在確認をHTTPリクエストで行っています。

![test](https://github.com/S-Yajima/httprequest/wiki/img/any.png)


### HTTPリクエスト/レスポンスの構造

`GET /weather/jp/13/?day=1 HTTP/2`
`Host: weather.yahoo.co.jp`
`Cookie: B=f3aj4odjn42na&b=3&s=vf; XB=f3aj4odjn42na&b=3&s=vf; A=9n95kkhjn42na&sd=A&t=1735527146&u=1735527146&v=1; XA=9n95kkhjn42na&sd=A&t=1735527146&u=1735527146&v=1`
`User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:133.0) Gecko/20100101 Firefox/133.0`
`Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8`
`Accept-Language: ja,en-US;q=0.7,en;q=0.3`
`Accept-Encoding: gzip, deflate, br`
`Upgrade-Insecure-Requests: 1`
`Sec-Fetch-Dest: document`
`Sec-Fetch-Mode: navigate`
`Sec-Fetch-Site: none`
`Sec-Fetch-User: ?1`
`Priority: u=0, i`
`Te: trailers`


