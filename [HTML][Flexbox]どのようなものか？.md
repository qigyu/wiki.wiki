## Description

[**ウェブ開発を学ぶ > CSS > CSS レイアウト > フレックスボックス > Change language | MDN Web Japan**](https://developer.mozilla.org/ja/docs/Learn/CSS/CSS_layout/Flexbox)

![](https://developer.mozilla.org/files/3739/flex_terms.png)


### フレックスコンテナ - `display: flex | flex-inline`

フレックスボックス（Flexbox）を使ったレイアウトを行う仕組みが作動する空間のことを  
「フレックスコンテナ」といい、その仕組みのことを「フレックスボックスレイアウト」という

フレックスコンテナを作るためには、その対象としたい領域のHTMLタグに対して  
`display` プロパティの値を `flex` もしくは `inline-flex` に設定する

https://developer.mozilla.org/ja/docs/Web/CSS/CSS_Flexible_Box_Layout

具体的にHTMLとして書くと以下のようになる

`<div style="display: flex;">{フレックスボックスレイアウトの内容...}</div>`  
`※ 以降の説明で出てくるHTMLはここで説明した外側のタグが挿入されていることとする`

```html
<div style="display: flex;">

</div>
```

### 2つの軸 - `flex-direction`

Flexboxにはboxという単語が入っている通り「箱」と見立ててレイアウトを組んでいく

この箱の中は地球でいう重力のような作用をする2つの軸が存在しており種類として  
`主軸 (main axis)` と `交差軸 (cross axis)` がある

CSSでは `flex-direction` の定義を指している

例えばHTMLでa, b, cと重ねて横に並べて表示したい場合は、

```html
<div style="flex-direction: row;">
  <div>a</div>
  <div>b</div>
  <div>c</div>
</div>
```

主軸をX軸として置き、  
`flex-direction: row` と書いて反映する

**主軸**

![](https://mdn.mozillademos.org/files/15614/Basics1.png)

**交差軸**

![](https://mdn.mozillademos.org/files/15616/Basics3.png)

このようにflexboxの空間として、設置される要素が重なった場合での  
描画のルールが変わってくる  
ちなみに主軸をX軸ではなく、Y軸としたい場合 `flex-direction: column` となる

![](https://mdn.mozillademos.org/files/15615/Basics2.png)

**flex-directionの種類**

https://developer.mozilla.org/ja/docs/Web/CSS/flex-direction

イメージとしてa, b, cという連続したタグがあると仮定して、空白（⬜️）が開く端を表現している

| styleの指定 | directionの方向 | イメージ |
| --- | --- | --- |
| flex-direction: row; | X軸 - 左から右 | a ➡️ b ➡️ c ➡️ ⬜️ |
| flex-direction: row-reverse; | X軸 - 右から左 | ⬜️ ⬅︎ c ⬅︎ b ⬅︎ a |
| flex-direction: column; | Y軸 - 上から下 | a <br /> ⬇︎ <br /> b <br/> ⬇︎ <br /> c <br /> ⬇︎ <br /> ⬜️ |
| flex-direction: column-reverse; | Y軸 - 下から上 | ⬜️ <br /> c <br /> ⬆︎ <br /> b <br/> ⬆︎ <br /> a |

