---
title: "レッスン 8 - Copilot のレビューサイクルを完了する"
description: "pull request を作成して Copilot にレビューを依頼し、対応すべきフィードバックを反映して、Agent Merge で pull request を健全な状態に保ちます。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-05
---

実装した issue を pull request にし、Copilot にレビューを依頼して、フィードバックに対応してからマージします。

このレッスンでは、次のことを行います。

- セッションの変更を最後にもう一度確認します。
- エージェントセッションから pull request を作成します。
- Copilot コードレビューを依頼します。
- 対応すべきフィードバックを確認して反映します。
- Agent Merge を有効にして、マージまで pull request を健全に保ちます。

## pull request を作成してレビューする

> [!IMPORTANT]
> Copilot Free には pull request の Copilot コードレビューが含まれていません。Copilot Student またはコードレビューが含まれる有料 Copilot プランを使ってください。組織では、Copilot ライセンスのないメンバーにも GitHub.com の有料コードレビューを有効にできます。[Copilot コードレビューの利用条件][code-review]を参照してください。
>
> 利用できない場合は、手順 1～4 を完了し、自分で差分をレビューするか、チームメイトに依頼してください。Copilot のレビューコメントに依存する手順 5～9 は省略します。マージに進む前に、人によるレビューのコメントに対応して機能を再テストしてください。

1. 右側のフライアウトを開き、**Changes** タブを選択して、セッションで変更されたファイルを確認します。
2. セッションツールバーの **Create PR** を選択します。
3. 生成されたタイトルと説明を確認し、pull request を作成します。
4. GitHub で pull request を開きます。
5. **Reviewers** メニューから **Copilot** にレビューを依頼します。
6. **Files changed** タブを開き、レビューコメントをすべて読みます。
7. 対応すべきコメントごとに、アプリの Copilot **Fix** アクションを使うか、自分で変更します。
8. 各変更を確認し、機能を再テストします。
9. 変更内容を簡潔に返信し、会話を解決済みにします。

> [!NOTE]
> 提案が当てはまらない場合や pull request の範囲外の場合は、不要な変更をするのではなく理由を返信してください。マージする前に、レビューの会話をすべて解決します。

## Agent Merge でマージする

pull request の **Agent Merge** を有効にすると、エージェントが健全な状態を保てます。エージェントはレビューコメントに対応し、失敗したチェックを修正し、競合が発生した場合に解決して、すべてのチェックが成功したらマージします。

自分でマージする場合は、最終的な差分を確認し、機能を検証して、すべてのチェックが成功してから pull request をマージします。

## まとめと次のステップ

issue からレビュー済み pull request のマージまで、開発サイクルを完了しました。[レッスン 9: issue トリアージを自動化する][next-lesson]に進みます。

[code-review]: https://docs.github.com/copilot/concepts/agents/code-review
[next-lesson]: ../9-automations/
