# 17. Node.js
**Node.js**は、PC上でJavaScriptコードを実行するための環境です。   
Node.jsの登場によって、サーバーやタスクランナー、ディスクトップアプリなどの    
様々な場面でJavaScriptを使えるようになった。   

## 17.1 Node.jsによるJavaScriptの実行
**Node.js**は、一言でいうと、ブラウザからJavaScriptを実行する機能(JavaScriptエンジン)を、    
抽出したものである。そのため、Node.js上で実行されるJavaScriptコードは、基本的にECMAScriptの仕様に沿って動作する。    

### 17.1.1 Node.jsの実行環境
Node.jsはPCやサーバーにインストールして使う。    
- Node.jsのダウンロードURL
  - [Node.js](https://nodejs.org/en/download)

### 17.1.2 Node.js上でJavaScriptを実行
- Node.jsでJavaScriptコードを実行するには、nodeコマンドを使う。

```JavaScript
・ Node.jsでJavaScriptを実行
node -e "console.log(1 + 2)"
```

- Node.jsでJavaScriptファイルを実行する
```JavaScript
(bin.js)
console.log("JSファイルを実行します。");

・Node.jsでJavaScriptを実行
node bin.js

> JSファイルを実行します。
```

### 17.1.3 Node.jsの基本的な記法
Node.jsは、ECMAScriptの仕様にそって、記述できる。    
そのため、変数宣言のconst、letや関数宣言、ジェネレータ関数やクラスなども使うことができる。    

```JavaScript
・ Node.jsはECMAScriptの仕様に沿って記述できる

const val = "ECMAScriptの仕様に沿って記述します。";

function fn() {
    console.log("関数を利用することができます。");
}

fn();

class NodeClass {
    constructor() {
        console.log("クラスも使用することができます。");
    }
}

new NodeClass;

Promise.resolve().then(() => {
    console.log("Promiseなども使用可能です。");
});


function* generator() {
    yield "ジェネレータも使えます。";
}

for (const str of generator()) {
    console.log(str);
}
```