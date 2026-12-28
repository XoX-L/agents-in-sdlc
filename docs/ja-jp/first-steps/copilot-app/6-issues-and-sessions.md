---
title: "レッスン 6 - issue とセッションを扱う"
description: "テーマを絞ったバックログを作成し、issue を選んで隔離された worktree で実装し、差分を自分で確認します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-05
---

エージェントにテーマを絞った改善案を提案させ、その案を GitHub issue にして、隔離されたセッションで 1 つ実装します。

このレッスンでは、次のことを行います。

- Space Quiz 向けのテーマを絞った issue を 3 つ作成します。
- **Issues** でバックログを確認します。
- 新しい worktree で issue からセッションを開始します。
- **Changes** タブで差分を確認し、機能を検証します。

## Issues でバックログを作成する

次のプロンプトを送信します。

```plaintext
Review the space quiz and suggest three focused feature ideas that could each be completed in a short session. Create a separate GitHub issue for each idea with a clear title, user-focused description, and acceptance criteria. Do not implement them yet.
```

**Issues** を開き、3 つの issue を確認して、価値が明確で作業範囲が適切なものを選びます。

![Copilot app の Issues ビュー。サイドバーに New、Pull requests、Issues、Automations、Customize、More、space-quiz プロジェクトが表示されています。メイン領域には Assigned to me、Created by me、Mentioning me、Done のタブ、検索ボックス、State と Assignee のフィルター、space-quiz リポジトリの未完了 issue が 3 件表示されています。](../../../_images/first-steps-app-issues.svg)

**Issues** では、**Assigned to me**、**Created by me**、**Mentioning me**、**Done** で絞り込み、すべてのリポジトリの GitHub issue をアプリ内で確認できます。

## issue を実装する

1. **Issues** から選んだ issue を開きます。
2. **New session** を選択します。
3. プロンプトが表示されたら **new worktree** を選びます。
4. **Interactive** モードと使用するモデルを選びます。
5. 次のプロンプトを送信します。

   ```plaintext
   Implement this issue completely. Keep the single-file, dependency-free design, test the behavior in the integrated browser, and summarize the changes when finished.
   ```

新しい worktree によって、レビューしてマージする準備ができるまで、この機能を既定のブランチから隔離できます。

## 差分を自分で確認する

エージェントの報告を鵜呑みにしないでください。

1. 右側のフライアウトを開き、**Changes** タブを選択します。
2. セッションが変更したすべてのファイルの差分を読みます。
3. 統合ブラウザーで機能をテストし、issue の受け入れ条件を満たしていることを確認します。

![右側のフライアウトで Changes タブを開いた Copilot app セッション。変更されたファイルは index.html で、142 行追加、8 行削除され、セッションの会話の横にインライン差分が表示されています。](../../../_images/first-steps-app-changes-tab.svg)

**Changes** タブには、セッションが変更したすべてのファイルと、インラインの差分が表示されます。

## まとめと次のステップ

バックログを作成し、隔離されたセッションで issue を実装して差分を確認しました。[レッスン 7: 編集前に計画する][next-lesson]に進みます。

[next-lesson]: ../7-plan-mode/
