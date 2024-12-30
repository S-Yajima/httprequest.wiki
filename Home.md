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


### HTTPリクエスト/レスポンスの構造

まずはGETリクエストの例として
Yahoo Japan 天気予報(weather.yahoo.co.jp)の東京(13番)にアクセスした際の
HTTPリクエストとレスポンスを掲載します。

■ HTTPリクエストの例 (GET)
![test](https://github.com/S-Yajima/httprequest/wiki/img/03_req_sample.png)

■ HTTPレスポンスの例
![test](https://github.com/S-Yajima/httprequest/wiki/img/04_res_sample.png)

■ HTTPリクエストの例 (POST)

![test](https://github.com/S-Yajima/httprequest/wiki/img/06_post_req_sample.png)

