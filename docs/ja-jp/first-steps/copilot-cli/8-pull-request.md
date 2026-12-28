---
title: "レッスン 8 - CLI から作成、レビュー、マージする"
description: "最後に差分を確認し、/pr create で pull request を作成して、フィードバックに対応し、/pr agentmerge でマージします。"
authors:
  - jamesmontemagno
lastUpdated: 2026-09-28
---

デスクトップ UI に切り替えずに開発ワークフローを完了します。

このレッスンでは、次のことを行います。

- 変更されたファイルを最後にもう一度確認します。
- 現在のブランチから pull request を作成します。
- pull request をレビューし、フィードバックに対応します。
- `/pr agentmerge` で pull request を検証してマージします。

## 作成、レビュー、マージ

1. `/diff` を実行し、変更されたファイルを最後にもう一度確認します。
2. 現在のブランチから pull request を作成するよう Copilot に依頼するか、`/pr create` を実行します。
3. サイドパネルの **Pull requests** タブを開き、タイトル、説明、ファイル、ステータスチェックを確認します。
4. 対応すべきフィードバックを修正し、ブラウザーで結果を確認して、変更内容を返信します。
5. pull request の準備ができたら、`/pr agentmerge` を実行して検証します。必要な確認とチェックが成功した後にマージされます。

## まとめと次のステップ

ターミナルを離れずに pull request を作成し、レビューしてマージしました。[レッスン 9: ワークフローに慣れたら作業を委任する][next-lesson]に進みます。

[next-lesson]: ../9-delegate/
