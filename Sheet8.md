# 画面遷移
## 新規画面の追加
画面遷移機能のまえに、遷移先である画面（Form2）を作りたいです。
![](20200522114625.png)

追加＞フォーム（Windowsフォーム）
![](20200522114656.png)
![](20200522114718.png)

フォームが追加されました。
![](20200522114855.png)

## 遷移ボタンの追加
ツールボックスより、ボタンを追加しました。
![](20200522114736.png)

## 遷移ボタンのイベント
![](20200522114840.png)
```vb
Private Sub Button3_Click(sender As Object, e As EventArgs) Handles Button3.Click
    Form2.ShowDialog()
End Sub
```

## 動作
![](20200522114910.png)
Form2が表示されました。
![](20200522114918.png)

Form2のButton1には終了ボタンの機能をつけています、以下を参考に実装してみてください<br />
[https://hironimo.com/prog/vbnet/formshow/](https://hironimo.com/prog/vbnet/formshow/)


