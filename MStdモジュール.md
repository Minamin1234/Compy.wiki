# command`std.`
## 概要 - About
コマンドクラスで利用可能の標準モジュール．<br>
コンソール上で実行可能なコマンドモジュール

## コマンド一覧 - commands
`std.print([text])`<br>
`std.help()`,`std.help`
`help`
* `std.print([text])`は`[text]`に入力した文字列をコンソール上にそのまま出力します．
* `std.help()`または`std.help`は本モジュールのヘルプを表示します．
* `help`は基本的なコマンドの一覧を表示します．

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