
# コントロールを配置し、プログラムを書いてみる。
## ツールボックスで textbox を見つけ、フォームに配置

![image7](https://raw.githubusercontent.com/ecs-hmanabe/SqlServerTest/master/Wiki/image7.png)

![image8](https://raw.githubusercontent.com/ecs-hmanabe/SqlServerTest/master/Wiki/image8.png)

## ツールボックスで Button を見つけ、フォームに配置

![image9](https://raw.githubusercontent.com/ecs-hmanabe/SqlServerTest/master/Wiki/image9.png)


![image10](https://raw.githubusercontent.com/ecs-hmanabe/SqlServerTest/master/Wiki/image10.png)

## ボタンをダブルクリックし、コード画面を表示
![image11](https://raw.githubusercontent.com/ecs-hmanabe/SqlServerTest/master/Wiki/image11.png)


![image12](https://raw.githubusercontent.com/ecs-hmanabe/SqlServerTest/master/Wiki/image12.png)


## ボタンのコードを書く
>* 要件：Button1をクリックした時、 helloworld と書かれたメッセージボックスを表示したい。

こんなかんじでググってみると大体わかります。

![image13](https://raw.githubusercontent.com/ecs-hmanabe/SqlServerTest/master/Wiki/image13.png)



とりあえずこれが出るようにしてみましょう。
![image14](https://raw.githubusercontent.com/ecs-hmanabe/SqlServerTest/master/Wiki/image14.png)

Button1_Clickのコードにコピペしました。

![image15](https://raw.githubusercontent.com/ecs-hmanabe/SqlServerTest/master/Wiki/image15.png)


思ったとおりの動作したとおもいます。

![image16](https://raw.githubusercontent.com/ecs-hmanabe/SqlServerTest/master/Wiki/image16.png)


メッセージが要件と異なりますし、アイコンも気に入らないし、エラーじゃないので変えます。

![image17](https://raw.githubusercontent.com/ecs-hmanabe/SqlServerTest/master/Wiki/image17.png)



バッチシ

![image18](https://raw.githubusercontent.com/ecs-hmanabe/SqlServerTest/master/Wiki/image18.png)



## テキストボックスの内容を表示したい。
>* 要件：Button1をクリックした時、 TextBox の内容をメッセージボックスに表示したい。

プロパティから、テキストボックスの名前を確認
![image19](https://raw.githubusercontent.com/ecs-hmanabe/SqlServerTest/master/Wiki/image19.png)

![image20](https://raw.githubusercontent.com/ecs-hmanabe/SqlServerTest/master/Wiki/image20.png)


TextBox1のテキストを表示するように改造しました。

![image21](https://raw.githubusercontent.com/ecs-hmanabe/SqlServerTest/master/Wiki/image21.png)


バッチシ

![image22](https://raw.githubusercontent.com/ecs-hmanabe/SqlServerTest/master/Wiki/image22.png)


## チェック処理を追加したい。
>* 要件：TextBox が空っぽのときはエラーを表示したい。

こんな感じで書いてみました。

![image23](https://raw.githubusercontent.com/ecs-hmanabe/SqlServerTest/master/Wiki/image23.png)


        'TextBox が空っぽのときはエラーを表示したい。
        If TextBox1.Text = "" Then
            'メッセージボックスを表示する
            MessageBox.Show("正しい値を入力してください。",
                "エラー",
                MessageBoxButtons.OK,
                MessageBoxIcon.Error)

            Exit Sub

        End If

        'メッセージボックスを表示する
        MessageBox.Show(TextBox1.Text,
                        "Message",
                        MessageBoxButtons.OK,
                        MessageBoxIcon.Asterisk)
