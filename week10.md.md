# Jumpserver

Permissions -> Asset permissions -> create
```
Name : MaryForCentos7-2
User : Mary
user group : Default
Asset : centos7-2        # 要打勾進行綁定
Nodes : Default
System user : user
```
![image](https://github.com/Vialbum/Linux3classnote/assets/81508614/aed64766-7944-4da5-ab07-a28b4063b956)

* 換成mary登入
Web Terminal -> centos7-2

![image](https://github.com/Vialbum/Linux3classnote/assets/81508614/ae4cc749-1753-4a8f-a0bb-5d7c501a87c3)

![image](https://github.com/Vialbum/Linux3classnote/assets/81508614/cd1ef658-74eb-4fd6-9991-6af8d7e80176)

即可從網頁進行登入

* 換成admin登入

view -> Audit 

![image](https://github.com/Vialbum/Linux3classnote/assets/81508614/d39343f2-91b1-4b12-9fb8-11cd1eef5d48)

Sessions audit -> Commands -> 要查看的Mary的Goto

![image](https://github.com/Vialbum/Linux3classnote/assets/81508614/bc092b83-e46d-46fb-b545-d703ac091900)

點選replay，即可查看Mary所做過的動作。

* 命令阻擋

Console -> Assets -> Command Filters -> create

```
Name : ForMary
User : Mary
Nodes : Default
Asset : centos7-2
System user : user
```

![image](https://github.com/Vialbum/Linux3classnote/assets/81508614/2b46e27c-099d-46d4-9819-5e7e420f9d01)


點選 ForMary -> update

![image](https://github.com/Vialbum/Linux3classnote/assets/81508614/7b84e83c-fcf4-4830-a22b-03c476d770b5)

設置完畢即可限制命令

