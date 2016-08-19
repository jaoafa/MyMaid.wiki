# dtコマンドとは
「Dynmap Teleporter」という名前がつけられている。  
名前のとおり、Dynmapのマーカーにテレポートできる。

## 使用方法
自分がテレポートする場合: `/dt <MarkerName>`  
他人がテレポートする場合: `/dt [Player] <MarkerName>`

### オートコンプリートの使用について
このコマンドにはTabによるオートコンプリート機能が搭載されています。  
`/dt `と打ったあとにキーボードの「Tab」キーを押すことで、プレイヤーIDが、もういちどスペースを開けて(例:`/dt mine_book000 `)、「Tab」キーを押すことでマーカー名がオートコンプリートされます。

## 実行結果
`/dt tomachi_city`とコマンドを実行した場合は、Dynmapマーカー「tomachi_city」にテレポートします。

## 権限
|Player(Limited)|Player(Default)|Player(Regular)|Player(Admin)|Command Block|Console|RCon|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|○|○|○|○|○(※)|○(※)|○(※)|
※: 引数1つでの使用(例:`/dt tomachi_city`)は出来ませんが、引数2つでの使用(例:`/dt mine_book000 tomachi_city`)は可能です。

## 対応するソースコードファイル
[Command/Dynmap_Teleporter.java](https://github.com/book000/MyMaid/blob/master/src/main/java/xyz/jaoafa/mymaid/Command/Dynmap_Teleporter.java)