# whereコマンドとは
「Where Name」という名前が付けられている。  
土地の名前、所有者を確認、設定するために使用する。

## 使用方法
`/where`: 現在の場所の名前と所有者を表示します。  
`/where add <LocName>`: WorldEditで選択した範囲xzと、y0から255に名前(LocName)と所有者(コマンド実行者)を設定します。  
`/where delete <LocName>`: 場所(LocName)を削除します。削除は所有者本人のみとします。  

## 実行結果
where単体の場合はその土地の名前、所有者が表示されます。  
「設定しました。」と表示されれば成功です。

## 機能としてのWhere Name
スコアボードを用いてあなたが居る土地の名前、所有者が表示されます。

## 権限
|Player(Limited)|Player(Default)|Player(Regular)|Player(Admin)|Command Block|Console|RCon|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|×|△(確認のみ)|○|○|×|×|×|

## 対応するソースコードファイル
[Command/Where.java](https://github.com/book000/MyMaid/blob/master/src/main/java/xyz/jaoafa/mymaid/Command/Where.java)  
[EventHandler/MoveLocationName.java](https://github.com/book000/MyMaid/blob/master/src/main/java/xyz/jaoafa/mymaid/EventHandler/MoveLocationName.java)