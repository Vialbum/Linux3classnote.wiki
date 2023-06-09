# docker

docker最主要的技術有兩個: 隔離和Cgroup

傳統虛擬化(virtual box、vmware、KVM...)的技術和容器(docker)的技術比對，VM的Hypervisor很吃資源，因為這個是在模擬硬體，但安全性會比較高

![image](https://github.com/Vialbum/Linux3classnote/assets/81508614/18adeb6a-8fa7-4bc1-96d0-8ad07da8a626)

可以在虛擬機裡較輕量化的在架設虛擬機，也可以很簡單的移除，亦可以切割成很多空間。

一定要讓他持續做一件事情，若是沒有做，就會結束。

## 繼續操作前請注意虛擬機架設時最大容量限制

* [docker安裝](https://docs.docker.com/engine/install/centos/)

卸載舊版本

```
$ sudo yum remove docker \
                  docker-client \
                  docker-client-latest \
                  docker-common \
                  docker-latest \
                  docker-latest-logrotate \
                  docker-logrotate \
                  docker-engine
```

設置儲存庫

```
$ sudo yum install -y yum-utils
$ sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
```

安裝docker

```
$ sudo yum install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

確認安裝成功，此命令測試會打印一條確認消息並退出。

```
$ sudo systemctl start docker # 啟動docker
$ sudo docker run hello-world # 執行hello world (docker)內建
```

* 操作指令

查看系統中有沒有任何的鏡像檔案

```
$ docker images
```

抓取 docker 鏡像檔
```
docker pull centos:centos7.9.2009
```

運行docker

```
$ docker run centos:centos7.9.2009 echo "hello"
```

查看docker process

```
$ docker ps     # 查看目前執行的行程(查看容器狀態)
$ docker ps -a  # 查看有執行過的行程
```

docker刪除容器或鏡像或是行程

```
$ docker rm [name]
$ docker rm [ID]  # ID 可以只打前面幾個字就好
```

產生新的鏡像

```
docker commit b1 busybox:0.1  # 把目前b1的container產生新鏡像，名稱為busybox:0.1
```

確認容器狀態

```
docker ps -a -q
```

刪除容器

```
docker rm `docker ps -a -q` #加上-f會連正在運行的容器一起刪除
```


