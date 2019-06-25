# lazy-evaluation-repl の使い方
![入力待ち](https://github.com/gunjiro/lazy-evaluation-repl/wiki/images/repl-window_1.png)

プログラムを起動すると入力待ち状態になります。

↓

![式を入力](https://github.com/gunjiro/lazy-evaluation-repl/wiki/images/repl-window_2.png)

式を入力すると、その式を評価し結果を出力します。

↓

![終了](https://github.com/gunjiro/lazy-evaluation-repl/wiki/images/repl-window_3.png)

`:q`と入力するとプログラムは終了します。

# 式の種類

## 整数リテラル

例：`0`, `12`

十進法で 0 または正の整数を扱えます。後述する負符号と組み合わせることで負の整数を扱うこともできます。

## 負符号

例：`-12`, `-(-52)`

負符号を表す演算子 `-` を使うことで符号を反転することができます。

## リスト

例：`[]`, `10:[]`, `1:2:3:[]`

`[]` は空のリストを表します。cons演算子 `:` を使ってリストを表現することもできます。

例えば `x` を整数 `xs` をリストとしたとき `x:xs` は `xs` に先頭要素として `x` を追加したリストを返します。

つまり `10:[]` は要素として `10` を持つサイズ1のリストを表します。