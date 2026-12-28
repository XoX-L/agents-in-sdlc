---
title: "レッスン 8 - レビューしてマージする"
description: "Source Control から pull request を作成し、Copilot コードレビューを依頼して、GitHub ツールでフィードバックに対応してマージします。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-05
---

VS Code の GitHub ツールを使って、新しい作業を確認、レビュー、マージします。

このレッスンでは、次のことを行います。

- **Source Control** から新しい作業をコミットして pull request を作成します。
- Copilot コードレビューを依頼します。
- GitHub MCP でフィードバックや失敗したチェックに対応します。
- pull request をマージします。

## 確認、レビュー、マージ

> [!IMPORTANT]
> Copilot Free には pull request の Copilot コードレビューが含まれていません。Copilot Student またはコードレビューが含まれる有料 Copilot プランを使ってください。組織では、Copilot ライセンスのないメンバーにも GitHub.com の有料コードレビューを有効にできますが、IDE でのコードレビュー権限は付与されません。[Copilot コードレビューの利用条件][code-review]を参照してください。
>
> 利用できない場合は、手順 4 の Copilot レビュー依頼を省略します。自分で差分をレビューするか、チームメイトに依頼してから残りの手順に進み、人によるレビューのコメントに対応し、マージ前に再テストします。

1. **Source Control** を開き、何かを作成する前に変更されたファイルと差分を確認します。
2. きらめきボタンを使ってメッセージを再生成し、新しい作業をコミットします。
3. **Source Control** に表示される **Create Pull Request** ボタンを選択します。Copilot はコミット内容からタイトルと説明を下書きするため、最初から依頼するより適切な pull request を作成できます。
4. pull request の作成時、VS Code の **GitHub** ビュー、または GitHub から **Copilot code review** を依頼します。
5. GitHub MCP を使って Copilot に pull request の確認、マージ競合の解決、レビューコメントへの対応、失敗した CI チェックの調査を依頼します。
6. 統合ブラウザーで再テストし、提案された変更をすべて確認して、ブランチを更新します。
7. チェックとレビューが完了したら、エージェントにマージを依頼するか、GitHub 連携からマージします。

> [!NOTE]
> チャットで Copilot にこれらを依頼することもできます。まず **Source Control** を使う方法を学ぶと、実際に変更した内容からコミットと pull request の文面が自動生成されるので便利です。

## まとめと次のステップ

VS Code を離れずに pull request をレビューしてマージしました。[レッスン 9: 次のアイデアをクラウドセッションに引き渡す][next-lesson]に進みます。

[code-review]: https://docs.github.com/copilot/concepts/agents/code-review
[next-lesson]: ../9-cloud-session/
