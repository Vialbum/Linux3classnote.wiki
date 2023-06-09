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





