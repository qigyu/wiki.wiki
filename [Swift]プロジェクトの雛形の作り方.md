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

実行すると以下の実行ログが吐かれ、ファイル群が生成される

```
Creating library package: local
Creating Package.swift
Creating README.md
Creating .gitignore
Creating Sources/
Creating Sources/local/local.swift
Creating Tests/
Creating Tests/localTests/
Creating Tests/localTests/localTests.swift
```

| name | description |
| --- | --- |
| Package.swift | Swiftモジュールとしての定義ファイル、ここに記載されたモジュールの定義名、依存関係など様々な情報を記述する |
| .gitignore | Git管理する上での無視ファイルの一覧を管理するための隠しファイル、自動生成される中にSwift Packageでの管理が不要なファイルが書かれている |
| Sources | Swiftモジュールとしての実装コード |
| Tests | Swiftモジュールとしての実装をテストするためのテストコード |
