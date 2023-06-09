# Asinble playbook

* [ansible的YAML介紹](https://www.youtube.com/watch?v=9n6tVVa9se8&list=PLOfJyn_hHwP_ATbd7GkDobQUiA2i7jLhN&index=11)
* [ansible從入門到放棄-Masuri-51CTO博客](https://blog.51cto.com/11886307/2385720)
* [最新ansible教學視頻（21集） - YouTube](https://www.youtube.com/playlist?list=PLOfJyn_hHwP_ATbd7GkDobQUiA2i7jLhN)

收集主機的訊息

```
$ ansible servers -m setup 
```

## 範例1 : Hello world

編輯hello.yml檔案

```
$ vim hello.yml
```

hello.yml內容

```
---  # 代表文件開始
- hosts: servers 
  remote_user: root 

  tasks:
    - name: hello world 
      command: /usr/bin/wall hello world 
```

執行腳本

```
$ ansible-playbook -C hello.yml
```

## 範例2：自動產生網頁

創建a.html網頁

```
$ echo "Hi" > a.html
```

編輯test.yml檔案

```
$ vim test.yml
```

test.yml內容

```
---
- hosts: servers
  remote_user: root
  tasks:
    - name: create new file  
      file: name=/tmp/newfile state=touch  
    - name: create new user  
      user: name=test2 system=yes shell=/sbin/nologin  
    - name: install package 
      yum: name=httpd
    - name: copy html 
      copy: src=a.html dest=/var/www/html
    - name: start service 
      service: name=httpd state=started
```

執行腳本

```
$ ansible-playbook test.yml
```

## 範例3 : 忽略錯誤

* 當test.yml中的某個錯誤能夠忽略，可以在後方加入 || /bin/true，代表當前方的程式碼失敗時會執行它，不會讓整個腳本都不能執行

* 如將剛才的 test.yml 新增一個 task，執行一個不存在的腳本 /usr/bin/somecommand：，雖然這個腳本執行失敗，但失敗後他會改執行 /bin/true，因此最後不會顯示錯誤提示
```
---
- hosts: servers
  remote_user: root
  tasks:
    - name: show date
      command: date
    - name: run a shell script 
      shell: /usr/bin/somecommand || /bin/true  
    - name: show hostname
      command: hostname
```

## 範例4：Notify, handler

* 由於 ansible 不論執行一次或多次結果都相同，會導致儘管修改了 httpd 的 Port 後，Port 仍然留在 80
* 但可以透過 Notify 與 Handler 來解決

編輯 Client 端的 /etc/httpd/conf/httpd.conf
由 Listen 80 改為 Listen 8080

編輯 test.yml

```
---
- hosts: servers
  remote_user: root
  tasks:
  # 編輯 copy html 的 task
    - name: install package 
      yum: name=httpd
    - name: copy html 
      copy: src=/etc/httpd/conf/httpd.conf dest=/etc/httpd/conf
      notify: restart httpd 
    # 省略 start service 的 task
  handlers: 
    - name: restart httpd 
      service: name=httpd state=started # new line
```

執行與查看

```
$ ansible-playbook -C test.yml
$ ansible servers -m shell -a "netstat -tunlp | grep httpd"
```

## 範例5 : parameter 透過 {{}} 包著

編輯 test.yml 檔案

```
---
- hosts: servers
  remote_user: root
  tasks:
  - name: install new package
    yum: name={{ pkgname }}

  handlers:
    - name: restart httpd
      service: name=httpd state=started
```

帶入 Argument 有三種方法

* 優先順序：方法 1 > 2 > 3

### 方法1：在呼叫時才帶入 argument

-e：指定 argument

```
$ ansible-playbook -e pkgname=vsftpd test.yml
```

### 方法2：直接在 yml 檔案內加入 vars 區塊

```
---
- hosts: servers
  remote_user: root
  vars:
  - pkgname1: vsftpd
  - pkgname2: joe
  tasks:
  # 省略前方的 tasks
  - name: install new package
    yum: name={{ pkgname1 }}
  - name: install new package
    yum: name={{ pkgname2 }}

  handlers:
    - name: restart httpd
      service: name=httpd state=started
```

### 方法3：針對主機設置 argument
在 /etc/ansible/hosts 後面新增 argument

```
[app1]
192.168.56.102:2222 

[app2]
192.168.56.104

[myapp]
192.168.56.102:2222 pkgname=joe
192.168.56.104 pkgname=vsftpd
```