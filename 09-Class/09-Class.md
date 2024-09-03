# 9. クラス
**クラス**の記法は、コードを整理したり、同じ構造のオブジェクトを複数作成したりするときに使われる。    
ES5までのJavaScriptでは、クラスの記法は存在しないかった。しかし、ES2015(ES6)でクラスが追加されたことにより、    
JavaScript開発でも徐々にクラスの記法が浸透してきている。また、ES2022では、クラスの使用が拡張されており、さらに    
便利に記述できるようになっている。

## 9.1 クラスの基礎

### 9.1.1 クラスとオブジェクト
**クラス**とは、オブジェクトを作成するためのひな形のようなものです。　　　
クラスにはオブジェクトに設定したいプロパティやメソッドを定義でき、それをもとにオブジェクトを簡単に作成できる。
また、オブジェクトの作成時に実行される処理(**コンストラクタ**)を実装することで、プロパティに設定される値などを
オブジェクトごとに変更できる。これにより、ひな形のクラスを1つ作成するだけで、同じような構造の複数のオブジェクトを簡単に作成できる。

```JavaScript
// ユーザーを作成するクラスの定義
class User {
    constructor(username, password) {
        this.username = username;
        this.password = password;
    }

    login() {
        console.log(`ログイン[${this.username}/${this.password}]`);
    }
}

const taro = new User("独習太郎", "taro-pwd");  // オブジェクトの生成：独習太郎
const hanako = new User("独習花子", "hanako-pwd"); // オブジェクトの生成：独習花子
```

### 9.1.2 クラスの定義
クラスの定義方法は次のようにする   

```JavaScript
[構文]クラスの記法
class クラス名 {
    constructor([引数,....]) {
        this.プロパティ = 値;
    }

    メソッド([引数,.....]) {

    }
}
```
**コンストラクタ(constructor)**を記述する。コンストラクタは、オブジェクトの生成が行われる時に実行される関数(メソッド)です。   

### 9.1.3 インスタンス化
クラスからオブジェクトを生成する処理を**インスタンス化**と呼びます。また、インスタンス化によって生成されるオブジェクトは、**インスタンス**と呼びます。   
インスタンス化によってインスタンスを作成するには、**new 演算子**を使う。

```JavaScript
[構文] インスタンス化によってオブジェクトを生成する
引数あり：
const オブジェクト = new クラス名([引数1, 引数2,...]);

引数なし:
const オブジェクト = new クラス名;
```

### 9.1.4 メソッド定義
クラスで定義したメソッドはインスタンスから実行できる。

```JavaScript
class TestCls {
    method(arg) {
        console.log(`引数:[${arg}]でメソッドを実行`);
    }
}

const test = new TestCls;
test.method("テスト");

> 引数[テスト]でメソッドを実行
```

## 9.2 クラスに関わるその他の実装
1. 静的メソッドと静的プロパティ
2. ゲッターとセッター
3. クラスの継承
4. 生成元クラスの確認
5. hasOwnPropertyメソッドとin演算子

### 9.2.1 静的メソッドと静的プロパティ
インスタンス化が不要で、そのままクラスから利用できる**静的プロパティ、静的メソッド**。
静的プロパティは**スタティックプロパティ**、静的メソッドは**スタティックメソッド**と呼ぶ。

```JavaScript
[構文]静的メソッド、静的プロパティの定義方法

class クラス名 {
    static プロパティ名 = 値;
    static メソッド名() {...}
}
```
```JavaScript
[構文]静的メソッド、静的プロパティの利用方法
クラス名.プロパティ名;
クラス名.メソッド名();
```
```JavaScript
(使用例)
class Human {
    static TYPE = "普通の人";

    static staticMove() {
        console.log(Human.TYPE + "は歩いて移動します。");
    }

    constructor(name) {
        this.name = name;
    }

    move() {
        console.log(this.name + "は歩いて移動します。");
    }
}

const taro = new Human("太郎");
Human.staticMove();
> 普通の人は歩いて移動します。

console.log(Human.TYPE);
> 普通の人

taro.move();
> 太郎は歩いて移動します。
```

