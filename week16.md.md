# Asinble playbook

收集主機的訊息

```
$ ansible server1 -m setup 
```

## 範例1 : Hello world

編輯hello.yml檔案

```
$ vim hello.yml
```

hello.yml內容

```
---  # 代表文件開始
- hosts: server1 # 應用在哪個主機，-後面記得要空白
  remote_user: root # 遠端使用哪個使用者操作 # 這個可寫可不寫

  tasks:
    - name: hello world # 工作名稱  # 不能使用tab，要用四個空白
      command: /usr/bin/wall hello world # 執行的指令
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
- hosts: server1
  remote_user: root
  tasks:
    - name: create new file  # 產生新檔案 (測試用)
      file: name=/tmp/newfile state=touch  # 使用file模組產生
    - name: create new user  # 產生使用者 (測試用)
      user: name=test2 system=yes shell=/sbin/nologin  # 生成系統使用者
    - name: install package # 安裝 httpd 套件
      yum: name=httpd
    - name: copy html # 將檔案複製到 app2 的指定資料夾
      copy: src=a.html dest=/var/www/html
    - name: start service # 啟動 httpd 服務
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
- hosts: server1
  remote_user: root
  tasks:
    - name: show date
      command: date
    - name: run a shell script  # 省略前方的 tasks
      shell: /usr/bin/somecommand || /bin/true  # 忽略錯誤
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
    - name: install package # 安裝 httpd 套件
      yum: name=httpd
    - name: copy html # 將檔案複製到 server1 的指定資料夾
      copy: src=/etc/httpd/conf/httpd.conf dest=/etc/httpd/conf
      notify: restart httpd # 完成這邊就要執行下面的內容
    # 省略 start service 的 task
  handlers: # 明確告訴電腦一定要執行這件事情
    - name: restart httpd # 名字必須要和notify一樣
      service: name=httpd state=started # new line
```

執行與查看

```
$ ansible-playbook -C test.yml
$ ansible servers -m shell -a "netstat -tunlp | grep httpd"
```

## 範例5 : parameter 透過 {{}} 包著

