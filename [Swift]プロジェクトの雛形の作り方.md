## Requirements

- macOS

## Description

Swift言語として内包され提供しているSwift Package Manager（俗にSPMと呼ばれる）を通して  
雛形から作成することができる。

**swift package init** コマンドをCLI（コマンドラインインターフェース）から呼び出すことで  
呼び出したディレクトリ内で雛形のファイル群を作成してくれる。

```swift
swift package init --type library
```

このように `--type {type_name}` を指定することで用途に合わせた雛形を選択することができ、  
候補として executable / library がある