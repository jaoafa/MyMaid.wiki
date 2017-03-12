# Var(変数)コマンドとは
MyMaidに2016/08/17に制作、公開された機能。

## 変数の定義
変数の接頭詞・接尾語は「$」(ドルマーク)とされており、使用する際には「$Var$」等のように使用する。  
変数は英数文字のみが許可されていて、記号は使用不可となっている。

## 変数への代入方法
コマンドで代入する。  
コマンドは`/var`を使用し、$hoge$変数にpiyoを代入するとしたらコマンドは`/var text hoge piyo`と実行する。
`text`では第二引数に変数名、第三引数にその変数に代入するテキストを設定する。  
変数に代入するテキストについては、JavaでStringとして認められるもののみとする。  

## varコマンドの他用途
現在、`/var`コマンドの第一引数には`text`の他に`plus`、`minus`、`block`、`list`が使用できる。  
しかし、`block`については未実装。  
### Plus(加算)
Plusは`/var plus <var1> <var2>`で使用できる。  
var1にvar2が加算され、var1に結果が代入される。
### Minus(減算)
Minusは`/var minus <var1> <var2>`で使用できる。  
var1からvar2が減算され、var1に結果が代入される。
### Block(コマンドブロックの結果代入)
未実装のため、ここに詳細は記述しない。
### List(定義変数表示)
定義されている変数の表示を行う。
コマンドは`/var list`

## varcmdコマンドについて
varcmdコマンドでは、var textコマンドで定義した変数を利用してコマンドを実行する。
コマンドは第一引数から記述し、定義された変数に限り置き換えがされる。  
例として、変数「hoge」に「piyo」を設定した上で、`/varcmd /say $hoge$`と実行すると、`/say piyo`と同等なコマンドとなる。

## 権限
|Command|Player(Limited)|Player(Default)|Player(Regular)|Player(Admin)|Command Block|Console|RCon|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|/var|○|○|○|○|○|○|○|
|/varcmd|○|○|○|○|○|○|○|