## 導入

1. 以下のリンクより自分のDiscordサーバーにロボちょすを招待します。  
https://discord.com/api/oauth2/authorize?client_id=815139175837335582&permissions=8&scope=bot

1. 募集機能を使いたいチャンネルで以下のコマンドを入力します。  
```
.rt enable
```

![](https://raw.githubusercontent.com/wiki/utyosu/robotyosu-go/images/rt_enable.png)

## 募集機能

### 募集

募集を開始するときは `募集内容@募集人数` と書いて下さい。

![](https://raw.githubusercontent.com/wiki/utyosu/robotyosu-go/images/open.png)

時間を含めると、時間指定で募集を開始できます。

![](https://raw.githubusercontent.com/wiki/utyosu/robotyosu-go/images/open_with_time.png)

### 参加

募集に参加したいときは、募集の左側に表示されている番号に続けて「参加」と書いて下さい。

![](https://raw.githubusercontent.com/wiki/utyosu/robotyosu-go/images/join.png)

### 参加キャンセル

参加した募集から抜けたいときは、の左側に表示されている番号に続けて「キャンセル」と書いて下さい。

![](https://raw.githubusercontent.com/wiki/utyosu/robotyosu-go/images/cancel.png)

### 募集の終了

募集は人数が集まると、参加者に通知を行い自動で終了します。

ただし、時間指定募集のときは、集まっても募集は終了しません。
指定時間になったときに人数が集まっていると、参加者に通知を行い自動で終了します。

手動で募集を終了するときは、募集の左側に表示されている番号に続けて「しめ」と書いて下さい。

![](https://raw.githubusercontent.com/wiki/utyosu/robotyosu-go/images/close.png)