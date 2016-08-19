# iphostコマンドとは
「IP To Host」という名前が付けられている。  
Dynmap等で表示される、IPアドレスについてホスト名とおおよその場所を特定できるように処理するコマンド。

## 使用方法
`/iphost <IP>`
<IP>に検索したいipアドレスを指定。

## 実行結果
ホスト名とおおよその場所が表示されます。

## 権限
|Player(Limited)|Player(Default)|Player(Regular)|Player(Admin)|Command Block|Console|RCon|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|×|×|○|○|○|○|○|


## 対応するソースコードファイル
[Command/Ip_To_Host.java](https://github.com/book000/MyMaid/blob/master/src/main/java/xyz/jaoafa/mymaid/Command/Ip_To_Host.java)