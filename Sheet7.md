# 接続情報を設定ファイルから取得するようにする。
> * 要件：接続情報（サーバー名、データベース名）を設定ファイルで定義できるようにしたい。

## 設定ファイル（App.config）

ソリューションエクスプローラ、プロパティ
![](images/20200520131919.png)<br>
設定タブを開き、以下を設定。
![](images/20200520132038.png)<br>
|名前|値|
|-|-|
|ServerName|サーバー名|
|DatabaseName|データベース名|

App.configに設定が作成される。<br>
![](images/20200520133021.png)
![](images/20200520133034.png)

## Class_SQLSERVER の改修
```vb
    Public Sub New()
        Dim ServerName As String = My.Settings.ServerName 'サーバー名(またはIPアドレス)
        Dim DatabaseName As String = My.Settings.DatabaseName 'データベース
        Dim St As String
        St = "Server=" & ServerName & ";"
        St &= "integrated security=SSPI;"
        St &= "initial catalog = " & DatabaseName & ";"

        '接続文字を作成するコンストラクタ
        _conn.ConnectionString = St

    End Sub
```