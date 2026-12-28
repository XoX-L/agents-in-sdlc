---
title: "レッスン 1 - GitHub Copilot app をインストールする"
description: "GitHub Copilot app をインストールし、テンプレートから作成したリポジトリを接続して、ワークスペースの使い方と簡単なチャットを試します。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app][about-copilot-app]** は、エージェント型開発のためのデスクトップアプリケーションです。GitHub Copilot CLI を基盤として GitHub とネイティブに連携するため、リポジトリ、ブランチ、CI パイプラインをすぐに利用できます。自分だけで作業するのではなく、それぞれ独立したワークスペースを持つ複数のエージェントを並行して指示するワークフローや、反復作業の自動化に適しています。Node.js のインストールとプロジェクトのコピーができたので、次はアプリをインストールしてリポジトリを接続します。

このレッスンでは、次のことを行います。

- GitHub Copilot app をインストールしてサインインします。
- GitHub リポジトリから自分のプロジェクトをアプリに追加します。
- テンプレートで用意されたバックログなど、ワークスペースの使い方を確認します。
- アプリについて質問するために簡単なチャットを試します。

## シナリオ

チームでは増え続けるバックログに取り組むため、AI エージェントを導入しています。Copilot app を使うと、issue の選択、エージェントの実行、変更のレビュー、pull request のマージを 1 か所から指示できます。このレッスンでは、アプリをインストールして接続し、プロジェクトについて会話を始める方法を学びます。

> [!NOTE]
> 対象の Copilot プランが必要です。Copilot Free、Copilot Student、または有料プラン（Pro、Pro+、Business、Enterprise）が対象です。Copilot Business または Copilot Enterprise を使う場合、管理者が **GitHub Copilot app** ポリシーを有効にしている必要があります。

## GitHub Copilot app をインストールして設定する

GitHub Copilot app を使うには、まずインストールします。Windows、macOS、Linux 用のバージョンがあります。アプリをインストールして認証し、Tailspin Toys リポジトリを追加しましょう。

1. ブラウザーで [GitHub Copilot app のランディングページ][download-app]を開きます。
2. 使用するプラットフォーム用のアプリをダウンロードし、ランディングページの手順に従ってインストールします。
3. インストール後、アプリを開きます。
4. **Sign in to GitHub** を選択し、GitHub.com または GHE.com アカウントでサインインします。データ所在地を指定して GitHub Enterprise Cloud を使う場合は、**GitHub Enterprise Cloud** を選択し、プロンプトが表示されたら `*.ghe.com` のホスト名を入力します。

   GitHub Enterprise Server を使う場合は、まずクラウドアカウントでオンボーディングを完了します。その後、**Settings** を開き、**Accounts**、**Add account** の順に選択して **GitHub Enterprise Server** を選びます。[Enterprise Server のサインインガイド][ghes-sign-in]にあるように、ブラウザーでアプリを承認する手順に従ってください。

5. オンボーディングでリポジトリを選べる場合は、テンプレートから作成した Tailspin Toys リポジトリを選択します。リポジトリの選択をスキップして、オンボーディング後に追加することもできます。
6. プロンプトが表示されたらテーマを選び、オンボーディングを完了します。
7. サイドバーの **Sessions** の下にリポジトリが表示されているか確認します。すでに表示されている場合は、再度追加する必要はありません。
8. リポジトリがまだ接続されていない場合は、**Sessions** の横にある **+** を選択して新しいセッションを作成し、**Add GitHub repository** を選びます。前提条件のレッスンで控えた所有者名とリポジトリ名を使います。
9. サイドバーにリポジトリが表示されていることを確認します。このレイアウトでは、`tailspin-toys` などのリポジトリフォルダーが **Sessions** の下にまとめられ、それぞれの下に個別のセッションが表示されます。

## ワークスペースの使い方を確認する

プロジェクトを接続したら、アプリの使い方を確認しましょう。サイドバーではすべての機能がいくつかの領域に整理されています。

