# Zabbix
 
* [Zabbix LINE Notify 警報通知](https://dotblogs.com.tw/xerion30476/2019/08/28/153643)

登入Line: https://notify-bot.line.me/zh_TW/

登入帳號後，下拉選項，選取「個人頁面」→「發行權杖」→「透過1對1聊天接收LINE Notify的通知」

之後就會得到一組權杖「Token」，這組Token務必要記錄下來，出現後便不再顯示

* Zabbix Server端

設定Scritp

```
$ sudo vi /usr/lib/zabbix/alertscripts/line_notify.sh
```

line_notify.sh內容

```
#!/bin/bash
# LINE Notify Token - Media > "Send to".
TOKEN="hkRUvnDXxImW4XZwgv1gPxtxMbxtCDqsXrnbvdaqWN2"

# {ALERT.SUBJECT}
# subject="$1"

# {ALERT.MESSAGE}
message="$1"

curl https://notify-api.line.me/api/notify -H "Authorization: Bearer ${TOKEN}" -F "message=${message}"
```

設定權限


```
$ sudo chmod 755 /usr/lib/zabbix/alertscripts/line_notify.sh
$ sudo chown zabbix:zabbix /usr/lib/zabbix/alertscripts/line_notify.sh
```

測試 (需要把Line Notify邀請到群組裡面)

```
$ /usr/lib/zabbix/alertscripts/line_notify.sh "send from centos7"
```

設定Media types，裡面設定要傳送Line的對象和參數設定
設定一個參數{ALERT.MESSAGE}
```
Name：Line Notify
Type：Script
Script name：line_notify.sh
Script parameters：{ALERT.MESSAGE}
```

設定發生問題時，要做什麼事情，點進去剛剛設定好的Line_Notify

設定Line_Notify的message template


設定問題發生了由誰通知

user -> admin -> media

名稱隨便設定，這邊設定Line

```
Type：Line Notify
Send to ：Line
```
點完add後要按下update

新增action，設定動作Line Notify，警告大於warning才觸發動作

設定完成使用下面指令做測試
```
$ cat /dev/urandom | md5sum
``