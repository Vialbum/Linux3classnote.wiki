# zabbix

打開zabbix

```sh
$ sudo systemctl start mariadb
$ sudo systemctl start zabbix-agent
```

連上網路: https:[ip]zabbix


* Applications大項: CPU處裡、使用者處理時間、系統處理時間

* item是細項: 真正的數據

* trigger: 有問題出現時(use condition)，提醒使用者(use mail)


使用template讓我們可以擁有很多監控項，下面介紹自己手動配置監控item

* [配置監控項與觸發器（CPU使用率）](https://www.yuque.com/fenghuo-tbnd9/ffmkvs/pspogt)


手動查看監控項，每個監控項都有對應的key

Items -> Creat item

```
$ zabbix-get -s 192.168.42.133 -p 10050 -k system.cpu.util[,idle]
```

記得要在idle time之前把CPU裡面的idle time刪掉，不然會重複，update interval 是回報速度，太頻繁傳送Server會太忙，所以設定5s

```
Name：CPU_utilization_rate
key：system.cpu.util[,idle]
Type of information ：Numeric(flate)
Units：%
UpNumeric：5s
```
設定一下參數，CPU utilization rate -> Preprocessing
```
Name : JavaScript
Parameters : return 100 - value
```

添加trigger：Configuration -> Hosts -> 被監控主機的Triggers欄位 -> Create trigger

```
Name : CPU utilization rate > 5% in one minute
Severity : Warning
Expression : {Centos7-2:system.cpu.util[,idle].avg(1m)}>=5
```

* 客戶端操作

測試
```
$ cat /dev/urandom | md5sum
```

過一陣子，就可以從 monitor/dashboard裡面看到 cpu_uitilization_rate，waring的警告

## Email接收異常

* [編寫發郵件腳本](https://www.yuque.com/fenghuo-tbnd9/ffmkvs/mempmphi0ozeckdf#JqvfB)從2.4開始做即可

