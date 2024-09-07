# 14. DOM

## 14.1 DOMインタフェース
JavaScriptからHTMLへの入出力は**DOM(Document Object Model)**というAPIを通して行う。    
DOMは、**DOMインタフェース**や**DOM API**とも呼ばれる。    
JavaScriptのソースコード中では直接HTMLを扱うことができないため、**DOMインタフェースを持つDOMオブジェクト**を通してHTMLの情報を扱う。    

### 14.1.1 DOMツリー
**Documentオブジェクトには、HTMLの構造がDOMオブジェクトに変換された状態で、ツリー構造で格納される。**    
DOMツリーを構成する個々のオブジェクトは**Node(ノード)**と呼ばれる。   
**Nodeには、テキストやHTMLコメント、HTMLタグなどの種別がある。**   
**Node**の中でもHTMLタグのみを表す場合に**Element(エレメント)**と呼ぶ。Elementとは、Nodeの種別がElementタイプ(HTML要素)のものを指す。

### 14.1.2 親子関係を表すDOMインタフェース
NodeやElementなどのDOMオブジェクトには、親子関係を持つプロパティがある。    
Nodeを取得するためのプロパティ(childNodes)とElementを取得するプロパティ(children)などもその一つ。    
NodeかElementのどちらを取得するかによって使い分けるようにする。   

|プロパティ|戻り値のタイプ|説明|
|:---|:---|:---|
|parentElement|Element|親のElementを返す|
|parentNode|Node|親のNodeを返す|
|children|HTMLCollection|子Elementを含む配列風オブジェクトを返す|
|childNodes|NodeList|子nodeを含む配列風オブジェクトを返す|
|firstElementChild|Element|childrenで取得される配列風オブジェクトの最初の要素を返す|
|firstChild|Node|childNodesで取得される配列風オブジェクトの最初の要素を返す|
|lastElementChild|Element|childrenで取得される配列風オブジェクトの最後の要素を返す|
|lastChild|Node|childNodesで取得される配列風オブジェクトの最後の要素を返す|
|previousElementSibling|Element|自要素と兄弟関係にある1つ前のElementを返す|
|previousSibling|Node|自要素と兄弟関係にある1つ前のNodeを返す|
|nextElementSibliing|Element|自要素と兄弟関係にある１つ後のElementを返す|
|nextSibling|Node|自要素と兄弟関係にある1つ後のNodeを返す|

DOMツリー外から取得可能なDOMオブジェクト
|プロパティ|戻り値のタイプ|説明|
|:---|:---|:---|
|document.body|Element|HTML内の\<body\>のElementを返す|
|document.head|Element|HTML内の\<head\>のElementを返す|
|document.images|HTMLCollection|HTML内の\<img\>のElementを含む配列風オブジェクトを返す|
|document.forms|HTMLCollection|HTML内のすべての\<form\>のElementを含む配列風オブジェクトを返す|
|document.embeds|HTMLCollection|HTML内のすべての\<embed\>のElementを含む配列風オブジェクトを返す|

### 14.1.3 特定のElementを取得するDOMインタフェース
DOMインタフェースには、特定のキー情報をもとにしてHTML要素をDOMツリーから取得する方法が用意されている。    
それらは、**Element(オブジェクト)または、Documentオブジェクト(document)のメソッドとして実装されている。**

特定のElementを取得するメソッド
|メソッド|戻り値|説明|
|:---|:---|:---|
|getElementById("idAttr")|Elment \| null|idの属性値(idAttr)<b>と一致した最初のElement</b>を取得する。<br/>一致する要素がない場合は、nullが返る。|
|getElementsByClassName("clsAttr")|HTMLCollection|class属性(clasAttr)を使ってElementが格納された配列風オブジェクトを取得する。<br /> 一致する要素がない場合は空のHTMLCollectionが返る。|
|getElementsByName("nameAttr")|NodeList|name属性(nameAttr)を使ってElementが格納された配列風オブジェクトを取得する。<br />一致する要素がない場合は空のHTMLCollectionが返る。|
|getElementsByTagName("tagName")|HTMLCollection|タグ(tagName)を使ってElementが格納された配列風オブジェクトを取得する。<br />一致する要素がない場合は空のHTMLCollectionが返る。|

```JavaScript
・特定のElementを取得するメソッド

<section id="container">
    <span class="target-cls"></span>
    <div class="list">
        <input name="child1" />
        <input name="child2" />
    </div>
    <p class="target-cls"></p>
</section>

<script>
    const elById = document.getElementById("container");

    const elsByCls = document.getElementsByClassName("target-cls");

    const elsByName = document.getElementsByName("child1");

    const elsByTag = document.getElementsByTagName("p");
</script>
```

### 14.1.4 セレクタAPIによるElementの取得
現代のブラウザでは、**セレクタAPI(Selectors API)**を使って、柔軟にElementオブジェクトを取得できる。    
getElementById,getElementsByClassName,getElementsByName,getElementsByTagNameは取得する条件によってメソッドを使い分ける    
必要があるため利便性に欠ける。それに対してセレクタAPIは引数の**セレクタ文字列(selector)**によって取得条件を指定できるため、    
現在のJavaScriptでは基本的にこの方法で要素を取得する。    

|メソッド|戻り値|説明|
|:---|:---|:---|
|querySelector(selector)|Element|セレクタ文字列(selector)に一致した最初のElementを取得する|
|querySelectorAll(selector)|NodeList|セレクタ文字列(selector)に一致したすべてのElementを格納した配列風オブジェクトを取得する|

セレクタAPIで使用可能なセレクタ文字列
|セレクタ文字列|記述例|説明|
|:---|:---|:---|
|*|*|すべてのタグに一致する|
|E|div <br /> \<div\>タグ\</div\>|タグ名(E)に一致する|
|#idAttr|#target <br /> \<div id="target"\>タグ\</div\>|idの属性値(idAttr)に一致する|
|.classAttr|.target <br /> \<div class="target"\>タグ\</div\>|classの属性値(clsAttr)に一致する|
|[attr]|[disabled] <br /> \<input disalbed\>|属性値(attr)に一致する|
|[attr="value"]|[type="password"] <br /> \<input type="password"\>|属性名(attr)の属性値(value)に一致する|
|TBD|||
|TBD|||
|TBD|||
|TBD|||
|TBD|||
|TBD|||
|TBD|||
|TBD|||
|TBD|||
