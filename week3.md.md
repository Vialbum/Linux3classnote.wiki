# WebDAV

安裝所需要的套件
```
$ yum install epel-release
```

檢測使否有支援dav，確認是否開啟
```
$ httpd -M | grep dav
```
![image](https://github.com/Vialbum/Linux3classnote/assets/81508614/410f3d85-a629-4ad2-be90-70bb0f5bbab1)


創建資料夾
```
$ mkdir /var/www/html/webdav
```

把擁有者和使用者權限切成apache
```
$ chown -R apache:apache /var/www/html
$ chmod -R 755 /var/www/html
```

新建並編輯webdav設定檔
```
$ vim /etc/httpd/conf.d/webdav.conf
```
webdav.conf
```
DavLockDB /var/www/html/DavLock  
<VirtualHost *:80>
    ServerAdmin webmaster@localhost
    DocumentRoot /var/www/html/webdav/
    ErrorLog /var/log/httpd/error.log
    CustomLog /var/log/httpd/access.log combined
    Alias /webdav /var/www/html/webdav
    <Directory /var/www/html/webdav>
        DAV On
        #AuthType Basic
        #AuthName "webdav"
        #AuthUserFile /etc/httpd/.htpasswd
        #Require valid-user
        </Directory>
</VirtualHost>
```

重啟服務
```
$ systemctl restart httpd
```

最後打開windows的網路磁碟機，連上linux的ip位置，就可以把linux當作網路硬碟使用。


