## Description

<img src="https://git-scm.com/images/logo@2x.png" width="300px" />

プログラムのソースコードなどの変更履歴を記録・追跡するための  
分散型バージョン管理システムである

## UseCase

### Gitリポジトリを最初に作成する

```sh
git init
```

### Gitリポジトリ内でファイルを作成しリモートに反映する

```sh
# 例として「追加したテキスト.txt」というファイルを作成する
touch 追加したテキスト.txt

git add 追加したテキスト.txt
git commit -m "テキストファイルを追加"
git push
```
