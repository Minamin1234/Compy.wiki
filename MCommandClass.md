# class `MCommand(object)`

## 概要 - About
コマンドアプリケーション上でコマンドによる振る舞いを提供する為のクラスモジュール本体．<br>
基底クラスからの継承でユーザ定義のコマンドと機能の実装も可能．

## 属性 - attribute
```py
Modules:List[MModule] = []
DefaultCommands:List[str] = ["help","quit"]
ModuleSprt:str = "."
SprtInArgs:str = ","
```

## メゾット(ユーザが実行可能)
```py
def Run(self) -> void:
def DecodeArgs(self,words:str) -> List[str]:
def IncludeNewModule(self,module:MModule) -> void:
def ShowAllModuleCommandInfo(self) -> void:
def ShowAllDefaultCommands(self) -> void:
def ExecuteCommand(self,args:List[str]) -> void:
```

## イベント(ユーザによる実行は不可．定義のみが可能)
```py
none
```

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