---
title: "レッスン 0 - 前提条件とセットアップ"
description: "ワークショップの前提条件を確認し、GitHub Copilot CLI をインストールしてサインインし、空のプロジェクトフォルダーからモデルを選びます。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-05
---

ターミナルでエージェントを使いましょう。必要なものがそろっていることを確認し、GitHub Copilot CLI をインストールしてサインインし、空のフォルダーから最初のリクエストを送る準備をします。

このレッスンでは、次のことを行います。

- ワークショップの前提条件を確認します。
- GitHub Copilot CLI をインストールしてサインインします。
- プロジェクトフォルダーを作成して信頼します。
- セッションで使うモデルを選びます。

## 前提条件

必要なもの:

- GitHub アカウント。[GitHub アカウントを作成][github-signup]するか、既存のアカウントを使います。
- 有効な Copilot プラン。[Copilot Free または有料 Copilot プランを有効化][copilot-plans]してください。組織から Copilot を利用できる場合は、そのアカウントを使います。
- [Git][git] がインストールされていること。`git --version` を実行して確認します。
- macOS、Windows、Linux を実行するコンピューター。

[GitHub CLI][gh-cli] (`gh`) は任意ですが、エージェントにリポジトリや pull request を作成させられるので、インストールをお勧めします。

> [!NOTE]
> Copilot Business または Copilot Enterprise を使う場合、エージェントセッションを利用するには管理者が **Copilot CLI** ポリシーを有効にする必要があります。

## CLI をセットアップする

1. お使いのプラットフォーム用の [GitHub Copilot CLI][install-cli] をインストールします。
2. プロジェクトフォルダーを作成して、その中に移動します。

   ```bash
   mkdir space-quiz && cd space-quiz
   ```

3. `copilot` を実行してサインインし、プロンプトが表示されたらフォルダーを信頼します。
4. `/model` を実行し、次のセクションの優先順位に従ってモデルを選びます。
5. まだインストールしていない場合は、任意で [GitHub CLI][gh-cli] をインストールします。

![space-quiz というタイトルのターミナルウィンドウに表示された Copilot CLI。フォルダー内のファイルを信頼するか尋ねており、「Yes, proceed」が選択されています。このセッションのモデル選択に /model、スラッシュコマンド一覧に /help を使うよう案内し、プロンプト行には Create a space exploration quiz と表示されています。](../../../_images/first-steps-cli-welcome.svg)

CLI を起動すると、ファイルを信頼するかどうかの確認と、`/model` などの開始用コマンドが表示されます。

> [!TIP]
> いつでも `/` を入力すると利用可能なコマンドを一覧できます。完全なリファレンスを見るには `/help` を実行します。

## モデルを選ぶ

`/model` を実行するときは、次の優先順位で利用可能な最初のモデルを選びます。

1. **GPT-6-Luna**（推奨）。
2. バランスの取れた代替として **Auto**。
3. [利用可能なモデルの一覧][active-models]にある任意のモデル。

利用可能なモデルは、プラン、組織のポリシー、製品のバージョンによって異なります。

## まとめと次のステップ

Copilot CLI をインストールしてサインインし、空の `space-quiz` フォルダーで起動しました。[レッスン 1: ターミナルからクイズを作成する][next-lesson]に進みます。

[github-signup]: https://github.com/signup
[copilot-plans]: https://github.com/features/copilot/plans
[git]: https://git-scm.com/downloads
[gh-cli]: https://cli.github.com/
[install-cli]: https://docs.github.com/copilot/how-tos/set-up/install-copilot-cli
[active-models]: https://docs.github.com/copilot/reference/copilot-billing/models-and-pricing
[next-lesson]: ../1-build/
