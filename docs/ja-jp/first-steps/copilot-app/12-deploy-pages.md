---
title: "レッスン 12 - GitHub Pages でサイトをデプロイする"
description: "GitHub Copilot app で Pages ワークフローを設定し、pull request をレビューして、公開された Space Quiz を確認します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

GitHub Pages でデプロイし、Space Quiz を一般公開しましょう。Copilot はワークフローの準備とデプロイを支援できますが、変更をレビューし、サイトが公開されたことを確認するのは自分の役割です。

このレッスンでは、次のことを行います。

- GitHub Pages のデプロイを Copilot に設定させます。
- マージする前にワークフローと pull request をレビューします。
- デプロイを確認し、公開されたサイトを検証します。

## シナリオ

Space Quiz はすでに GitHub リポジトリにありますが、手軽に試す方法が必要です。単一ファイルのサイトを GitHub Pages で公開すれば、サーバーや実行時依存関係を追加せずに公開 URL から利用できます。

## Copilot にデプロイを準備させる

> [!WARNING]
> pull request の作成により、コードがコミットおよび push される場合があります。このプロンプトを送る前に、承認設定と送信先のリポジトリを確認してください。**Approve all** を選択している場合、個別の確認は表示されません。

`space-quiz` 用の Copilot app セッションで、次のプロンプトを送信します。

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## ワークフローと pull request をレビューする

1. リポジトリに README がまだない場合に限り、README が追加されていることを確認します。
2. pull request の変更をレビューします。ワークフローのビルドとデプロイの手順、トリガー、権限も確認してください。
3. ワークフローが未マージの pull request ではなく、既定のブランチからデプロイすることを確認します。
4. 必要な修正を依頼し、更新後の差分をレビューします。マージを承認する前に、必要な pull request チェックが成功するのを待ちます。

## マージとデプロイを承認する

> [!WARNING]
> 次のプロンプトを送ると、レビュー済み pull request のマージ、リポジトリの Pages 設定変更、サイトの公開をエージェントに許可します。レビューを完了し、リポジトリと pull request を確認してから送信してください。承認設定によっては、これらの操作が追加の確認なしに実行されます。

`<PR_NUMBER>` をレビューした pull request の番号に置き換えてから、別のプロンプトとして送信します。

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![3 段階の図: space-quiz の pull request がマージされ、GitHub Actions の Deploy website 実行が成功し、Build website、Upload artifact、Deploy to Pages の各ステップを経て、yourname.github.io/space-quiz/ で Space Quiz が公開されています。](../../../_images/first-steps-app-pages-deploy.svg)

## デプロイを確認する

1. GitHub Actions のデプロイ実行が成功するまで確認します。
2. 報告された URL を開き、Space Quiz が表示されることを確認します。

エージェントが Pages の有効化や pull request のマージを実行できない場合は、提示された手順に従ってください。デプロイが成功し、公開サイトが読み込まれるまで完了とはみなさないでください。

## まとめと次のステップ

Space Quiz を公開し、エージェントの報告に頼らずデプロイを確認しました。[レッスン 13: 振り返りと次のステップ][next-lesson]に進みます。

[next-lesson]: ../13-review/
