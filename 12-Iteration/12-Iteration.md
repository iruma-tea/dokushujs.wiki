# 12. 反復処理
ES6で追加された、for...of文の挙動に関わるイテレータ、ジェネレータを知ることで、    
より柔軟な繰り返し処理の記述方法を知る。    

## 12.1 イテレータ
イテレータを理解することで、for...of文などを使った反復処理を自由に定義できるようなる。   

### 12.1.1 イテレータの記法
**イテレータ** とは、for...of文などを使ったオブジェクト(Map、Set、または独自定義したオブジェクトなど)の     
**反復処理の挙動を定義するときに使うオブジェクト** です。

```JavaScript
const iterator = {
    next() {
        return {
            done: [true | false],
            value: 値
        }
    }
}

(※) [true | false]は、trueまたはfalseを設定するか、記述を省略できることを意味する。
```
イテレータには、次のような特徴がある。     
- イテレータ(オブジェクト)には、必ずnextメソッドが格納されている必要がある。
- nextメソッドの戻り値は、value、doneを保持するオブジェクトである必要がある。
- doneは、反復の終了をtrueまたはfalseでnextメソッドの実行元に知らせる。trueの場合、反復処理が終了したことを表す。
- valueには、反復ごとに取得した値を設定する。

#### ◆ 数値を返すイテレータ
```JavaScript
// イテレータを生成する関数
function genIterator(max) {
    let value = 0;

    return {
        next() {
            if (value < max) {
                return {
                    done: false,
                    value: value++
                }
            } else {
                return {
                    done: true
                }
            }
        }
    };
}

const iterator = getIterator(3);

console.log(iterator.next());
> {done:fale, value: 0}
console.log(iterator.next());
> {done:fale, value: 1}
console.log(iterator.next());
> {done:fale, value: 2}
console.log(iterator.next());
> { done: true }
```

#### ◆ 文字列を返すイテレータ

```JavaScript
function alphabetIterator(start = "a", end = "z") {
    if (start > end) {
        throw "開始文字は終了文字より前のアルファベットを選んでください。";
    }

    const ALPHABET_ARRAY = "abcdefghigklmnopqrstuvwxyz".split("");

    const startIndex = ALPHABET_ARRAY.indeOf(start);
    const endIndex = ALPHABET_ARRAY.indeOf(end);
    const targetAlphabet = ALPHABET_ARRAY.slice(startIndex, endIndex + 1);

    return {
        next() {
            const alphabet = targetAlphabet.shift();
            return {
                value: alphabet,
                done: alphabet ? false : true,
            }
        }
    }
}

const it = alphabetIterator("c", "e");
let nextValue = it.next();
while(!nextValue.done) {
    console.log(nextValue);
    nextValue = it.next();
}
> {done:false, value: "c"}
> {done:false, value: "d"}
> {done:false, value: "e"}
```

### 12.1.2 反復可能なオブジェクト
**反復可能なオブジェクト**とは、**イテレータを保持しているオブジェクトのこと**。    
Map、Set、Array、あるいはStringなどの一部のオブジェクトはイテレータを内部に保持している。    
そのため、for...of文などを使った反復処理に使用できる。   
一方、オブジェクトリテラル{ }によって生成されるオブジェクトは、イテレータを内部に保持しない。そのため、オブジェクト{ }をfor...of文で    
使用できない。反復不可のオブジェクトでも、イテレータを返す関数を特定のプロパティ(Symbol.iterator)に設定すれば、    
反復可能オブジェクトにすることが可能。    

### 12.1.3 オブジェクトにイテレータを設定する
反復可能なオブジェクトを作成するには、イテレータを返す関数をオブジェクトの**Symbol.iterator**プロパティに対して設定する。

```JavaScript
・オブジェクトに直接設定する場合
const iterableObject = {
    [Symbol.iterator]: function() {
        return イテレータ
    }
};

// ES6のメソッド省略記法
const iterableObjet = {
    [Symbol.iterator]() {
        return イテレータ
    }
};

・コンストラクタ関数に設定する場合(Arrayの場合)
Array.prototype[Symbol.iteraotr] = function() {
    return イテレータ
}

・クラスに設定する場合
class IterableClass {
    [Symbol.iterator]() {
        return イテレータ
    }
}
```

#### ◆ 反復オブジェクトの作成
```JavaScript
const iterableObject = {
    [Symbol.iterator]() {
        let value = 0;

        return {
            next() {
                if (value > 2) {
                    return { done: true };
                } else {
                    return {
                        done: false,
                        value: value++,
                    };
                }
            }
        }
    }
};

for (const value of iterableObject) {
    console.log(value);
}
> 0
> 1
> 2
```

#### ◆ コンストラクタにイテレータを設定
TBD(639/996)