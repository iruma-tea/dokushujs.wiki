# 16. モジュール

## 16.1 モジュールとは
大規模なシステムを作るときには、意味のある機能のまとまりを**モジュール**という単位で作成する。    
これによって、モジュールを入れ替えたり、他のシステムを作成するときにもモジュールを使いまわすことができるようになる。

### 16.1.1 一般的なモジュール要件
一般的なモジュールは、以下の要件を満たす

#### ◇ 意味のある機能のまとまりである。
モジュールは、意味のあるコードのまとまりとして作成する。    
これにより、コードの可読性と保守性が上がる。

#### ◇ インタフェースが明確である。
モジュールを外部から使うためのインタフェースが明確に決まっていれば、開発者がインタフェースを正しく使うことで、    
そのモジュールの中身を知らなくても利用できる。

#### ◇ モジュールの追加・交換が比較的容易に行える。
モジュールをインタフェース経由でのみ使用できるようにすることで、モジュール同士の結び付きを弱め、    
モジュールの追加や交換を容易にできる。    
このように、機能同士の関係性が希薄であることを**疎結合**と呼ぶ。    
システム開発において機能同士の疎結合に保つことは、コードの可読性、保守性、再利用性を向上させるために極めて重要です。   
モジュールから特定の機能(関数やクラス)のみインタフェースとして露出(**エクスポート**)することで、他のモジュールから    
機能のみ読込(**インポート**)を行って使えるようにする。    

### 16.1.2 JavaScripにおけるモジュールシステム
現代のJavaScripで主に利用されるモジュールシステムには**ES Modules(ESM)** と **CommonJS(CJS)**がある。    
ES ModulesはES6で追加されたESMAScriptの仕様に基づくモジュール管理機能です。ES Modulesは、ブラウザとNode.jsのどちらでも使用できる。    
一方、**CommonJSは、Node.jsのみで使用可能**なモジュール管理機能。

### 16.1.3 ブラウザのES Modulesの有効化
ブラウザでES Moduleの機能を使うには、scriptタグに**type="module"**属性を付与する。

```JavaScript
[構文] ブラウザでES Modules機能を有効化する。
・ HTMLファイル内に記述するとき
<script type="module">
    /* ES Modulesが有効化されています。 */
<script>

・ JavaScriptファイルを読み込む場合
<script type="module" src="JavaScriptファイルまでのパス">
```

## 16.2 エクスポート
ES Modulesの**エクスポート(外部への機能の露出)**には、次の3つの方法がある。    
- 名前付きエクスポート
- デフォルトエクスポート
- モジュールの集約

### 16.2.1 名前付きエクスポート
**名前付きエクスポート**では、基本的に変数名や関数名がそのまま、外部から呼び出すときの識別子となる。    
名前の重複を避ける場合や外部から呼び出す時の識別子を変更したい場合には、asキーワードを使って別名を付けることもできる。   

```JavaScript
・ 名前付きエクスポートの記法

// 変数のエクスポート
export let variable = "変数宣言の前にexportキーワードを付けます";
export const constant = "定数もエクスポート可能です。";

// 複数の変数を一括でエクスポート
export let val1 = "値1", val2 = "値2";

// 関数、ジェネレータ、クラスのエクスポート
export function exportedFunction() { };
export function* exportedGenerator() { };
export class ExportedClass { }

// モジュール内で定義した変数、関数、クラスの一括エクスポート
let normalVarialbe = "モジュール内で宣言した変数";

function normalFunction() { }
class NormalClass { }

export { normalVariable, normalFunction, NormalClass };

// 別名を指定してエクスポート(as で別名を付ける)
export {
    normalVariable as publicVariable,
    normalFunction as publicFunction,
    NormalClass as PublicClass,
};

// 分割代入しながらエクスポート(オブジェクトから分割代入でエクスポート)
const normalObject = {
    normalVal: normalVariable,
    normalFn: normalFunction,
    NormalCls: NormalClass
}
export const { normalVal, normalFn, NormalCls } = normalObject;

```
このように、名前付きエクスポートでは、変数名や関数名がそのまま、外部からアクセスするときの識別子になる。    
識別子が重複するとエラーになるため注意してください。

