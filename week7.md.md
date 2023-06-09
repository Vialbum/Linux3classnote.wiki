# docker server

開啟docker

```
$ systemctl start docker
```

執行安裝好的有httpd image的docker

```
$ docker run -it 
```

測試本地的port是否被使用

```
netstat -tunlp | grep 8000
```

使用port binding讓docker和我們的host進行綁定，把docker裡面port 80的httpd綁到我們指定的port

```
docker run -d -p 8000:80 centos:web /usr/sbin/apachectl -DFOREGROUND
```

在瀏覽器連結本機IP以及 8000 port

![image](https://github.com/Vialbum/Linux3classnote/assets/81508614/4a227cd3-194c-47d7-b57d-81d2fadb0b5c)

將網頁內容放入容器中，進到容器裡面，然後進行編輯

```
$ docker exec -it [容器名稱] bash
```

進入容器中的/var/www/html，創建hi.htm 

```
$ cd /var/www/html
$ echo "hi 123" > hi.htm
```
便可在瀏覽器進入hi.htm

![image](https://github.com/Vialbum/Linux3classnote/assets/81508614/567b230a-3711-43fc-8361-dc97c97258a4)

## 負載均衡器(Load balancer)

* [RHEL / CentOS 用 HAProxy 實現網站平衡負載](https://www.ltsplus.com/linux/rhel-centos-load-balancer-haproxy)

安裝haproxy

```
$ yum install haproxy openssl-devel
```

到 /etc/haproxy/ 的資料夾內添加 haproxy.cfg

```
$ cd /etc/haproxy/
$ vim /etc/haproxy/haproxy.cfg
```
haproxy.cfg內容

```
defaults
  mode http
  timeout client 10s
  timeout connect 5s
  timeout server 10s
  timeout http-request 10s

frontend myfrontend
  bind 0.0.0.0:8080
  default_backend myservers

backend myservers
  balance roundrobin
  server server1 [你的IP]:[你的port]
  server server2 [你的IP]:[你的port]
  server server3 [你的IP]:[你的port]
  server server4 [你的IP]:[你的port]
  server server5 [你的IP]:[你的port]
```

啟動負載均衡器

```
$ systemctl start haproxy
```

查看是否有執行在port 8080

```
$ netstat -tunlp | grep 8080
```

## 雲端備份

到 [Docker Hub](https://hub.docker.com/) 註冊

打包鏡像檔案

```
$ docker save [鏡像名稱] > centos_web.tar
```

匯入鏡像檔案

```
$ docker load [鏡像名稱] < centos_web.tar
```

上傳鏡像

```
$ docker tag [鏡像名稱] [擁有者]/[docker名稱:tag]
$ docker login  # 登入docker
$ docker push [擁有者]/[鏡像名稱]  # 推鏡像
$ docker rmi [鏡像名稱]            # 刪除本地鏡像
$ docker pull [擁有者]/[鏡像名稱]  # 拉鏡像
```