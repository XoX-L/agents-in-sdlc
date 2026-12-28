---
title: "レッスン 5 - プロジェクトを公開する"
description: "ローカルの Space Quiz を公開 GitHub リポジトリにします。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-05
---

Space Quiz を公開し、issue の管理、隔離された worktree の利用、pull request ワークフローに取り組めるようにします。

このレッスンでは、次のことを行います。

- フォルダーを Git リポジトリとして初期化します。
- 公開 GitHub リポジトリを作成して push します。
- Copilot app でプロジェクトを GitHub にリンクします。

## リポジトリを公開する

> [!WARNING]
> 承認設定によっては、エージェントがリポジトリの作成やコードの push の前に確認を求めることも、自動的に承認されることもあります。**Approve all** を選択している場合、個別の確認は表示されません。公開プロンプトを送る前に、設定、要求された操作、送信先を確認してください。

次のプロンプトを送信します。

```plaintext
Initialize this folder as a Git repository, create an initial commit, and create a new public GitHub repository named space-quiz in my account. Push the current branch and set it as the default branch. Refresh the project within this app so the GitHub project is linked.
```

エージェントが完了したら、次の手順を行います。

1. GitHub で新しいリポジトリを開きます。
2. `index.html` があることを確認します。
3. Copilot app に戻り、プロジェクトがリポジトリにリンクされていることを確認します。

## まとめと次のステップ

プロジェクトを GitHub リポジトリにできました。[レッスン 6: issue とセッションを扱う][next-lesson]に進みます。

[next-lesson]: ../6-issues-and-sessions/
