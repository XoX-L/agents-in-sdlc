---
title: "レッスン 0 - 前提条件とセットアップ"
description: "ワークショップの前提条件を確認し、GitHub Copilot app をインストールして、ワークスペースの使い方を確認します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-05
---

Space Quiz を作成する前に、必要なものがそろっていることを確認し、GitHub Copilot app をインストールして、ワークスペースの使い方を確認します。

このレッスンでは、次のことを行います。

- ワークショップの前提条件を確認します。
- GitHub Copilot app をインストールしてサインインします。
- セッションで使うモデルを選びます。
- アプリの主な作業領域を確認します。
- 簡単なチャットを試します。

## 前提条件

必要なもの:

- GitHub アカウント。[GitHub アカウントを作成][github-signup]するか、既存のアカウントを使います。
- 有効な Copilot プラン。[Copilot Free または有料 Copilot プランを有効化][copilot-plans]してください。組織から Copilot を利用できる場合は、そのアカウントを使います。
- macOS、Windows、Linux を実行するコンピューター。

> [!IMPORTANT]
> Copilot Free には pull request の Copilot コードレビューが含まれていません。[レッスン 8][review-lesson]のレビュー依頼には、[Copilot コードレビューへのアクセス][code-review]が必要です。利用できない場合は、そのレッスンにある手動レビューの代替手順に従ってください。

アプリには Git が同梱されているため、ほかにインストールするものはありません。

> [!NOTE]
> Copilot Business または Copilot Enterprise を使う場合、エージェントセッションを利用するには管理者が **Copilot CLI** ポリシーを有効にする必要があります。

## アプリをインストールして設定する

1. お使いのオペレーティングシステム用の [GitHub Copilot app][download-app] をダウンロードしてインストールします。
2. アプリを開きます。
3. **Sign in to GitHub** を選択して認証します。
4. テーマを選択し、**Finish** を選択します。

## モデルを選ぶ

モデルを選ぶときは、次の優先順位で利用可能な最初の選択肢を選びます。

1. **GPT-6-Luna**（推奨）。
2. バランスの取れた代替として **Auto**。
3. [利用可能なモデルの一覧][active-models]にある任意のモデル。

利用可能なモデルは、プラン、組織のポリシー、製品のバージョンによって異なります。

## アプリの画面を確認する

アプリには開発ワークフローに必要な機能がまとめられています。

- **New**: プロジェクトのセッションを開始するか、簡単な質問には **Chat** を選択します。
- **Pull requests**: すべてのリポジトリにまたがる pull request をレビューし、追跡します。
- **Issues**: 自分に割り当てられた issue、自分が作成した issue、自分へのメンションがある issue を確認します。
- **Automations**: リポジトリで繰り返すエージェント作業をスケジュールします。
- **Customize**: テーマとモデルを変更し、Canvas 拡張機能を管理します。
- **Projects**: リポジトリを開き、それぞれの下にあるセッションを確認します。

## 簡単なチャットを試す

質問するだけなら、ワークスペースは必要ありません。**New** からプロジェクトではなく **Chat** を選びます。チャットにはリポジトリが接続されず、ファイルも編集できないため、質問や説明の依頼をしたり、実際のセッションを始める前に方針を考えたりするのに最適です。

チャットで次のプロンプトを送信します。

```plaintext
How does the GitHub Copilot app use worktrees?
```

## まとめと次のステップ

前提条件を確認し、アプリをインストールしてモデルを選び、主な作業領域を確認しました。[レッスン 1: Space Quiz のワークスペースを作成する][next-lesson]に進みます。

[github-signup]: https://github.com/signup
[copilot-plans]: https://github.com/features/copilot/plans
[download-app]: https://gh.io/app
[active-models]: https://docs.github.com/copilot/reference/copilot-billing/models-and-pricing
[review-lesson]: ../8-review-loop/
[code-review]: https://docs.github.com/copilot/concepts/agents/code-review
[next-lesson]: ../1-create-workspace/
