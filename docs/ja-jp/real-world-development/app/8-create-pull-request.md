---
title: "レッスン 8 - 機能の PR を作成してマージする"
description: "フィルター、指示、スキルの更新、QA プロファイル、テストをまとめてレビューし、PR を作成して Agent Merge を使います。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

フィルターの実装、指示の更新、スキルの更新、品質保証 (QA) プロファイル、テストが 1 つのブランチに保存されています。すべてをまとめてレビューし、pull request を作成しましょう。星評価の pull request (PR) は自分でマージしました。今回は **Agent Merge** に進行を管理させます。

> [!NOTE]
> 通常は機能、指示の更新、スキルの更新、QA エージェントを複数の PR に分けます。このワークショップでは手順を簡潔にするため、フィルターと品質ワークフロー全体を 1 つのセッションとブランチにまとめ、この PR に含めました。

このレッスンでは、次のことを行います。

- Agent Merge と、マージのライフサイクルを自動化する仕組みを学びます。
- 機能 PR 全体と検証の根拠を確認します。
- レビュー後にのみ Agent Merge を許可し、PR がマージされたことを確認します。

## シナリオ

フィルターのワークフローを通じて、Copilot で機能の計画、実装、検証を行いました。Tailspin Toys では、マージ許可を開発者が管理しながら、残りの PR 作業を自動化したいと考えています。

## Agent Merge とは

**Agent Merge** は、GitHub Copilot app で pull request を取り込むための残りの作業を自動化します。有効にすると、アプリのセッションが pull request を読み、マージを妨げているものに対応します。継続的インテグレーション (CI) の失敗したチェックを修正し、レビューコメントに対応し、必要に応じて rebase して、GitHub が許可するとマージします。バックグラウンドで実行され、アプリを再起動しても続き、pull request がマージされると自動的に停止します。

これまでは自分で **Merge pull request** を選択していました。Agent Merge にその作業を任せることはできますが、コードの編集やマージには引き続き明示的な許可が必要です。許可される操作と作業内容を確認してから、マージ権限を与えてください。

## Agent Merge で PR を管理する

コードの作成とレビューが終わったら、Agent Merge に PR の処理を任せます。

1. エージェントピッカーで **Default agent** を選択します。
2. **Create PR** の横にあるドロップダウンを選択します。
3. **Agent Merge** を選択します。ボタンが **Agent Merge** に変わります。
4. **Agent Merge** ボタンを選択して処理を開始します。ドロップダウン項目を選ぶだけでは開始されません。

Agent Merge が開始され、次の作業を行います。

- タイトルと説明を付けて pull request を作成します。
- issue からセッションを開始した場合は、説明本文で関連する issue を参照します。
- ターゲットブランチに対して rebase するか、マージ競合を解決します。
- CI を監視し、すべてのチェックが成功するようにします。
- 他の開発者や Copilot コードレビューからのフィードバックを監視し、コメントを解決するために変更します。
- すべて成功したら、任意で PR を自動的にマージします。

すべてのチェックが成功したら、Agent Merge に PR のマージも任せましょう。

5. マージを許可する前に、PR の差分と検証の根拠を確認します。
6. **Agent Merge** の横にあるドロップダウンを選択します。
7. **Merge pull request** にチェックが付いていることを確認します。
8. エージェントに明示的にマージを依頼します。

    ```plaintext
    Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
    ```

9. 進捗を確認し、報告されたブロッカーがあれば解決します。続行する前に、PR の状態が **Merged** であることを確認してください。マージ権限を有効にしたことやエージェントが実行中であることは、マージ完了の確認にはなりません。

> [!IMPORTANT]
> Agent Merge はリポジトリの保護や権限不足を回避しません。続行する前にブロッカーを解決してください。

## まとめと次のステップ

コード生成、テストと検証、pull request の処理など、開発プロセスの一部を自動化しました。このレッスンでは、次のことを行いました。

- Agent Merge と、マージのライフサイクルを自動化する仕組みを学びました。
- 機能 PR 全体と検証の根拠を確認しました。
- レビュー後にのみ Agent Merge を許可し、PR がマージされたことを確認しました。

次は[既存の Canvas を使い、トリアージ Canvas を作成し][next-lesson]て、エージェントと一緒に作業を調査、計画、視覚化する方法を試します。

## リソース

- [GitHub Copilot app で issue と pull request を管理する][managing-issues-prs]
- [GitHub Copilot app について][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