### 9.2.2 静的メソッドとインスタンスメソッド
1. 静的メソッドから他の静的メソッドや静的メソッドは、クラス名を使って参照できる。
2. 静的メソッドからインスタンスのメソッドやプロパティは、**参照できません。**
3. インスタンスメソッドから他の静的メソッドや静的プロパティは、クラス名または、this.constructorを使って参照できる。
4. インスタンスメソッドから他のインスタンスのメソッドやプロパティは、thisを通して参照できる。

### 9.2.3 ゲッターとセッター
クラスを記述していると、プロパティの値を取得・変更するときに特定の処理もあわせて実行したい場合がある。   
その時に使うのが、**ゲッター(ゲッターメソッド)、セッター(セッターメソッド)**です。

```JavaScript
[構文] ゲッターとセッターの定義方法
class クラス名 {
    get ゲットプロパティ() {
        return ゲットプロパティを参照した際に取得される値;
    }

    set セットプロパティ(設定された値) {
        プロパティに値を設定するときに実行したい処理;
    }
}
```
```JavaScript
[構文] ゲッターとセッターの使用方法
const obj = new クラス名
console.log(obj.ゲットプロパティ);
obj.セットプロパティ = 値;
```
```JavaScript
[使用例]
class Person {
    constructor(firstname, lastname) {
        this.firstname = firstname;
        this.lastname = lastname;
    }

    get fullname() {
        return this.lastname + this.firstname;
    }

    set age( value ) {
        this._age = Number(value);
    }

    get age() {
        return this._age;
    }
}

const taro = new Person("太郎", "独習");

console.log(taro.fullname());
> 独習太郎

taro.age = "18";

console.log(typeof taro.age);
> number

console.log(taro);
> {firstname: "太郎", lastname: "独習", _age: 18}
```

### 9.2.4 クラスの継承
**クラスの継承**とは、既存のクラスを継承する(引き継ぐ)ことで、**既存のクラスの機能を利用して、少し機能の異なるクラスを新たに生成する記法**です。   
これにより、既存のクラスのコードを再利用でき、冗長な記述を減らすことができる。   
```JavaScript
class Parent {
    constructor(value) {
        this.parentProp = value;
    }

    parentMethod() {
        console.log("親クラスのメソッド");
    }
}

class Child extends Parent {
    constructor(parentProp, childProp) {
        super(parentProp);
        this.childProp = childProp;
    }

    childMethod() {
        console.log(`子から親にアクセス[${this.parentProp}]`);
    }
}

const childObject = new Child("親", "子");
console.log(childObject);
> {parentProp: "親", childProp: "子"}

childObject.parentMethod();
> 親クラスのメソッド

childObject.childMethod();
> 子から親にアクセス[親]
```
1. extends でクラスの継承   
2. superキーワードで親クラスのコンストラクタを実行

### 9.2.5 生成元クラスの確認
インスタンスの生成元クラスの確認するには、**instanceof**演算子を使う。   

```JavaScript
[構文] instanceofの記法
let result = インスタンス instanceof クラス名;
```
インスタンスの生成元クラス名がinstanceofの右オペランドのクラス名と一致する場合にはtrueが返り、一致しない場合にはfalseが返ります。   
**このクラス名の比較対象には、継承元のクラスも含まれる**
```JavaScript
class Parent { }
class Child extends Parent { }

const obj = new Child;
console.log(obj instanceof Child);
> true
console.log(obj instanceof Parent);
> true
```

### 9.2.6 hasOwnProperty メソッドとin演算子
**hasOwnProperty**は**自身のオブジェクトにプロパティが存在するか**を確認するメソッドですが、同じような機能を持つ**in演算子**もある。

