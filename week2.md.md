# https連線

[教學網站](https://www.snel.com/support/install-lets-encrypt-centos-7/)

安裝套件
```
$ sudo yum install epel-release mod_ssl certbot
$ sudo yum install python-certbot-apache
```

申請IPV6的憑證
```
$ sudo certbot certonly --webroot -w /var/www/html -d nubletz.dynv6.net --email youremail@email.com --agree-tos
```

更換憑證並重啟網頁伺服器(httpd)
```
$ gedit /etc/httpd/conf.d/ssl.conf
$SSLCertificateFile /etc/letsencrypt/live/[你的網址]/cert.pem
$SSLCertificateKeyFile /etc/letsencrypt/live/[你的網址]/privkey.pem
$SSLCACertificateFile /etc/letsencrypt/live/[你的網址]/fullchain.pem
$ systemctl restart httpd
```

便可開始以https進行安全連線(網址旁會多個鎖定符號)

