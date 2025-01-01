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

先頭にメソッドを示す「GET」の文字列が存在します。
次にURLパスを示す「/weather/jp/13/」が存在し、そのあとに「？」を挟んで、GETパラメータ「day=1」が存在します。
GETパラメータはブラウザのURLアドレスバーに表示されます。
さらにHTTPのバージョンを示す文字が含まれています。

HTTPリクエストの1行目はリクエストラインと呼ばれ、2行目からはHTTPリクエストヘッダの情報が続きます。


■ HTTPレスポンスの例
![test](https://github.com/S-Yajima/httprequest/wiki/img/04_res_sample.png)

先頭の行はステータスラインと呼ばれ、例ではstatusコードを示す値「200」が存在します。
2行目から続くレスポンスヘッダから1行の空行を挟み、「レスポンスボディ」が存在します。

レスポンスボディはHTML、XMLであるケースのみではなく、Scriptや画像ファイルのバイナリ情報というケースもあります。


■ HTTPリクエストの例 (POST)

![test](https://github.com/S-Yajima/httprequest/wiki/img/06_post_req_sample.png)

リクエストラインの先頭がGETではなくPOSTと記載されています。
HTTPリクエストヘッダの終行からさらに空行を1行挟み、POSTパラメータが存在します。

POSTパラメータはブラウザのURLアドレスバーには表示されません。
