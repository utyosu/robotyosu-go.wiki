![](resources/robotyosu.png)

<a href="https://discord.com/api/oauth2/authorize?client_id=815139175837335582&permissions=8&scope=bot" alt="invite" target="_blank">
  <img alt="Invite Link" src="https://img.shields.io/badge/bot-%E4%BB%8A%E3%81%99%E3%81%90%E6%8B%9B%E5%BE%85!!-blue">
</a>

# ロボちょすBOT

募集状態を管理できるDiscordのBOTです。

遊ぶメンバーの募集、イベントの管理などに利用できます。

![](resources/overview.png)

# 導入方法

1. 以下のリンクより自分のDiscordサーバーにロボちょすを招待します。<br />
https://discord.com/api/oauth2/authorize?client_id=815139175837335582&permissions=8&scope=bot

1. 募集機能を使いたいテキストチャンネルで以下のコマンドを入力して下さい。
```
.rt enable
```

![](resources/rt_enable.png)

募集機能を無効化する場合は以下のコマンドを入力して下さい。
```
.rt disable
```

![](resources/rt_disable.png)

# 募集機能

## 募集

募集を開始するときは「募集内容@募集人数」と書いて下さい。

![](resources/open.png)

時間を含めると、時間指定で募集を開始できます。

![](resources/open_with_time.png)

日付を指定して募集することもできます。以下の形式で日付を募集に含めて下さい。

- `12月30日 12:00`

- `12/30 12:00`

- `2022年1月2日 12:00`

- `2022/01/02 12:00`

## 参加

募集に参加したいときは、募集の左側に表示されている番号に続けて「参加」と書いて下さい。

![](resources/join.png)

## 参加キャンセル

参加した募集から抜けたいときは、の左側に表示されている番号に続けて「キャンセル」と書いて下さい。

![](resources/cancel.png)

## 募集の終了

募集は人数が集まると、参加者に通知を行い自動で終了します。

![](resources/close_full.png)

ただし、時間指定募集のときは、集まっても募集は終了しません。

![](resources/reserve_full.png)

指定時間になったときに人数が集まっていると、参加者に通知を行い自動で終了します。

![](resources/close_reserved.png)

手動で募集を終了するときは、募集の左側に表示されている番号に続けて「しめ」と書いて下さい。

![](resources/close.png)

## 募集の再開

間違えて終了してしまった募集を再開するときは「復活」と書いて下さい。

![](resources/resume.png)

募集期限が過ぎてない最後の募集が再開されます。

任意の募集を再開することはできません。

# Q&A

## 不具合もしくは要望があります。

ロボちょすサポート用Discordサーバーでご報告お願いします。

https://discord.gg/G86a3WkrVn

## 複数のテキストチャンネルで募集機能を使えますか？

はい、利用できます。

チェンネル毎に募集状態を管理していますので、各テキストチャンネルでロボちょすを有効にすることで1つのサーバーで複数の募集状態を管理できます。

## Twitter連携機能はありますか？

あります。が、負荷が高いのと設定が大変なので一般開放していません。

## ロボちょすBOTを自分で実行したい！(セルフホスト)

ご自由にどうぞ！
