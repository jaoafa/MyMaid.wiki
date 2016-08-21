# dedmsgコマンドとは
「Death Messager」という名前が付けられている。  
特定の場所で死んでしまったときに死亡メッセージを変更するために使用。

## 使用方法
WorldEditで場所を指定したあとに、以下のコマンドを使用します。  
`/dedmsg <Message>`  
`<Message>`中で「`%player%`」を使用することでプレイヤー名が使用できます。

## 実行結果
「設定しました。」と表示されれば成功です。

## 機能としてのDeath Messager
上記操作で指定した場所で死亡した場合、以下のようなメッセージになります。  
![Imgur](http://i.imgur.com/1HQIMjX.png)  
(実行コマンド:`/dedmsg %player%は何者かに圧力を掛けられ死んでしまった。`)

## 権限
|Player(Limited)|Player(Default)|Player(Regular)|Player(Admin)|Command Block|Console|RCon|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|×|×|○|○|×|×|×|

## 対応するソースコードファイル
[Command/DedMsg.java](https://github.com/book000/MyMaid/blob/master/src/main/java/xyz/jaoafa/mymaid/Command/DedMsg.java)  
[EventHandler/OnPlayerDeathEvent.java](https://github.com/book000/MyMaid/blob/master/src/main/java/xyz/jaoafa/mymaid/EventHandler/OnPlayerDeathEvent.java)