---
title: "レッスン 3 - プロジェクトを公開する"
description: "Space Quiz を初期化してコミットし、プロンプトまたは自分でコマンドを実行して GitHub に公開します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-09-28
---

実験用プロジェクトを公開 GitHub リポジトリにします。プロンプトを 1 つ送る方法と、自分でコマンドを実行する方法があります。両方を一度試すと、エージェントが代わりに何をしているかがよくわかります。

このレッスンでは、次のことを行います。

- Git リポジトリを初期化して最初のコミットを作成します。
- 公開 GitHub リポジトリを作成して push します。
- コミットとファイルが登録されたことを確認します。

## 方法 A: 依頼する

次のプロンプトを送信します。

```plaintext
Initialize this folder as a Git repository, create an initial commit, and create a new public GitHub repository named space-quiz in my account. Push the current branch and set it as the default branch.
```

エージェントから要求された Git と GitHub の操作をそれぞれ承認します。

## 方法 B: 自分で実行する

各コマンドの前に `!` を付けるとセッション内で実行できます。自分のターミナルで実行する場合は、接頭辞を付けません。

```plaintext
!git init -b main
!git add .
!git commit -m "Add space quiz"
!gh repo create space-quiz --public --source=. --push
```

最後のコマンドは [GitHub CLI][gh-cli] を使います。インストールしていない場合は、GitHub でリポジトリを作成してから、`!git remote add origin <url>` と `!git push -u origin main` を実行します。

## 結果を確認する

1. `!git log --oneline` を実行してコミットを確認します。
2. GitHub でリポジトリを開き、`index.html` があることを確認します。

## まとめと次のステップ

比較に使える確実なバージョンを持つ GitHub リポジトリができました。[レッスン 4: issue を並行して進める][next-lesson]に進みます。

[gh-cli]: https://cli.github.com/
[next-lesson]: ../4-issues-and-sessions/
