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








