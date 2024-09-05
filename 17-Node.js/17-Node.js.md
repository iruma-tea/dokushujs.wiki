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

### 17.1.4 ES Modulesの有効化
ES Modulesの規格に沿ってコードを実行するには以下のいずれかの方法を使用する。     
- ファイルの拡張子を.mjsに変更する。
- package.jsoのtypeフィールドを変更する。
- オプションを指定してnodeコマンドを実行する。

#### ① ファイルの拡張子を.msjに変更する
ファイルの拡張子を.mjsにした場合、ES Modulesでモジュール管理が記述されていることを表す。

#### ② pakage.jsonのtypeフィールドを変更する
package.jsonにmoduleという値を設定すると、ES Modulesの規格に沿ってコードが実行される。
```JavaScript
// package.json
{
    "type": "module"
}
```

#### ③ オプションを指定してnodeコマンドを実行
「--input-type=module」をオプションとして付けてnodeコマンドを実行した場合、ES Modulesの企画に沿ってコードが実行される。
```JavaScript
node ./bin.js --input-type=module
```

## 17.2 パッケージ管理ソフト(npm)
Node.jsによる開発では、サードパーティ(他の開発者や開発コミュニティ)製のプログラムを使いながら開発するのが一般的です。    
**npm(Node Package Manager)**というパッケージ管理ソフトを使うと、それらのプログラムを**パッケージ**というパッケージ管理ソフトを使うと、    
それらのプログラムをパッケージという単位で追加・削除できる。

### 17.2.1 pakage.json
npmでは、package.jsonというファイルを使って、パッケージの状態を保持している。    

① パッケージの公開に関係するフィールド
|属性|説明|
|:---|:---|
|name|パッケージ名(リポジトリ名やフォルダ名などをつける)|
|auther|作者名<Email>(サイト名)|
|verson|バージョン名(1.20.1のような3つの数値で表す)|
|description|パッケージの説明|
|repository|リポジトリの情報|
|private|trueの場合は、公開のコマンドを流しても公開されない。|
|main|外部からパッケージを使うときのエントリーポイント(開始位置)を記述する。パッケージが読み込まれたときには、エントリーポイントに指定したファイルが実行され、エクスポートされた関数やクラスが使用可能な状態になる。|

② パッケージの実行に関連するフィールド
|属性|説明|
|:---|:---|
|type|ES Modules(module)または、CommonJS(commonjs)を指定する。省略した場合は、CommonJSの規格に沿ってコードが実行される。|
|scripts|パッケージで使うスクリプトを登録する|
|dependencies|コードの実行に必要なパッケージを記述する|
|devDependencies|開発時に必要なパッケージを記述する|
|optionalDependencies|任意で使用可能なパッケージを記述する。ここに追加されたパッケージが何らかの理由で動作しない場合でも、それ以外の機能は問題なく動作するように作成する|
|engines|実行時に要求されるNode.jsとnpmのバージョンを記述する|
|browserslist|ブラウザやNode.jsのサポートをどこまで行うか記述する|

### 17.2.2 npmコマンド
npmコマンドを使用したパッケージ操作の方法について記載。

```JavaScript
npm <コマンド><オプション>

<コマンド> : npmで実行したいコマンドを渡す。(init, installなど)
<オプション> : コマンドのオプションを、半角スペースを空けて記述する(任意)
```

### 17.2.3 パッケージの初期化
```JavaScript
npm init
```
パッケージの初期化を対話型で行う。コマンドを実行したディレクトリに対してpackage.jsonが作成される。     
オプション
|||
|:---|:---|
|-y|デフォルト値を設定したpackage.jsonを作成する。|

```JavaScript
npm init -y
```

### 17.2.4 パッケージの復元
```JavaScript
npm install
```

**package.jsonが配置されているディレクトリで実行する**ことによって、    
pacakge.jsonのdependencies、devDependencies、optionalDependenciesリストに記載されているパッケージを全てインストールする。    
**インストールされたパッケージは同階層に作成されるnode_modulesフォルダに格納される。**    

オプション
|||
|:---|:---|
|--production|dependenciesリスト、optionalDependenciesリストのパッケージのみインストールする。また、環境変数にNODE_ENVを指定し、その値が"production"が設定されている場合もの同様。|