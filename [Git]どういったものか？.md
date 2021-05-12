## Description

<img src="https://git-scm.com/images/logo@2x.png" width="300px" />

プログラムのソースコードなどの変更履歴を記録・追跡するための  
分散型バージョン管理システムである

## Way of Thinking

Gitを使う上でのベースの考え方がある

![](https://miro.medium.com/max/1204/1*CtNHwN9T9zYHVPKBHzeWnQ.png)

Gitはこのように作業履歴をツリー構造で管理しているため、  
突然何も関連性のないコミットが増えたりということはない

この作業した内容を積み重ねていくと成果物が成立するような仕組みになってる  
つまりGitでの考えるべきは作業履歴になってくる

この作業履歴というのはGitの操作上ではcommit（コミット）と呼ばれる  
1にcommit、2にcommitというぐらい基本的には作業をcommitしていく

そのcommitに対して伸びた履歴のツリーに対し、branch（ブランチ）を打ったり、  
よくバージョニングとして使われるtag（タグ）を打ったりして作業途中の状態に名前を付ける

## UseCase

### Gitリポジトリを最初に作成する

```sh
git init
```

実行するとこのように `.git` という名前の隠しファイルが作成される

```
.
├── .git
├── .gitignore
├── Package.swift
├── README.md
├── Sources
└── Tests
```

以降Gitでの操作をすると変更履歴を分散管理してくれる

### Gitリポジトリ内でファイルを作成しリモートに反映する

```sh
# 例として前提に「追加したテキスト.txt」というファイルを作成するところから始まる
touch 追加したテキスト.txt

# 追加したい変更操作を行なった対象のファイルを指定する
git add 追加したテキスト.txt # 変更内容をまとめて追加したい場合は「git add .」
# Git上で追加したステージング管理下にあるファイルをコミットする
git commit -m "テキストファイルを追加"
# コミットしている内容をリモートに反映する
git push
```

### Gitの現在のコミット位置で特定のタグを打つ

バージョンとして `0.0.2` のセマンティックバージョニングで指定をする場合

```
git tag -a 0.0.2 -m '0.0.2'
git push origin 0.0.2
```

### Gitの現在のコミット位置でbranchを作成し切り替える

```
git checkout -b new_branch
```
