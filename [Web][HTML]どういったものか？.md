## Description

HTMLとはHyper Text Markup Languageの略であり、  
今の世の中で当たり前のようにブラウザが使われているが、  
Webページとして表示するための最小単位のような存在である

WebページはHTMLと一括りで言われることが多いが、  
以下の構成要素をまとめてHTMLということもある

- HTML
- CSS
- JavaScript (JS)

それぞれどういう風に役割が違うのかを説明していく  
例えとしてニッチだが「メダロット」を題材とする

メダロットというゲームでは、タイトルにも出ている  
戦うロボットのことを指すが、以下のような構成になっている

- 骨組みとなる「ティンペット」
- 見た目と組み合わせる「パーツ」
- メダロット本体を動かす「メダル」

<img src="https://www.4gamer.net/games/514/G051480/20200925111/SS/003.jpg" width="500px" />

まさにそのままHTML/CSS/JSの関係みたいと言える

| 役割 | Webページ | メダロット |
| --- | --- | --- |
| 骨組み | HTML | ティンペット |
| 見た目 | CSS | パーツ |
| 動作 | JS | メダル |

### HTML

HTMLの仕様は単純であり、抽象化するとこのような定義になる

```html
<{tag_name} {attributes}>
    ...
</{tag_name}>
```

タグ名を指定してattribute（属性）を追加していく

```html
<tag attr1="1" attr2>
    <child />
</tag>
```

どのタグにどのようなattributeを指定できるかどうかは、公式docを見ると良い

[W3C - HTML Reference](https://www.w3schools.com/tags/tag_abbr.asp)

### CSS

`TBD`

### JS

`TBD`