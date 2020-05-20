# SQLSERVER　SELECT

> * 要件:ボタン押したら、SQLSERVER接続してStudents表をSELECTしてDataGridViewに表示してほしい

## フォーム編集
Button2を作成

![image33](https://raw.githubusercontent.com/ecs-hmanabe/SqlServerTest/master/Wiki/image33.png)


DataGridView1を追加

![image32](https://raw.githubusercontent.com/ecs-hmanabe/SqlServerTest/master/Wiki/image32.png)

今回は、追加、編集、削除を無効にしました。

![image31](https://raw.githubusercontent.com/ecs-hmanabe/SqlServerTest/master/Wiki/image31.png)

## Class_SQLSERVER.vbを入手
Class_SQLSERVER.vbを追加
Classファイルを作成しています。

[ダウンロード](https://raw.githubusercontent.com/ecs-hmanabe/SqlServerTest/master/SqlServerTest/Class_SQLSERVER.vb)

## Class_SQLSERVER.vbをプロジェクトに取り込む
既存の項目　追加　する

![image34](https://raw.githubusercontent.com/ecs-hmanabe/SqlServerTest/master/Wiki/image34.png)

![image35](https://raw.githubusercontent.com/ecs-hmanabe/SqlServerTest/master/Wiki/image35.png)

![image36](https://raw.githubusercontent.com/ecs-hmanabe/SqlServerTest/master/Wiki/image36.png)

エラーがなければOK
![image37](https://raw.githubusercontent.com/ecs-hmanabe/SqlServerTest/master/Wiki/image37.png)

## Class_SQLSERVER.vbを編集
接続情報の箇所を書き換える必要があります。

        Dim ServerName As String = "DESKTOP-RV74K59" 'サーバー名(またはIPアドレス)
        Dim DatabaseName As String = "ecsTest" 'データベース

![image47](https://raw.githubusercontent.com/ecs-hmanabe/SqlServerTest/master/Wiki/image47.png)


## ボタンのコード

![image38](https://raw.githubusercontent.com/ecs-hmanabe/SqlServerTest/master/Wiki/image38.png)

        Dim sqlcon = New Class_SQLSERVER()
        Dim SQL As String = "SELECT * FROM Students;"
        sqlcon.ExecuteWithoutTransaction(SQL)
        Dim dt As DataTable = sqlcon.DataTable

        DataGridView1.DataSource = dt
        
## 動作

SQLSERVER no Studentsテーブルの内容が表示されればOK
![image39](https://raw.githubusercontent.com/ecs-hmanabe/SqlServerTest/master/Wiki/image39.png)
