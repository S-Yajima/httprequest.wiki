ブラウザで通信するHTTPリクエストが前提となりますが
画面に表示する情報がないレスポンスのstatusが存在します。


例) 200、404、500

200 正常な画面
404 NotFound
500 Server Error

いずれにしても、リクエスト→レスポンスの1往復で、
ブラウザに表示する正常な画面、Script、jSONデータかエラー画面が出力されます。

![](https://github.com/S-Yajima/httprequest/wiki/img/08_not_redirect.png)

例）302 リダイレクト

リクエスト→レスポンス　２往復（以上）で、ブラウザに表示する画面、データが出力されます。

![](https://github.com/S-Yajima/httprequest/wiki/img/07_redirect.png)

１往復目
Location:リダイレクト先URL

２往復目
status 200 HTML画面など
