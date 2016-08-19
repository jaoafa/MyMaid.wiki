# tntコマンドとは
「TNT Notice Changer」という名前が付けられている。  
TNTの爆発により管理部に通知が届くようにするかしないかを設定するコマンド

## 使用方法
`/tnt <now|true|false>`

## 実行結果
nowを指定した場合は現在の通知状態が、true/falseを指定した場合は指定したものに設定されます。

## 権限
|Player(Limited)|Player(Default)|Player(Regular)|Player(Admin)|Command Block|Console|RCon|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|×|×|×|○|○|○|○|

## 対応するソースコードファイル
[Command/TNTReload.java](https://github.com/book000/MyMaid/blob/master/src/main/java/xyz/jaoafa/mymaid/Command/TNTReload.java)