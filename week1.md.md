# IPV6

## 將網路換成手機網路

測試IPv6

* [測試網站](https://test-ipv6.com/index.html.zh_TW)。

![image](https://github.com/Vialbum/Linux3classnote/assets/81508614/2d867193-eea8-4b74-bb4b-dcc775ee22c6)


* linux設置(網路設置為橋接)

關閉防火牆
```
$ systemctl stop firewalld
$ setenforce 0
```

開啟伺服器()
```
(安裝)$ sudo yum install httpd
$ systemctl start httpd
```

在/var/www/html裡面創建webdav及hi.txt
```
$ cd /var/www/html
$ mkdir webdav
$ cd webdav
$ vi hi.txt
```

查看Linux端IPV6位址
```
$ ifconfig
```

回到windows連接IPv6打上 http://[IPV6位址]

到[dynv6網站](https://dynv6.com/zones)創辦帳號，可自訂名稱連線ipv6的網域，省去輸入一大串網址的麻煩