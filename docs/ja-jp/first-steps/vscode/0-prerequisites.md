---
title: "レッスン 0 - 前提条件とセットアップ"
description: "ワークショップの前提条件を確認し、VS Code で Copilot Chat を使えることを確かめ、GitHub Pull Requests and Issues 拡張機能を追加してモデルを選びます。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-05
---

Copilot をエディターで使いましょう。Copilot は VS Code に含まれているため、チャットのためにインストールするものはありません。GitHub 拡張機能を追加してから、空のフォルダーを開きます。

このレッスンでは、次のことを行います。

- ワークショップの前提条件を確認します。
- VS Code で Copilot Chat が応答することを確認します。
- GitHub Pull Requests and Issues 拡張機能をインストールします。
- 空のプロジェクトフォルダーを開いてモデルを選びます。

## 前提条件

必要なもの:

- GitHub アカウント。[GitHub アカウントを作成][github-signup]するか、既存のアカウントを使います。
- 有効な Copilot プラン。[Copilot Free または有料 Copilot プランを有効化][copilot-plans]してください。組織から Copilot を利用できる場合は、そのアカウントを使います。
- [Visual Studio Code][vscode]。
- [Git][git] がインストールされていること。ターミナルで `git --version` を実行して確認します。

> [!IMPORTANT]
> Copilot Free には pull request の Copilot コードレビューが含まれていません。[レッスン 8][review-lesson]のレビュー依頼には、[Copilot コードレビューへのアクセス][code-review]が必要です。利用できない場合は、そのレッスンにある手動レビューの代替手順に従ってください。

## VS Code をセットアップする

1. [VS Code][vscode] をインストールして GitHub にサインインします。Copilot と Copilot Chat は組み込まれているため、タイトルバーから **Chat** ビューを開き、応答することを確認します。
2. **Extensions** ビューを開き、公式の [GitHub Pull Requests and Issues][pr-extension] 拡張機能をインストールして、サイドバーに issue と pull request が表示されるようにします。
3. `space-quiz` という空のフォルダーを作成し、**File** > **Open Folder** を選択して開きます。
4. **Chat** ビューのモデルピッカーで、次のセクションの優先順位に従ってモデルを選びます。

## モデルを選ぶ

利用可能な最初の選択肢を選びます。

1. **GPT-6-Luna**（推奨）。
2. バランスの取れた代替として **Auto**。
3. [利用可能なモデルの一覧][active-models]にある任意のモデル。

利用可能なモデルは、プラン、組織のポリシー、製品のバージョンによって異なります。

## まとめと次のステップ

Copilot Chat、GitHub 拡張機能、空の `space-quiz` フォルダーを備えた VS Code を準備できました。[レッスン 1: ワークスペースで構築する][next-lesson]に進みます。

[github-signup]: https://github.com/signup
[copilot-plans]: https://github.com/features/copilot/plans
[vscode]: https://code.visualstudio.com/
[git]: https://git-scm.com/downloads
[pr-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.vscode-pull-request-github
[active-models]: https://docs.github.com/copilot/reference/copilot-billing/models-and-pricing
[review-lesson]: ../8-review-and-merge/
[code-review]: https://docs.github.com/copilot/concepts/agents/code-review
[next-lesson]: ../1-build-and-polish/
