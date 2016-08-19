# chatコマンドとは
「Fake Chat」という名前が付けられている。  
通常の発言に時間が表示されるようになったことで`/tellraw`コマンドの使用ができにくくなったことから、コマンドで偽装できるように対応。

## 使用方法
`/chat <Player> <Text>`
<Player>には発言させたいプレイヤーのプレイヤーIDを、<Text>には発言させたい文章を入力。

## 実行結果
指定したように発言されます。

## 権限
|Player(Limited)|Player(Default)|Player(Regular)|Player(Admin)|Command Block|Console|RCon|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|×|×|○|○|○|○|○|


## 対応するソースコードファイル
[Command/Chat.java](https://github.com/book000/MyMaid/blob/master/src/main/java/xyz/jaoafa/mymaid/Command/Chat.java)