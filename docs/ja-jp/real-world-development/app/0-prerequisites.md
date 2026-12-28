---
title: "レッスン 0 - 前提条件"
description: "GitHub Copilot app のレッスンに備えて、Tailspin Toys プロジェクト用に Node.js をインストールし、テンプレートから自分用のリポジトリを作成します。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

GitHub Copilot app は、Copilot と GitHub の中心的なハブとなるデスクトップアプリです。issue や pull request にすばやくアクセスでき、GitHub Copilot を使って開発できます。このワークショップでは、GitHub Copilot app を使い、Astro で構築された Tailspin Toys アプリをローカルで更新します。始める前に、ローカルに Node.js がインストールされていることを確認し、Copilot app をインストールしましょう。

このレッスンでは、次のことを行います。

- プロジェクトのテストを自分のコンピューターで実行できるように Node.js をインストールします。
- テンプレートから自分用の Tailspin Toys プロジェクトを作成します。

## Node.js をインストールする

いくつかのレッスンでは、エージェントに機能を構築させ、Tailspin Toys のテストスイートをローカルで実行させます。プロジェクトで必要なランタイムは **[Node.js][nodejs]** だけです。現在の **LTS** リリースをインストールしてください。

すべてのプラットフォームで最も簡単なのは、公式インストーラーを使う方法です。

1. オペレーティングシステムで、Windows Terminal、macOS のターミナル、または普段使っているターミナルを開きます。
2. 次のコマンドを実行して、インストール済みの Node.js のバージョンを確認します。

    ```shell
    node --version
    npm --version
    ```

3. 両方のコマンドが成功し、Node.js がプロジェクトの README と `package.json` に記載された要件を満たしている場合は、次のセクションに進めます。

> [!TIP]
> Node.js がインストールされていない場合や、更新が必要な場合にのみ、以下の手順を行います。

4. [Node.js のダウンロードページ][node-download]を開きます。
5. 使用するオペレーティングシステム用の **LTS** ビルドをダウンロードします。
6. インストーラーを実行し、既定の設定を受け入れます。Windows では **Add to PATH** を選択したままにします。
7. インストール後、新しいターミナルウィンドウを開きます。
8. 新しいターミナルウィンドウで次を実行してインストールを確認します。

    ```bash
    node --version
    npm --version
    ```

9. インストール済みの Node.js と npm のバージョンが表示されます。

> [!IMPORTANT]
> Copilot app のエージェントも `node --version` と `npm --version` を実行できる必要があります。普段使っているターミナルで成功しても、アプリから利用できるとは限りません。Node.js のインストール後や PATH の変更後は、アプリを完全に終了して再起動してください。セッション内でコマンドが引き続き失敗する場合は、続行する前に[セッション環境のトラブルシューティング手順][session-environment]に従ってください。

> [!IMPORTANT]
> E2E チェックには、各 worktree にプロジェクトの依存関係と Playwright Chromium も必要です。worktree を準備する際は Tailspin Toys リポジトリの README に従い、インストール要求を承認する前に内容を確認してください。

## ラボのリポジトリをセットアップする

自分用の Tailspin Toys プロジェクトを使います。[テンプレートリポジトリ][template-repository]から今すぐ作成してください。新しいリポジトリにはラボに必要なファイルがすべて含まれています。アプリをインストールするときに接続します。

1. 新しいブラウザーウィンドウで、このラボの GitHub リポジトリ `https://github.com/github-samples/tailspin-toys` に移動します。
2. ラボのリポジトリページで **Use this template** ボタンを選択し、次に **Create a new repository** を選択して自分用のコピーを作成します。

    ![ドロップダウンから Create a new repository を選択した Use this template ボタン](../../../_images/app-0-use-template.png)

3. GitHub または Microsoft が主催するイベントでワークショップに参加している場合は、メンターの指示に従ってください。それ以外の場合は、GitHub Copilot を利用できる組織に新しいリポジトリを作成できます。

    ![github-samples/tailspin-toys がテンプレートに設定され、リポジトリ名が入力された Create a new repository フォーム](../../../_images/app-0-create-repository.png)

4. 作成したリポジトリのパス（**organization-or-user-name/repository-name**）を控えてください。このラボの後半で使います。

> [!NOTE]
> テンプレートからリポジトリを作成すると、GitHub issue のバックログが自動的に用意されます。ワークショップではこれらの issue に取り組むため、自分で登録する必要はありません。

ワークショップテンプレートの新しいコピーを使ってください。リポジトリには指示、アプリケーションコード、テスト、quality-checks スキル、既存の Canvas 拡張機能が含まれています。ワークショップではスキルをカスタマイズし、QA エージェントを作成します。古いコピーを使う場合は、必要なファイルがあるかファシリテーターに確認してください。

## まとめと次のステップ

セットアップが完了しました。このレッスンでは次のことを行いました。

- 自分のコンピューターでプロジェクトのビルドとテストを行うために Node.js をインストールしました。
- テンプレートから自分用の Tailspin Toys リポジトリを作成しました。

次は [GitHub Copilot app をインストール][next-lesson]し、作成したリポジトリを接続して、ワークスペースの使い方を確認します。

## リソース

- [Node.js をダウンロードする][node-download]
- [テンプレートからリポジトリを作成する][template-repository]
- [GitHub Copilot app について][about-copilot-app]

[next-lesson]: ../1-install-copilot-app/
[nodejs]: https://nodejs.org/
[node-download]: https://nodejs.org/en/download
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[session-environment]: ../3-agent-modes/#issue-からセッションを開始する