```JavaScript
[構文] hasOwnPropertyの記法
let 真偽値 = オブジェクト.hashOwnProperty("プロパティ名");
```
```JavaScript
[構文] in 演算子の記法
let 真偽値 = "プロパティ名" in オブジェクト;
```

#### ◇hasOwnPropertyがtrueを返す条件   
hasOwnPropertyの結果がtrueになるのは、プロパティ名が自身のオブジェクトのプロパティとして存在する場合です。    
継承したクラスのプロパティも含まれる。ただし、メソッド名と一致してもtrueにはならないので注意。

#### ◇in演算子がtrueを返す条件
in演算子の結果がtrueになるのは、オブジェクトが保持するプロパティまたはメソッドと一致した場合です。    
継承したクラスのプロパティやメソッドも含まれる。

## 9.3 ES2022でのクラス記法
ES2022のバージョンから、クラスの機能が拡張されている。ブラウザによっては、まだ機能が実装されていない可能性があるため、    
実際の環境で使うためにはBableやwebpackといった、古いブラウザでも動くコードに変換してくれるソフトウェアが必要になる場合があります。    

### 9.3.1 コンストラクタの省略
ES6(ES2015)のクラス記法では、プロパティを設定する場合には、必ずコンストラクタ内で記述する必要がある。    
**ES2022のクラスの記法では、クラスのトップレベルでプロパティを宣言できるようになった。**   
これにより、プロパティに値を設定するだけであれば、コンストラクタを省略できる。    

```JavaScript
(ES2015の場合):
class ES2015 {
    constructor() {
        this.prop = 0;
    }
}

// ES2022のクラスで書いた場合
class ES2022 {
    prop = 0; // クラスのトップレベルでプロパティを設定可能
}
```

なお、コンストラクタの引数を受け取ってプロパティに設定したい場合は、    
ES2015のクラスと同様に、コンストラクタ内で初期値を設定する必要がある。    

```JavaScript
class ES2022 {
    prop1 = 0; // コンストラクタの引数を代入しない場合

    constructor(arg) {
        this.prop2 = arg; // コンストラクタの引数を代入する場合、constructor内で行う。
    }
}
```

### 9.3.2 プライベートなアクセス権の追加
ES2022のクラス記法では自クラス内からのみアクセス可能なプロパティやメソッドを定義できるようになった。    
**ES2022のクラスではパブリックとプライベートの2種類のアクセス権を使い分けることができる。**

#### ◆パブリックなプロパティやメソッド
**パブリック**は、クラスの外からでもプロパティやメソッドにアクセス可能な状態にする。   

#### ◆プライベートなプロパティやメソッド
**プライベート**は、自クラス内からのみアクセス可能な状態を表す。このプロパティやメソッドの定義方法が    
ES2022から追加された仕様。(**プライベートプロパティ、プライベートメソッド**と呼ぶ。)   
プライベートプロパティやプライベートメソッドを定義する場合には、先頭に **#** をつける。   

```JavaScript
class Counter {
    #count = 0; // プライベートプロパティ

    #print() { // プライベートメソッド
        console.log(this.count);
    }

    increment() { // パブリックメソッド
        this.#count++;
        this.#print(); // プライベートメソッドを実行
    }
}

const counter = new Counter();
counter.increment();

> 1
```

## 9.4 プロトタイプ
JavaScriptは**プロトタイプベース言語**と呼ばれ、言語仕様の根底には関数と密接に関わる**プロトタイプ(prototype)**と呼ばれる仕組みがある。   
**ES6から仕様追加されたクラスも、裏側で動いている仕組みはプロトタイプ**であるため、自分の思い通りにコードを動作させるには、   
プロトタイプの仕組みを理解する必要がある。    

### 9.4.1 コンストラクタ関数
ES5のバージョンまでは、JavaScriptのオブジェクトは**コンストラクタ関数**とnew演算子を使って生成していました。   
コンストラクタ関数とは、class内で使用するコンストラクタ(constructor)と同様の動きをする関数です。  
次のように定義する。    

