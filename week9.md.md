# DockerFile

創建Dockerfile檔案

```
$ vim Dockerfile
```

Dockerfile內容
```
FROM centos:centos7.9.2009
RUN yum -y install httpd  # 自動確認
EXPOSE 80  # 跑在 80 port
ADD index.html /var/www/html  # 把本地端的index.html到docker裡面的/var/www/html
```

建構

```
$ docker build -t [鏡像名稱]:httpd .  # .代表Dockerfile
```

執行並確認是否運行

```
$ docker run -d -p 8888:80 [鏡像名稱]:httpd /usr/sbin/apachectl -DFOREGROUND
$ docker ps  
```


# Docker-Compose

# Jumpserver