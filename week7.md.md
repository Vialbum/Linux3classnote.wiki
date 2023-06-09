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

