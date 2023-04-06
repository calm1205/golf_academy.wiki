## Tailwindcssとはなにか？

ユーティリティクラスのパッケージ。
様々な`css`に対応した`className`を提供しているライブラリ。


<br><br>


## 使い方概要

<br>

 実際の動き

https://user-images.githubusercontent.com/62320673/230377551-2d694b70-9061-4b85-ada0-6065119f76f6.mov


<br><br>

基本的に`css`ファイルは不要になる。

```html
<h1>hello world</h1>
```

```css
h1 {
  color: red
}
```

上記と下記は同義である。

```html
<h1 className="text-red">hello world</h1>
```

つまり`text-red` = `color: red`ということである。

`className`と`css`の対応表は参考に乗せている公式サイトに全てのリストが存在する。

<br><br>

## なぜtailwindcssを使うのか？

- `css`の競合を回避するため。
- `className`の命名地獄を回避するため。

主な理由は上記の2点。

例えば、以下のようなコードを実装したとする。

```html
<div>hello</div>
<div>world</div>
```

```css
div {
  color: red
}
```

上記は、`hello`、`world`どちらも「赤色」になる。<br>
片方だけを赤色にしたい場合は2つの`div`を差別化する必要があるので片方にだけ`className`を付ける。

```html
<div className="redDiv">hello</div>
<div>world</div>
```

```css
.redDiv {
  color: red
}
```

これだと赤色になるのは`hello`のみである。<br>
このような単調なソースコードであれば問題ないが、
実装量が増え毎回`className`を自分で考えて「重複しないように命名」していくのはきつい。。<br>

また基本的には1つのhtmlタグに複数の`className`が付与されていくことになるが、<br>
その度に「どのclassNameにどんなスタイルが適応されているのか」が競合しないように付与していくのもきつい。。

`tailwindcss`を活用すると既存のルールに従うだけなので毎回1つのhtmlタグが期待の表現になるかどうかだけを意識するだけで良い。<br>
他のファイルとのスタイル競合や`className`の競合を考慮する必要がない。

<br><br>

## 参考

[tailwindcss](https://tailwindcss.com/docs/installation)