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

jumpServer可以幫忙紀錄所有事情，包含帳號密碼、每個帳號分別做過的事和時間，同時可錄影、限制指令，讓使用者不能輸入危險的指令，製作防火牆，只允許從 jumpserver 連入

* [安裝jumpServer](https://github.com/wojiushixiaobai/Dockerfile)

確認80port沒被占用

```
$ netstat -tunlp | grep 80
```

安裝jumpServer

```
$ git clone --depth=1 https://github.com/wojiushixiaobai/Dockerfile.git
$ cd Dockerfile
$ cp config_example.conf .env
$ docker-compose -f docker-compose-network.yml -f docker-compose-redis.yml -f docker-compose-mariadb.yml -f docker-compose-init-db.yml up -d
$ docker exec -i jms_core bash -c './jms upgrade_db'
$ docker-compose -f docker-compose-network.yml -f docker-compose-redis.yml -f docker-compose-mariadb.yml -f docker-compose.yml up -d
```

查看IP後在瀏覽器輸入自己IP，會自己轉入到jumpServer的登入頁面，預設的帳號和密碼都是admin

![image](https://github.com/Vialbum/Linux3classnote/assets/81508614/1c1ffe09-3b8a-4c45-9bfc-5025c2fc92d0)


jumpServer會有三種權限：

* Administrator(系統管理者) : 進行管理配置設定、稽核
* Audlit(稽核者) : 查看誰做了什麼事
* User(一般使用者)

創建新使用者

```
Name : Name              # 可以不用跟虛擬機上的名字一樣
Username : Username 
Email : [你的信箱]

Password : 123456      # 要6位數
MFA : Disable          # MFA : 多重認證
System roles : User
Is active : open
```

創建新資產

```
Hostname : centos7-2
IP(HOST) : [被管理的虛擬機IP]   # 需要被管理的虛擬機IP而非jumpserver所在的虛擬機IP
Platform : Linux             # 可管理不同作業系統，例如Windows、路由器、交換機等等 
Protocols : ssh 22埠         # 進行遠端登入的埠號
Node : Default               # 一般節點
```

系統用戶，注意使用者和帳號密碼必須要和連接的虛擬機一樣

```
Name : user
Protocol : SSH
Username : user
passward : user
```


關閉伺服器指令

```
docker-compose down
```