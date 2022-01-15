Welcome to the Compy wiki!
# `from` Compy，`Compy.py`
## 概要
コマンドアプリケーション上でコマンドによる振る舞いを提供する為のクラスモジュール
ユーザ定義のコマンドと機能の実装も可能．

## クラス
```py
class MCommand(object):
class MStd(MModule):
class MModule(object):
```

## 属性

* ```class MCommand(object):```
```py
Modules:List[MModule] = []
DefaultCommands:List[str] = ["help","quit"]
ModuleSprt:str = "."
SprtInArgs:str = ","
```

* ```class MStd(MModule):```
```py
self.ModuleName = "std"
self.Commands = ["print","help"]
```

* ```class MModule(object):```
```py
ModuleName:str = "module"
Commands:List[str] = []
```

## メゾット(ユーザが実行可能)
* ```class MCommand(object):```
```py
def Run(self) -> void:
def DecodeArgs(self,words:str) -> List[str]:
def IncludeNewModule(self,module:MModule) -> void:
def ShowAllModuleCommandInfo(self) -> void:
def ShowAllDefaultCommands(self) -> void:
def ExecuteCommand(self,args:List[str]) -> void:
```

* ```class MStd(MModule):```
```py
none
```

* ```class MModule(object):```
```py
none
```

## イベント(ユーザによる実行は不可．定義のみが可能)
* ```class MCommand(object):```
```py
none
```

* ```class MStd(MModule):```
```py
def __init__(self) -> void:
def ExecuteCommand(self, args: List[str]) -> void:
```

* ```class MModule(object):```
```py
def __init__(self) -> void:
def ExecuteCommand(self,args:List[str]) -> void:
def ShowHelp(self) -> void:
```