# 監控

自動化控制在職場上作用非常大，常用的套件有:nagios, zabbix, prometheus

被監控的機器不需要安裝客戶端，只需要透過外在測試和觀察，就可以監控

安裝客戶端虛擬機定時監控磁碟使用、CPU loading，有兩種客戶端和伺服器端的傳遞方式

* passive: 客戶端先存資料在本地端，server定時拿取資料
* active: 客戶端自動把資料給server

有時候會有proxy，很多機器先給proxy，然後server再去跟proxy要資料

當有事情發生了(CPU不足、磁碟過載...)，用自動化的方式傳送email或是Line到負責人那裏

申請密碼: [google application](https://accounts.google.com/signin/v2/challenge/pwd?TL=AG7eRGBC90AI0avzia3tk3BKNikl43pIRdQVlP-Wn17b8K4UNqG0NXT--mSG-CSc&cid=1&continue=https%3A%2F%2Fmyaccount.google.com%2Fapppasswords%3Fpli%3D1&flowName=GlifWebSignIn&ifkv=AQMjQ7Rb6G-SW9arLFVrVsozSYlLWL0mA7La0tPANx3AnR3SPT1o0KsTHKQ_fDElSi_bMeqQmFnVfw&rart=ANgoxcdxUvXg2fG67GbUbGGp5rBP4QL2tEtdWLC-P4Vp5YuaaFQFJtcivZ1phHGDrB_VoDqKtxEzTDyCBa6_FdgvtK-8EgDiSQ&sarp=1&scc=1&service=accountsettings&flowEntry=ServiceLogin)，選擇應用，然後點其他，打上隨便一個內容後按下生成就會拿到密碼

* 記得開啟信箱二次驗證

編輯/etc/mail.rc檔案，在文件最後加上

```
set smtp-use-starttls
set ssl-verify=ignore
set nss-config-dir=/etc/pki/nssdb/
set from=[your email]
set smtp=smtp://smtp.gmail.com:587
set smtp-auth-user=[your email]
set smtp-auth-password=[google application passwd]
set smtp-auth=login
```

測試
```
$ echo "hello world" | mail -v -s "Test1234" [你的信箱]
```

# Zabbix

使用zabbix做監控系統，需要三台虛擬機

* [Centos7系统安装Zabbix](https://cloud.tencent.com/developer/article/1943154)

安裝zabbix server和agent

```
$ sudo yum install mariadb-server mariadb -y
```

初始化mariadb數據庫並配置root密碼，除了設定root外，其他選項Disallow root和Remove test選n，其他都Enter跳過

```
$ mysql_secure_installation 
```

登入db

```
$ mysql -u root -p
$ create database zabbix_db character set utf8 collate utf8_bin;
$ create user zabbix@localhost identified by 'password';  # 設定密碼為password
$ grant all privileges on zabbix_db.* to zabbix@localhost;  # 讓zabbix使用zabbix_db全部權限
$ quit;
```

下載Zabbix

到 [zabbix官網](https://www.zabbix.com/)下載 [5.0LTS centos7的版本](https://www.zabbix.com/download?zabbix=5.0&os_distribution=centos&os_version=7&components=server_frontend_agent&db=mysql&ws=apache)