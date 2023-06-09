# 監控

自動化控制在職場上作用非常大，常用的套件有:nagios, zabbix, prometheus

被監控的機器不需要安裝客戶端，只需要透過外在測試和觀察，就可以監控

安裝客戶端虛擬機定時監控磁碟使用、CPU loading，有兩種客戶端和伺服器端的傳遞方式

* passive: 客戶端先存資料在本地端，server定時拿取資料
* active: 客戶端自動把資料給server

有時候會有proxy，很多機器先給proxy，然後server再去跟proxy要資料

當有事情發生了(CPU不足、磁碟過載...)，用自動化的方式傳送email或是Line到負責人那裏

