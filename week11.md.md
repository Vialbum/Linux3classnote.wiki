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

```
rpm -Uvh https://repo.zabbix.com/zabbix/5.0/rhel/7/x86_64/zabbix-release-5.0-1.el7.noarch.rpm
yum clean all
yum install zabbix-server-mysql zabbix-agent -y
yum install centos-release-scl -y
vim /etc/yum.repos.d/zabbix.repo
```

把 enable改成1

```
[zabbix-frontend]
...
enabled=1
...
```

安裝前端軟體

```
$ yum install zabbix-web-mysql-scl zabbix-apache-conf-scl -y
```

導入 Zabbix 數據，並輸入剛剛設定的密碼 "password"

```
$ zcat /usr/share/doc/zabbix-server-mysql*/create.sql.gz | mysql -uzabbix -p zabbix_db
```

修改帳密

```
$ vim /etc/zabbix/zabbix_server.conf
```

新增DBPassword和修改DBName

```
DBName=zabbix_db   
DBUser=zabbix       
DBPassword=password 
```

修改時區

```
$ vim /etc/opt/rh/rh-php72/php-fpm.d/zabbix.conf
php_value[date.timezone] = Asia/Taipei
```

重啟Zabbix
```
$ systemctl restart zabbix-server zabbix-agent httpd rh-php72-php-fpm
$ systemctl enable zabbix-server zabbix-agent httpd rh-php72-php-fpm
```

在瀏覽器輸入自己的ip + Zabbix

Zabbix 設定

```
Database type : MySQL
Database host : localhost
Database port : 0
Database name : zabbix_db
User : zabbix
Password : password
```

設置完成後即可重複下一步到結束

登入默認帳密

```
Username : Admin
Password : zabbix
```

* 客戶端(另外兩台)

* [在CentOS7上安裝和配置Zabbix](https://computingforgeeks.com/install-and-configure-zabbix-agent-on-centos/)

下載安裝

```
$ yum install https://repo.zabbix.com/zabbix/5.0/rhel/7/x86_64/zabbix-release-$ 5.0-1.el7.noarch.rpm -y
$ yum install vim zabbix-agent zabbix-sender -y
```

修改配置

```
$ vim /etc/zabbix/zabbix_agentd.conf

Server=[伺服器IP]
ServerActive=[伺服器IP]
Hostname=[主機名稱]
```

啟動

```
$ sudo systemctl start zabbix-agent
$ sudo systemctl enable zabbix-agent
$ sudo systemctl status zabbix-agent
```

查看是否運作

```
$ netstat -tunlp | grep zabbix
```

伺服器端設定要連線的客戶端
Configuration -> Hosts -> Create

![image](https://github.com/Vialbum/Linux3classnote/assets/81508614/3fbca4c5-1f78-4d46-b62d-3fea9068dcba)

設置

Host
```
Host name : CentOS 7-2   # 要被監控的虛擬機的名字

Groups : Linux servers
Interfaces : 
	Agent : 192.168.114.129       # 要被監控的虛擬機的IP
```

![image](https://github.com/Vialbum/Linux3classnote/assets/81508614/3fbda795-a69d-429e-bce8-7cdd29ee90cd)


Templates

```
Link new templates : Template OS Linux by Zabbix agent
```
![image](https://github.com/Vialbum/Linux3classnote/assets/81508614/ac66180b-66df-434d-a7a4-c1cd89a664fc)

設置完畢

![image](https://github.com/Vialbum/Linux3classnote/assets/81508614/c45d505e-4572-4ede-980e-6d816f634fe2)

重複操作到第三台虛擬機上

在server端上安裝手動測試client端的套件

```
$ yum install zabbix_get -y 
$ zabbix_get -s 192.168.153.128 -p 10050 -k "system.hostname"  # 詢問client hostname
```
