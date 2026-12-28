---
slug: ja-jp/real-world-development/app
title: "GitHub Copilot app"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app](https://docs.github.com/copilot/concepts/agents/github-copilot-app)** は Copilot CLI を基盤としたデスクトップアプリケーションです。エージェントによる開発を、集中して作業できる単一のワークスペースにまとめます。複数のエージェントセッション、切り替え可能なセッションモード、共有 Canvas、GitHub issue と pull request のネイティブな管理機能を備えています。さらに **Agent Merge** は、rebase、レビューコメント、継続的インテグレーション (CI) の修正、マージを通じて pull request を進行させます。

このワークショップでは、Tailspin Toys の一連のワークフローに沿って進めます。

1. プロジェクトを準備し、アプリをインストールして、リポジトリに接続し、ワークスペースと用意されたバックログを確認します。
2. 星評価の変更に取り組み、ブラウザーで確認して、最初の pull request (PR) を手動でマージします。
3. フィルターの issue から始め、**Plan** モードで方針を定め、**Autopilot** モードで構築してから、**Interactive** モードでレビューします。
4. リポジトリの指示を更新し、フィルターの作業に適用します。
5. 既存の `quality-checks` スキルをカスタマイズして、プロジェクトのチェックを実行します。
6. Playwright Model Context Protocol (MCP) サーバーを追加し、ブラウザーでフィルターを確認します。
7. 品質保証 (QA) カスタムエージェントを作成して使い、要件、テスト範囲、検証の証拠を確認します。
8. フィルターの変更全体をレビューし、2 つ目の PR で Agent Merge を使います。
9. Canvas が利用できるか確認し、Database Explorer を使った後、リポジトリを参照するトリアージ Canvas を作成してテストします。必要な機能を利用できない場合は、ブロッカーを記録し、読み取り専用の代替手段を使うか、まとめに進みます。

内容を絞るため、PR は 2 つ作成します。1 つ目は星評価、2 つ目は指示の更新、スキルの更新、QA プロファイル、テストを含むフィルターの変更です。それぞれ、最新の `main` から開始します。フィルターと品質のワークフローでは、1 つのセッション、worktree、ブランチを共有するため、各ツールを試しながら作業を積み重ねられます。最後の Canvas 演習はそのセッション内で行い、PR ワークフローを繰り返さずに共有スペースの作成とテストに集中します。

## レッスン

| レッスン | トピック | 説明 |
|--------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | Node.js をインストールし、自分用の Tailspin Toys プロジェクトを作成します |
| [1. Copilot app をインストールする][ex1] | セットアップ | アプリをインストールしてプロジェクトに接続し、ワークスペースを確認します |
| [2. 星評価を追加する: 小さな改善][ex2] | 最初の変更 | 既存の評価と null の場合の代替表示を行い、PR 1 をマージします |
| [3. エージェントモード: Plan と Autopilot][ex3] | エージェントモード | issue に基づいて機能を計画し、Autopilot で構築して、Interactive モードでレビューします |
| [4. カスタム指示で Copilot を導く][ex4] | コンテキスト | 指示を確認、更新し、フィルターの作業に適用します |
| [5. quality-checks スキルをカスタマイズして使う][ex5] | 繰り返し可能なチェック | 既存のスキルを確認し、レポート形式を変更して実行します |
| [6. Playwright MCP で機能を検証する][ex6] | ブラウザーでの確認 | Customize から MCP を構成し、フィルターの動作を確認します |
| [7. QA エージェントを作成して使う][ex7] | 要件とテスト範囲 | 専門家プロファイルを作成して選択し、最終検証の証拠を集めます |
| [8. 機能の PR を作成してマージする][ex8] | レビューとマージ | フィルター、指示、スキル、QA プロファイル、テストをレビューし、2 つ目の PR で Agent Merge を使います |
| [9. Canvas を確認して作成する][ex9] | コラボレーション | Database Explorer を使い、リポジトリを参照するトリアージ Canvas を作成してテストします |
| [10. 振り返りと次のステップ][ex10] | まとめ | ワークフロー、成果物、関連リソースを振り返ります |

## 前提条件

このワークショップに参加する前に、以下を確認してください。

- [ ] 有効な **Copilot Student、Pro、Pro+、Business、Enterprise** プランを利用できる GitHub アカウント
- [ ] **macOS、Linux、Windows** を実行するコンピューター
- [ ] コンピューターに [Git をインストール][install-git]していること

> [!TIP]
> 有料プランを利用していない場合でも、学生認証を受けた方は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使うエージェント、MCP、コードレビュー、Copilot CLI の機能が含まれているため、どのハーネスでも完了できます。

> [!NOTE]
> Copilot app は Codespace ではなく自分のコンピューターで動作します。そのため、[前提条件の演習][ex0]では、アプリをインストールする前に Node.js をインストールしてプロジェクトのコピーを作成します。

> [!NOTE]
> Copilot Business または Copilot Enterprise を利用する場合、管理者が **GitHub Copilot app** ポリシーを有効にしている必要があります。これは Copilot CLI のポリシーとは別です。

## はじめに

**[前提条件から開始する →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-app/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-canvases/
[ex10]: 10-review/
[install-git]: https://github.com/git-guides/install-git
[callout-student-plan-education]: https://github.com/education/students
