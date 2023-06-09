# WebDAV

安裝所需要的套件
```
$ yum install epel-release
```

檢測使否有支援dav，確認是否開啟
```
$ httpd -M | grep dav
```
![image](https://github.com/Vialbum/Linux3classnote/assets/81508614/410f3d85-a629-4ad2-be90-70bb0f5bbab1)


創建資料夾
```
$ mkdir /var/www/html/webdav
```

把擁有者和使用者權限切成apache
```
$ chown -R apache:apache /var/www/html
$ chmod -R 755 /var/www/html
```

新建並編輯webdav設定檔
```
$ vim /etc/httpd/conf.d/webdav.conf
```
webdav.conf
```
DavLockDB /var/www/html/DavLock  
<VirtualHost *:80>
    ServerAdmin webmaster@localhost
    DocumentRoot /var/www/html/webdav/
    ErrorLog /var/log/httpd/error.log
    CustomLog /var/log/httpd/access.log combined
    Alias /webdav /var/www/html/webdav
    <Directory /var/www/html/webdav>
        DAV On
        #AuthType Basic
        #AuthName "webdav"
        #AuthUserFile /etc/httpd/.htpasswd
        #Require valid-user
        </Directory>
</VirtualHost>
```

重啟服務
```
$ systemctl restart httpd
```

最後打開windows的網路磁碟機，連上linux的ip位置，就可以把linux當作網路硬碟使用。

# Sed

* [Linux sed 字串取代用法與範例](https://shengyu7697.github.io/linux-sed/)

Linux三劍客  awk/grep/sed

sed在寫腳本的時候經常使用
```
$ cat <<EOF >settings.conf  # 把下面的內容放到settings.conf，直到打EOF
> name: Alan
> age: 18
> EOF
```

利用sed生成文件
```
echo "generate a.conf"

cat <<EOF >a.conf
name: Alan
age: 18
EOF
```

執行文件
```
$ bash gen.sh
```

read -p "q" v : 可以在螢幕上顯示q，並把使用者輸入紀錄到v
```
read -p "what's your name" name
read -p "what's your age" age

cat <<EOF >temp.sh
echo "hi " $name
echo "your age is: " $age
EOF
```

`[Yy]* )`: 一開始開頭輸入Y或是y就可以繼續
`* )`: 等於 c 的default，輸入其他的就直接離開
```
read -p "Do you want to continue? (Y/y for Yes, any other key for No)" answer
    case $anwer in
        [Yy]* ) echo "Program continues..."; break;;
        * ) echo "Program exits."; exit;;
    esac
```

常常使用sed做取代的功能

s: substitute(取代)、g: globally(全部)

sed 's///g': 全部取代，如果不加g就是取代一個，中間不一定要使用/，也可以用其他符號，只要是三個就好了

```
$ cat setting.conf
name: Alan
age: 18
$ sed 's/Alan/Tom/' setting.conf  # 且顯示修改檔案內容，沒有改到原始檔案
$ sed -i 's/Alan/Tom/' setting.conf  # 修改原始檔案，且顯示修改檔案內容
```

# 正規表達式

* [正則表達式–語法-菜鳥教程](https://www.runoob.com/regexp/regexp-syntax.html)
* [Linux Regular Expression Tutorial: Grep Regex Example](https://www.guru99.com/linux-regular-expressions.html)

| 特殊符號 | 解釋 |
| -- | -- |
| . | 代表除了\n以外的任意的字元 |
| ^... | 匹配以...為開頭 |
| ...$ | 匹配以...為結尾 |
| * | 重複前面的字0次或任意次 |
| \ | 將下一个字符標記或下一個為特殊符號(例如空白) |
| [ ] | 代表匹配其中的任何一個字符 |
| ^$ | 代表空白行 |
| d | delet(刪除)，代表匹配到的就刪掉 |
| .* | 從第一個到最後 |
| & | 代表匹配到的所有內容 |

d: delet(刪除)
```
$ cat <<EOF >b.txt
> aa
> 
> 
> abb
> EOF
$ sed '/^$/d' b.txt
aa
abb
```

字串抓取
```
$ echo "1234abc" | grep ".*"   
1234abc

$ echo "1234abc" | grep "3.*"  
1234abc
```

特殊符號處裡，加上\
```
$ cat bb
abc d e123
aaa

$ sed 's#abc\ d#a\ bcd#' bb     # 使用#隔開，比較好區分
a bcd e123
aaa
```

去除空白，[ \t]代表匹派其中任何一個字，這邊匹配空白和tab
```
$ cat cc
  aa
aa
    bb
bb
	cc
cc
$ sed 's#^[ \t]*##' cc
aa
aa
bb
bb
cc
cc
$ sed '#^[ \t]*#d' cc
```

&: 代表匹配到的所有文字，.*代表所有文字
```
$ echo "1234" | sed 's/.*/(&)/'
(1234)

$ echo "1234" | sed 's/.*/#&/'  # 可以把shell內容加上註解
#1234
```