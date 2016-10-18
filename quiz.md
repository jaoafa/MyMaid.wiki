# quizコマンドとは
「Quiz」という名前が付けられている。  
クイズの出題、回答、解答を表示するために使用する。

## 使用方法
`/quiz <Question> <Answer...>`: クイズを作成します。  
`/quiz <QuestionID> <AnswerID>`: クイズの解答を発表します。  
`/quiz <QuestionID> <AnswerID>`: クイズに答えます。  

## 実行結果
それぞれに対応した処理が行われ、クイズが開始、参加、終了されます。

## 権限
|Player(Limited)|Player(Default)|Player(Regular)|Player(Admin)|Command Block|Console|RCon|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|×|○|○|○|○|○|○|

## 対応するソースコードファイル
[Command/Quiz.java](https://github.com/book000/MyMaid/blob/master/src/main/java/xyz/jaoafa/mymaid/Command/Where.java)  