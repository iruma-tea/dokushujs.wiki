# 10 組み込みオブジェクト
**組み込みオブジェクト(ビルトインオブジェクト)**とは、JavaScriptエンジンによって、   
あらかじめ提供されているオブジェクト群のこと。

## 10.1 Windowオブジェクト(window)
**Windowオブジェクト**は開発者がブラウザを操作するためのWeb APIが格納されている。    
Windowオブジェクトは、開発者が書いたコード実行される前にすでに **windowという識別子(オブジェクト名)** で   
使用可能な状態となっている。このwindowを通じてブラウザを操作する。

### 10.1.1 Windowオブジェクトのメソッド
***setIntervalを使った処理***    
setTimeoutは経過時間後に関数を実行するメソッド。setIntervalを使うと、指定した時間ごとに関数を実行できる。    
繰り返しの実行処理を終了するには、clearIntervalを使用する。
```
let count = 0;
const interValID = setInterval(() => {
    counter++;
    console.log(counter);

    if (counter === 3) {
        clearInterval(interValID);
        console.log("インターバル終了");
    }
}, 1000);
```
上記、コードは1秒毎に1インクリメントされた数値がコンソールに表示される。   
また、数値が3に達したときにはclearIntervalが実行されるため、繰り返し処理が終了する。