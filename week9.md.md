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
用於管理多個 Docker 容器的應用程序

* [CentOS 7 安裝 docker-compose](https://vocus.cc/article/5fbc6e73fd897800016cc9f6)

下載stable release的docker-compose binary

```
$ curl -L "https://github.com/docker/compose/releases/download/1.27.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
```

給予執行權限

```
$ chmod +x /usr/local/bin/docker-compose
```

測試安裝是否完成

```
$ docker-compose --version
```

建立 docker-compose.yml

```
$ vim docker-compose.yml
```
docker-compose.yml內容(注意縮排)

```
version: '3'
services:
  web: 
    image: "[鏡像名稱]:httpd"
    ports: 
      - "8899:80"
    command: "/usr/sbin/apachectl -DFOREGROUND"
```

執行、查看與關閉

```
$ docker-compose up -d  # -d: run in background
$ docker-compose ps  # 查看有沒有跑起來
$ docker-compose down  # 關閉所有docker-compose，一定要在有docker-compose.yml資料夾下執行
```


# Jumpserver

jumpServer可以幫忙紀錄所有事情，每個帳號分別做過的事和時間，可錄影，限制指令，讓使用者不能輸入危險的指令，可製作防火牆，只允許從 jumpserver 連入
* [安裝jumpServer](https://github.com/wojiushixiaobai/Dockerfile)