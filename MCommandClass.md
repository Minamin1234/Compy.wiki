# class `MCommand(object)`

## 概要 - About
コマンドアプリケーション上でコマンドによる振る舞いを提供する為のクラスモジュール本体．<br>
基底クラスからの継承でユーザ定義のコマンドと機能の実装も可能．<br>
具体的には，コンソールからコマンド入力を受け取り，コマンドの解釈，対象モジュール・命令キーワード・引数を読み取る．<br>
そして，その対象モジュールにコマンドを実行させる．

## 属性 - attribute
```py
Modules:List[MModule] = []
DefaultCommands:List[str] = ["help","quit"]
ModuleSprt:str = "."
SprtInArgs:str = ","
```
* `Modules:List[MModule]`はモジュールクラスのリスト標準のモジュール，ユーザ定義のモジュールを格納します．
* `DefaultCommands:List[str]`はコマンドクラス本体の備え付けのモジュール名なしで呼び出し可能なコマンドです．
* `ModuleSprt:str = "."`はモジュール内のコマンドを示す為の区切り文字
* `SprtInArgs:str = ","`は引数内での区切りを示す為の文字

### v3.0から追加
```py
Version:str = "-.-beta"
```
* `Version:str`バージョン情報を表します．

## メゾット(ユーザが実行可能)
```py
def Run(self) -> void:
def DecodeArgs(self,words:str) -> List[str]:
def IncludeNewModule(self,module:MModule) -> void:
def ShowAllModuleCommandInfo(self) -> void:
def ShowAllDefaultCommands(self) -> void:
def ExecuteCommand(self,args:List[str]) -> void:
```
* `Run(self) -> void:`はコマンド読み取り・実行のループを開始する為の関数です．
* `DecodeArgs(self,words:str) -> List[str]:`は入力された文字列から区切り文字に従って命令文引数を解釈してリストにします．
* `IncludeNewModule(self,module:MModule) -> void:`は定義したモジュールをコマンドクラス本体にインクルードします．
* `ShowAllModuleCommandInfo(self) -> void:`は本体にインクルードされたモジュールすべてのコマンド一覧を表示させます．
* `ShowAllDefaultCommands(self) -> void:`は本体の備え付けコマンド一覧を表示させます．
* `ExecuteCommand(self,args:List[str]) -> void:`はコマンドを実行します．

## イベント(ユーザによる実行は不可．定義のみが可能)
```py
none
```
### v3.0から追加
```py
def PrintString(self,value) -> void:
def Execute(self,word:str,data:MData=None) -> MResult:
```
* `PrintString(self,value)`は`MCommand`クラス内で文字出力される際に呼ばれます．
* `Execute(self,word:str,data:MData=None)`はコマンドから解読・コマンドの実行までの一連の処理を行います．

## 使用方法 - How To Use
### ダイジェスト - Overview
```py
from Compy import MCommand
MC = MCommand()
MC.Run()
```
### 解説
* `Compy.py`をプロジェクトに追加します．
* `main`ファイルに以下のコードように記述し本コンソールクラスモジュールをインポートします．
```py
from Compy import MCommand
```
* インスタンス化を行います．
```py
MC = MCommand()
```
* 以下の関数を実行する事で，コンソール機能がアクティブになります．
```py
MC.Run()
```