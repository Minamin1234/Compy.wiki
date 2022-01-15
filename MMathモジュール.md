# command`math.`
## 概要 - About
コマンドクラスで利用可能の数学系モジュール．<br>
コンソール上で実行可能なコマンドモジュール

## コマンド一覧 - commands
```
math.abs([x])
math.sin([x])
math.cos([x])
math.tan([x])
math.rad([x])
math.pow([x],[y])
math.sqrt([x])
math.max([x],[y])
math.min([x],[y])
math.pi()
math.e()
math.help()
```
### `math.abs([x])`
`x`の絶対値を返します．

### `math.sin([x])`
`x`(ラジアン)のサイン値を返します．

### `math.cos([x])`
`x`(ラジアン)のコサイン値を返します．

### `math.tan([x])`
`x`(ラジアン)のタンジェント値を返します．

### `math.rad([x])`
`x`(弧度法)のラジアン値を返します．

### `math.pow([x],[y])`
`x`の`y`乗の値を返します．

### `math.sqrt([x])`
`x`の平方根を返します．

### `math.max([x],[y])`
`x`と`y`で大きい方を返します．

### `math.min([x],[y])`
`x`と`y`で小さい方を返します．

### `math.pi()`
円周率を返します．

### `math.e()`
自然対数の値を返します．

### `math.help()`
数学コマンド一覧を表示します．



## 例
### `std.print([text])`
* `std.print(Hello World!)`<br>
->`Hello World!`
* `std.print(hogehoge)`<br>
->`hogehoge`

### `std.help()`(または`std.help`)
* `std.help()`
```
----------Commands----------
std.print
std.help
```

### `help`
* `help`
```
----------DefaultCommands----------
help
quit
```