```JavaScript
[構文] コンストラクタ関数の定義
function FunctionName([引数1, 引数2,....]) {
    this.プロパティ名 = 値;
}
```

・ コンストラクタ関数の関数名(FunctionName)には、一般的な関数と区別するためパスカルケースを使う。   
・ クラスのコンストラクタ内のthisと同様に、生成されるオブジェクトのインスタンスを参照する。また、インスタンス化を行うときも、   
クラスと同様にnew演算子を使用する。

### 9.4.2 プロトタイプとは?
JavaScript言語の中心的な仕様の1つであるプロトタイプ(prototype)について、次の4つの特徴がある。   

#### 特徴1 プロトタイプは関数オブジェクトに保持される特別なプロパティ
関数もオブジェクトの一種なので、関数にもプロパティを保持できる。   
**プロトタイプ(prototype)は、インスタンス化に関係する特別なプロパティとして関数オブジェクトに保持される。**
```JavaScript
function Test() {}
// 関数はオブジェクトの一種
Test.prop = "値"; // Test関数はオブジェクトなので、プロパティに値を設定できる
console.log(Test.prop);
> 値

// prototypeプロパティの存在確認
console.log("prototype" in Test);
> true // 関数を定義するとprototypeプロパティが自動的に設定される。

// prototypeにはオブジェクトが格納されている
console.log(typeof Test.prototype);
> object

```

#### 特徴2 prototypeオブジェクトには関数(メソッド)を格納する
prototypeオブジェクト(prototypeプロパティに設定されているオブジェクト)に登録された関数は、    
インスタンスから実行可能なメソッドになる。
```JavaScript
function Person(name) {
    this.name = name;
}

Person.prototype.hello = function() { // Personコンストラクタのprototypeオブジェクトのhelloプロパティに無名関数を登録
    console.log(`こんにちは、${this.name}`);
}

const taro = new Person("独習太郎");
taro.hello();
> こんにちは、独習太郎

const hanako = new Person("独習花子");
hanako.hello();
> こんにちは、独習花子
```

#### 特徴3 prototypeはインスタンス化の際に__proto__にコピーされる
new演算子によって、コンストラクタからインスタンスを作成するとき、コンストラクタ関数のprototypeプロパティに    
格納されているオブジェクトへの参照が、インスタンスの**__proto__**という特別なプロパティにコピーされる。    

```JavaScript
function Test() { }
Test.prototype.hello = function() { console.log("こんにちは") };
const instance = new Test;

console.log(instance.__proto__ === Test.prototype); // __proto__とprototypeは同じオブジェクト
> true

instance.__proto__.hello();
> こんにちは
```

#### 特徴4 __proto__は省略することが可能
__proto__は、記述を省略することができる。そのため、一般的にはインスタンスのメソッドを実行時には、__proto__は記述しません。    
```JavaScript
function Test() { }
Test.prototype.hello = function() { console.log("こんにちは") };
const instance = new Test;

console.log(instance.__proto__ === Test.prototype); // __proto__とprototypeは同じオブジェクト
> true

instance.hello();
> こんにちは

```   

### 9.4.3 クラス記法とプロトタイプ
クラス記法を使った場合でも、裏側で動作する仕組みはプロトタイプベース。    
そのため、クラスで定義したメソッドの場合も同様に、__proto__を通じてメソッドが実行される。    

```JavaScript
class Test {
    hello() {
        console.log("こんにちは");
    }
}

const instance = new Test;

Test.prototype.hello();
> こんにちは

instance.__proto__.hello();
> こんにちは

instance.hello();
> こんにちは

```
prototypeと__proto__は、同じオブジェクトへの参照を保持しているため、prototypeのメソッドに対して行った変更は、   
すべてのインスタンスに反映される。   

```JavaScript
class Test {
    hello() {
        console.log("こんにちは");
    }
}

const instance = new Test;

Test.prototype.hello = function() {
    console.log("Hello");
}

instance.hello();
> Hello
```

