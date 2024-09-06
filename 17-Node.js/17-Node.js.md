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

### 17.2.5 パッケージのインストール
パッケージを追加する。一般的には、パッケージ名で追加したいパッケージを指定する。    
追加されたパッケージは、package.json、dependenciesリストやdevDependenciesリスト、optionalDependenciesリストに自動的に追記される。
```JavaScript
npm install <パッケージ名>[@<バージョン>]
npm install <Gitホスト>:<Gitユーザー>/<リポジトリ名>
npm install <GitリポジトリURL>
npm install <.tar, .tar.gz, or .tgz 形式の圧縮ファイルへのパス、またはURL>    
npm install <ローカルのフォルダへのパス>
```

オプション    
|||
|:---|:---|
|-P または --save-prod|インストールされたパッケージは、dependenciesリストに追加される。オプションが指定されない場合も-Pと同じ挙動になる。npm 4.x以前のバージョンでは、=Sまたは--saveを使用|
|-S または --save|npm 4.x以前のバージョンで -P または --save-prodの代わりに使用|
|-D または --save-dev|インストールされたパッケージは、devDependenciesリストに追加される。|
|--no-save|インストールされたパッケージは、depdenciesリストやdevDependenciesリストに追加されない|
|-O または --save-optional|インストールされたパッケージは、optionalDepeneciesリストに追加される。<br/> optionalDependenciesリストには、PCによって実行可能な状態が異なるものを記述する。実行不可でも、パッケージの処理自体は動くように作成する必要がある。このオプションは、ほとんど利用機会がない。|
|-g または --global|グローバルモードでパッケージをインストールする。グローバルモードでインストールされたパッケージは、同階層(ローカル)のnode_modulesフォルダには追加されず、dependenciesやdevDependenciesにも記述されない。|

### 17.2.6 パッケージのアップデート
```JavaScript
npm update [<パッケージ名> <パッケージ名> ...]
```
オプション    
|||
|:---|:---|
|-g または --global|グローバルモードでインストールしたパッケージを最新に更新する。<br /> パッケージ名が省略された場合、グローバルモードのパッケージすべて最新に更新する|

### 17.2.7 パッケージのアンインストール
```JavaScript
npm uninstall [<パッケージ名> <パッケージ名> ...]
```
オプション    
|||
|:---|:---|
|--no-save|package.jsonからは記述を削除しない|
|-g または --global|グローバルモードでインストールしたパッケージを削除する|

### 17.2.8 パッケージの情報を取得する
```JavaScript
npm view <パッケージ名> [versions | dependencies | devDependencies| ....]
```

オプション    
|||
|:---|:---|
|versions|バージョンの一覧を取得する|
|dependencies|依存パッケージを出力する|
|devDependeices|開発時に必要な依存パッケージを出力する|

### 17.2.9 パッケージのドキュメントを開く
```JavaScript
npm docs <パッケージ名>
```

オプション 
なし    

### 17.2.10 バージョン指定

#### パッケージのバージョン表記について
x.y.z 
x: メジャーバージョン
y: マイナーバージョン
z: パッチバージョン

バージョンの繰り上がりが意味するもの
|操作|例|説明|
|:---|:---|:---|
|パッチバージョンの繰り上げ|1.0.0 → 1.0.1|バグの修正が行われたときに繰り上がる。このとき、機能の後方互換は担保される。|
|マイナーバージョンの繰り上げ|1.0.1 → 1.1.0|新しい機能が追加されたときに繰り上がる。一般的には後方互換も担保される。<br/> マイナーバージョンを繰り上げるときにはｍ、パッチバージョンは0にリセットされる。|
|メジャーバージョンの繰り上げ|1.1.0 → 2.0.0|パッケージに大幅な機能変更が行われたときに繰り上がる。一般的には機能の後方互換が担保される保証がないため、コードの修正が必要になる場合がある。<br /> また、メジャーバージョンが繰り上がるときには、マイナーバージョン、パッチバージョンは0にリセットされる。|


#### ◇ キャレット(^)
最新のマイナーバージョンまで、更新可能な範囲を指定する。

#### ◇ チルダ(~)
最新のパッチバージョンまで、更新可能な範囲として指定する。