### 16.2.2 デフォルトエクスポート
一方、モジュールには1つだけ**デフォルトエクスポート**が定義できる。    
**デフォルトエクスポートで露出した機能は、モジュールの利用者がインポートする際に任意の名前を付けることができる。**    
そのため、デフォルトエクスポートで露出する関数やクラス名は無視される。    
デフォルトエクスポートを使うには、export defaultを先頭につける。

```JavaScript
・ デフォルトエクスポートの記法

// 無名関数をデフォルトエクスポート
export default function() { }

// アロー関数をデフォルトエクスポート
export default () => { }

// 名前をつけても import の際には任意の名前で使うことが可能
export default function exportedFunction() { }

// クラスのエクスポート
export default class { }

// 名前を付けても import の際には任意の名前で使うことが可能
export default class ExportedClass { }

// defaultという名前を付けるとデフォルトエクスポートとしてエクスポートされる。
function normalFunction() { }
export { normalFunction as default };
```

### 16.2.3 モジュールの集約
コード量が大きくなってくると、1つの機能を複数ファイルに細分化して管理する。    
そのようなときに使うのが**モジュール集約**のためのエクスポートです。
例えば、sub.module.jsの機能をparent.module.jsというファイルにモジュール集約する場合には、    
次のように記述する。

```JavaScript
・ モジュール集約の記法
// デフォルトエクスポートを含むすべての機能をエクスポート
export * from "./sub.module.js";

// デフォルトエクスポートを含むすべての機能をsubObject オブジェクトのプロパティとしてエクスポート
export * as subObject from "./sub.module.js";

// 特定の機能だけエクスポート
export { subVariable, subFunction, SubClass } from "./sub.module.js";

// 別名をつけてエクスポート
export {
    subVariable as exportedVariable,
    subFunction as exportedFunction,
    SubClass as ExportedClass,
} from "./sub.module.js";

// デフォルトエクスポート
export { default } from "./sub.module.js";
```

## 16.3 インポート
エクスポート(export)を使って外部に露出した機能を使うには、まずインポートを行う。    
インポートの方法には、**静的インポート(Static Imports)**と**動的インポート(Dynamic Imports)**    
2種類の方法がある。    
**静的インポート**の場合には、コードを読み込んだ時点で、インポート先のモジュールはすでに決定される。   
一方、**動的インポート**の場合は、コードを実行する段階で初めて、どのモジュールを読み込むかが決定される。

### 16.3.1 静的インポート
JavaScriptで**インポート**と言った場合には、基本的に静的インポートのことを指す。    
**静的インポートでは、コードが読み込まれた時点でインポート先のモジュールのトップレベルのコードの実行まで行う。**

```JavaScript
・ インポート・静的インポート

// 名前つきエクスポートをインポート
import { exportedVariable, exportedFunction, ExportedClass } from "/path/to/module.js";

// 別名を付けてインポート
import { exportedName as importedName } from "/path/to/module.js";

// デフォルトエクスポートと名前付きエクスポートをオブジェクト(moduleObject)のプロパティとしてインポート
// デフォルトエクスポートはdefaultプロパティに格納される。
import * as moduleObject from "/path/to/module.js";

// デフォルトエクスポート(defaultExport)を読み込む
import defaultExport from "/path/to/module.js";

// デフォルトエクスポート(defaultExport)と名前付きエクスポート(namedExport1, namedExport2)をそれぞれインポート
import defaultExport, { namedExport1, namedExport2 } from "/paath/to/module.js";

// デフォルトエクスポート(defaultExport)と名前付きエクスポートをオブジェクト(moduleObject)のプロパティとしてそれぞれインポート
import defaultExport, * as moduleObject from "/path/to/module.js";

// インポートなしにモジュール(module.js)内のコードを一度だけ実行
import "/path/to/module.js";
```

### 16.3.2 動的インポート
**動的インポート**は、ES2020で追加された比較的新しい機能です。    
**ダイナミックインポート**とも呼ばれる。    
動的インポートでは、import関数を使って、**必要なときに他のモジュールを読み込むことができる。**

```JavaScript
[構文]importの記法

const moduleProm = import("/path/to/module.js");

moduleProm: 対象のファイルでエクスポートされた関数や変数を保持するオブジェクト(モジュールオブジェクト)が
Promiseでラップされたものが渡される。
```

```JavaScript
・ モジュールの動的インポート
TBD
```