### 9.4.4 プロトタイプチェーン
プロトタイプが多階層になっているときの挙動を理解するポイントは、次の3つです。

① ほぼすべてのオブジェクトは__proto__という特殊なプロパティを保持する。(ただし例外的に保持しない場合もある)    
② オブジェクトのプロパティを参照するとき、オブジェクト内にプロパティが見つからなければ、暗黙的に__proto__オブジェクト内の   
プロパティやメソッドを探しに行く。(そのため、__proto__を省略して__proto__のプロパティやメソッドにアクセスできる)    
③ __proto__に一致するプロパティが見つからなかった場合は、さらに__proto__に一致するプロパティを探し行くことになる。   
そのため、次のコードのように__proto__が複数階層に連なっている状態の場合でも、obj.hello()と記述してメソッドを実行すれば、    
obj.__proto__.__proto__.hello()が実行されることになる。

```JavaScript
const obj = {
    __proto__: {
        __proto__: {
            hello() {
                console.log("こんにちは");
            }
        },
    },
};

obj.hello();

> こんにちは
```
JavaScriptエンジンはメソッドが見つかるまで、__proto__をどんどんさかのぼっていき、最初に見つかったメソッドを実行する。   
このように__proto__が連なっている状態を**プロトタイプチェーン**と呼ぶ
なお、上記、オブジェクトに対して直接__proto__に設定しているが、この方法は推奨されていない。プロトタイプチェーンを作成するには、    
クラスの継承を行うか、もしくはObject.createメソッドなどを使って、__proto__を含むオブジェクトを作成する。    

```JavaScript
[構文] Object.createの使用方法
const resObj = Object.create(protoObj)

resObj: Object.createの引数に指定したオブジェクト(protoObj)への参照を__proto__に格納した空のオブジェクトが作成される。
仮にprotoObjが{hello: function() {}}のようなオブジェクトの場合、Object.create(protoObj)を実行すると、resObjは次のようなオブジェクトを生成する
{
    __proto__: {hello: function() {}}
}

protoObj:__proto__の参照先として設定したいオブジェクトを渡す。
```

```JavaScript
(使用例)
const fruit1 = {
    apple: function() {
        console.log("リンゴ");
    },
};

const fruit2 = Object.create(fruit1);
fruit2.banana = function() {
    console.log("バナナ");
};

const fruit3 = Object.create(fruit2);
fruit3.melon = function() {
    console.log("メロン");
};

fruit3.apple();
> リンゴ
fruit3.banana();
> バナナ
fruit3.melon();
> メロン
```

### 9.4.5 プロトタイプの継承
他のオブジェクトを__proto__に設定することで、__proto__を通して他のオブジェクトの機能を利用できるオブジェクトを作成しました。   
このように、他のオブジェクトの機能を引き継ぐことを**継承**と呼び、他のコンストラクタのprototypeを継承することを**プロトタイプ継承**と呼ぶ。   

```JavaScript
// 親のコンストラクタを宣言
function Parent() { }

// 子のコンストラクタを宣言
function Child() { }

// 親のプロトタイプにメソッドを追加
Parent.prototype.parentMethod = function() {
    console.log("親のメソッド");
};

// 親のプロトタイプを継承
Child.prototype = Object.create(Parent.prototype);

// 子のプロトタイプにメソッドを追加
Child.prototype.childMethod = function() {
    console.log("このメソッド");
}

// インスタンス化
const childObj = new Child;
childObj.parentMethod();
> 親のメソッド
childObj.childMethod();
> 子のメソッド
```

### 9.4.6 hasOwnPropertyメソッドとin演算子の仕組み   
#### ◆ hasOwnPropertyメソッド
自身のオブジェクトのプロパティとして存在するかどうかを確認します。
#### ◆ in演算子
プロトタイプチェーンまで含めてプロパティが存在するかを確認します。