- **New** - 新しいチャットセッションを開始します。
- **Pull requests** - アプリの GitHub ネイティブ連携から pull request を確認できます。アプリを離れずに pull request の表示と絞り込み、CI 状態の確認、レビューを行えます。
- **Issues** - issue を表示できます。issue の表示と絞り込みや、issue からセッションの開始を行えます。
- **Automations** — 保存したエージェントタスクをスケジュールまたはオンデマンドで実行します。ToDo リスト、定期的なプロジェクト保守、手間のかかる作業の委任に便利です。まとめでは次のステップとして紹介しますが、別の演習はありません。
- **Customize** - MCP サーバー、プラグイン、スキルなどを追加して Copilot app の機能を拡張します。ここでは Playwright MCP を設定します。
- **Chats** — ブランチや独自のワークスペースが必要ない質問やブレインストーミング向けの軽い会話です。最初のチャットを始めると表示されます。まだ表示されていない場合は、**Sessions** の横にある **+** を選択して最初のチャットを開始します。
- **Sessions** — リポジトリフォルダーと、そのエージェントセッションをまとめます。`tailspin-toys` などのリポジトリ名を選択するとリポジトリビューが開き、その下のセッションを選択すると会話に戻ります。セッションはそれぞれ独立したワークスペースで実行されるため、変更を衝突させずに複数を同時に実行できます。最初のセッションは星評価の追加で開始します。

ワークショップを進めながら、ワークスペースの機能を見ていきましょう。

> [!TIP]
> 迷ったら Copilot に質問してください。操作方法が分からない場合や、特定の作業が可能か分からない場合に、Copilot が案内してくれます。

### 用意されたバックログを確認する

バックログのないプロジェクトはほとんどありません。Tailspin Toys も同じです。テンプレートの作成時に用意されたバックログを確認しましょう。

1. サイドバーの **Sessions** で、個別のセッションではなく Tailspin Toys のリポジトリフォルダーを選択します。次に、リポジトリの上部ナビゲーションで **Issues** を選択します。
2. issue 番号を決めつけず、タイトルで次の issue を探します。

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. issue を選択して詳細を読みます。それぞれの issue からエージェントセッションを開始できます。簡単な変更を完了した後、フィルターの issue から作業を始めます。

> [!NOTE]
> **Issues** と **Pull requests** の一覧には、Copilot app に追加したリポジトリの項目だけが自動的に表示されます。他のリポジトリの作業項目も確認する場合は、そのリポジトリをアプリに追加してください。

## 簡単なチャットを試す

アプリの使い方に慣れるには、*アプリ自体*について質問するのがおすすめです。その用途に適しているのが**簡単なチャット**です。簡単なチャットではブランチや worktree を作らずに質問やブレインストーミングを行えます。セッションを作成する必要がないため、気軽な質問にぴったりです。

1. サイドバーで **Chats** の横にある **+** を選択して新しいチャットを開きます。まだ **Chats** が表示されていない場合は、**Sessions** の横の **+** を選択して最初のチャットを開始します。その後 **Chats** が表示されます。
2. アプリ自身のセッションの仕組みについて質問します。

   ```plaintext
   How does the GitHub Copilot app use worktrees?
   ```

3. 会話ビューで回答を読みます。各セッションが独立した Git worktree で実行されるため、変更を衝突させずに複数のエージェントを並行して実行できることがわかります。会話は続けられます。また、いつでも新しいチャットを開始できます。

## まとめと次のステップ

おめでとうございます。GitHub Copilot app をインストールし、プロジェクトを接続して、ワークスペースを確認しました。次のことを学びました。

- アプリをインストールして GitHub にサインインする。
- GitHub リポジトリからプロジェクトを追加する。
- ワークスペースの使い方を確認し、**Issues** で用意されたバックログを探す。
- 簡単なチャットで気軽な質問をする。

次は[最初のエージェントセッションを開始][next-lesson]し、ゲームカードに星評価を表示します。

## リソース

- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app を使い始める][getting-started]
- [GitHub Copilot app でエージェントセッションを操作する][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
