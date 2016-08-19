# afkコマンドとは
「AFK」という名前が付けられている。  
AFK(Away From Keyboard)状態であることを他のプレイヤーに知らせる。

## 使用方法
`/afk`

## 実行結果
トグルでafkの有効化、無効化がされます。  
afk状態の場合、自分のまわりに擬似的な火がつきます。

## 機能としてのAFK
3分動かずにいると、強制的にAFK状態になります。
また、動く(頭を動かすことも含む)と自動的にAFK状態が解除されます。

## 権限
|Player(Limited)|Player(Default)|Player(Regular)|Player(Admin)|Command Block|Console|RCon|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|○|○|○|○|×|×|×|

## 対応するソースコードファイル
[Command/AFK.java](https://github.com/book000/MyMaid/blob/master/src/main/java/xyz/jaoafa/mymaid/Command/AFK.java)  
[EventHandler/OnPlayerMoveAFK.java](https://github.com/book000/MyMaid/blob/master/src/main/java/xyz/jaoafa/mymaid/EventHandler/OnPlayerMoveAFK.java)  
[MyMaid.java(318行目～355行目まで)](https://github.com/book000/MyMaid/blob/master/src/main/java/xyz/jaoafa/MyMaid/MyMaid.java#L355)