# 11. コレクション
**コレクション** とは、値のまとまりで管理するオブジェクトの事です。   
JavaScriptで使えるコレクションは、ES5まではObjectとArrayのみでしたが、    
ES6からMap,Set,WeakMap,WeakSetが使えるようになった。

## 11.1 配列(Array)
**配列の場合は、値のみを格納** する。格納された値はそれぞれ、値に対応した   
**添え字(インデックス)** が0から順に振られる。    

### 11.1.1 配列の初期化   
配列は、リテラル表記または、Arrayを使って初期化できる。    

***◆配列の初期化(リテラル表記)***    
配列リテラル([])を記述することで、配列を初期化できる。    

```
[構文] リテラルを使った配列の初期化

const 配列 = [値1, 値2, 値3, ....];
```
(※) []は、配列のリテラルを定義するための記号です。省略可能を表す[]ではないので注意。

```
リテラルで配列を初期化する例

const fruits = ["banana", "orange", "grape"];
console.log(fruits);

```

***◆配列の初期化(new Array)***
new Arrayを記述して配列を初期化する。

```
[構文] Arrayを使用した配列の初期化
・引数が1つの場合：
const 配列 = new Array(配列の長さ);

・引数が2つ以上の場合：
const 配列 = new Array(値1, 値2,....);
```
```
new Arrayで配列を初期化する例

const emptyArray = new Array(3);
console.log(emptyArray);

const filledArray = new Array(1, 2, 3);
console.log(filledArray);
```

### 11.1.2 配列の基本操作
初期化した配列の操作方法について、生成した配列の特定の値を取得・変更したい場合は、添字を使う。   

```
配列の要素の取得・変更の例

const fruits = ["banana", "orange", "grape"];
console.log(fruits[0]);
> banana

fruits[1] = "apple";
console.log(fruits);
> ["banana", "apple", "grape"];

```
**配列の要素は、0番目から始める点に注意してください。**   
また、配列の長さ(個数)は、lengthプロパティから取得できる。

### 11.1.3 配列のメソッド
配列には、様々なメソッドが用意されている。メソッドを使うことで、宣言した後ででも、値の取得・変更・削除などを行うことができる。   

***◆ 配列に要素を追加***
push - 末尾に追加     
**push**メソッドは、配列の末尾に要素を追加します。
```
[構文] pushの記法
配列.push(追加したい要素1,[追加したい要素2,....])

const fruits = ["banana", "orange", "grape"];
fruits.push("apple");
consol.log(fruits);
> ["banana", "orange", "grape", "apple"]
```
unshit - 先頭に追加   
**unshit**メソッドは、配列の先頭に要素を追加する   

```
[構文] unshiftの記法
配列.unshift(追加したい要素1,[追加したい要素2,....])

const fruits = ["banana", "orange", "grape"];

fruits.unshift("lemon");
console.log(fruits);

> ["lemon", "banana", "orange", "grape"];
```

***◆ 配列から要素を削除***   
配列から要素を削除するときに使うメソッドです。

shift - 先頭を削除
**shift**メソッドは、配列の先頭の要素を削除する

```
[構文] shiftの記法
let 削除した要素 = 配列.shift();

(使用例)
const fruits = ["banana", "orange", "grape"];
let returnVal = fruits.shift();
console.log(fruits);
> ["orange", "banana"]
console.log(returnVal);
> "banana"
```

pop - 末尾を削除
**pop**メソッドは、配列の末尾の要素を削除します。    

```
[構文]popの記法
let 削除した要素 = 配列.pop();

(使用例)
const fruits = ["banana", "orange", "grape"];
let returnVal = fruits.pop();
> ["banana", "orange"]

console.log(returnVal);
> "grape"
```

splice - 要素の切り取り
**splice**メソッドは、開始位置から特定の長さ分の要素を切り取りする。

