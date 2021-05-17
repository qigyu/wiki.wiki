## Description

[**ウェブ開発を学ぶ > CSS > CSS レイアウト > フレックスボックス > Change language | MDN Web Japan**](https://developer.mozilla.org/ja/docs/Learn/CSS/CSS_layout/Flexbox)

![](https://developer.mozilla.org/files/3739/flex_terms.png)

### 2つの軸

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
ちなみに主軸をx軸ではなく、Y軸としたい場合 `flex-direction: column` となる

![](https://mdn.mozillademos.org/files/15615/Basics2.png)

**flex-directionの種類**

| styleの指定 | directionの方向 | イメージ |
| --- | --- | --- |
| flex-direction: row; | 左から右 | <div style="flex;"><div style="flex-direction: row;"><span>a</span><span>b</span><span>c</span></div></div> |
| flex-direction: row-reverse; | 右から左 | ⬜️ ⬅︎ c ⬅︎ b ⬅︎ a |
| flex-direction: column; | 上から下 | a <br /> ⬇︎ <br /> b <br/> ⬇︎ <br /> c <br /> ⬇︎ <br /> ⬜️ |
| flex-direction: column-reverse; | 下から上 | ⬜️ <br /> c <br /> ⬆︎ <br /> b <br/> ⬆︎ <br /> a |