```
[構文] spliceの記法
let 切り取られた配列 = 元の配列.splice(開始位置, 長さ[,要素追加1,要素追加2,....]);

(要素の切り取りの例)
const fruits = ["banana", "orange", "grape"];
let deletedVal = fruits.splice(1, 2);
console.log(fruits)
> ["banana"]

console.log(deletedVal);
> ["orange", "grape"]

(要素の切り取った箇所に要素を追加)
const fruits = ["banana", "orange", "grape"];
fruits.splice(1, 1, "apple", "lemon");
```

***◆配列の結合・複製***    
配列の結合や複製(コピー)を行う場合には、concatメソッドを使う。また、特定の要素を複製したい場合にはsliceメソッド使う。    

concat - 配列の結合
以下のように、**concat**メソッドを使うと、別の配列を結合した新しい配列を作成する

```
[構文]concatの記法(配列の結合)
let 結合された配列 = 配列1.concat(配列2);

(使用例)
const fruits = ["banana", "orange", "grape"];
const newFruits = fruits.concat(["melon", "mango"]);
console.log(newFruits);
> ["banana", "orange", "grape", "melon", "mango"]

console.log(frutis);
> ["banana", "orange", "grape"]
```

```
[構文]concatの記法(配列の複製)
let 配列を複製した配列 = 配列.concat();

const fruits = ["banana", "orange", "grape"];
const newFruits = fruits.concat();
consle.log(newFruits);

> ["banana", "orange", "grape"]
```

slice - 特定の要素を抽出した新しい配列を作成
**slice**メソッドは、開始位置から終了位置の直前の要素までを抽出した新しい配列を返す。    
**spliceと違い、元の配列に対しては影響を及ぼしません。**
```
[構文]sliceの記法
let 切り取られた配列 = 元の配列.slice([開始位置,終了位置]);
const fruits = ["banana", "orange", "grape"];
const newFruits = fruits.slice(1, 2);
console.log(newFruits);
> ["orange"]

console.log(fruits);
> ["banana", "orange", "grape"]

const toEndFruits = frutis.slice(1);
console.log(toEndFruits);
> ["orange", "grape"]

const allFruits = fruits.slice();
console.log(allFruits);
> ["banana", "orange", "grape"]

```

***◆ 配列内の要素の存在チェック***    
indexOf - 最初に一致した添え字を返す。  
**indexOf** メソッドは、配列内で最初に一致した要素の添え字を返す。    
```
[構文] indexOfの記法
let 一致した添え字 = 配列.indexOf(存在確認したい値);

const fruits = ["banana", "orange", "grape"];
const found = fruits.indexOf("grape");
console.log(found);
> 2

const notFound = fruits.indexOf("watermelon");
console.log(notFound);
> -1
```

includes - 値が存在するか確認    
**includes** メソッドは、配列内の要素に値が存在するかを確認する。   
```
[構文] includesの記法
let 真偽値 = 配列.includes(存在確認したい値);

const fruits = ["banana", "orange", "grape"];
const found = fruits.includes("grape");
console.log(found);
> true

const notFound = fruits.includes("lemon");
> false
```

***◆その他のメソッド***   
join - 要素を結合した文字列を作成    
**join** メソッドは、配列の要素を結合して文字列を作成する。   

```
[構文] joinの記法
let 結合された文字列 = 配列.join([区切り文字]);

区切り文字: 要素を結合する際の区切り文字を設定する。省略したときはカンマ(,)で結合される。

(使用例)
const arry = ["Hello", "World"];
console.log(array.join(" "));
> Hello World
```

fill - 要素を特定の値で埋める    
**fill** メソッドは、配列の開始位置、終了位置で範囲指定した添え字の要素に対して、    
特定の値を設定する。開始位置、終了位置を省略した場合、すべての要素を指定した値で上書きする。    

```
[構文] fillの記法
配列.fill(各要素に設定したい値[,開始位置,終了位置]);

(使用例)
const arry = new Array(100);
arry.fill(0);
console.log(arry);
> [0,0,0,0,...]
```