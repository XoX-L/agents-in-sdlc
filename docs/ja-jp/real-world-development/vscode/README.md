---
slug: ja-jp/real-world-development/vscode
title: "Visual Studio Code"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

VS Code の **[GitHub Copilot Chat](https://code.visualstudio.com/docs/copilot/chat/copilot-chat)** を使うと、普段使っているコードエディターで GitHub Copilot を利用できます。Visual Studio Code と GitHub Codespaces で Copilot Chat の agent mode を使い、MCP 経由で外部ツールに接続し、カスタムエージェントを活用します。IDE を離れる必要はありません。Copilot はファイル、ターミナル、問題の全体を確認できます。

まずカスタム指示を追加し、Copilot がそれに従うことを確認します。次に agent mode を使い、UI、データレイヤー、テストにわたるフィルター機能を構築します。続いて Playwright MCP サーバーに接続し、Copilot にブラウザーを操作させて機能をテストしてから pull request を作成します。最後にアクセシビリティ作業向けのカスタムエージェントを確認して使い、エディターを離れずに Copilot の変更を監視、誘導し、改善します。

## 演習

| 演習 | トピック | 説明 |
|----------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | リポジトリと Codespace を作成します |
| [1. カスタム指示][ex1] | コンテキスト | VS Code でカスタム指示を追加して確認します |
| [2. Agent Mode][ex2] | コード生成 | agent mode でフィルター機能を構築します |
| [3. Playwright を使った MCP][ex3] | 外部ツール | Playwright MCP サーバーを使ってブラウザーで機能をテストします |
| [4. カスタムエージェント][ex4] | 専門エージェント | カスタムエージェントを確認して使います |
| [5. エージェントを管理する][ex5] | 監視 | エージェントセッションを監視して誘導します |
| [6. 反復して改善する][ex6] | レビュー | ローカルで Copilot の作業をレビューし、次のステップを選びます |
| [任意: Foundry を組み込む][foundry-toolkit] | AI エージェント | VS Code と Foundry Toolkit でモデルを準備し、エージェントをデプロイして、3 つのモジュールを通してサイトに接続します |

## 前提条件

このワークショップに参加する前に、以下を確認してください。

- [ ] 有効な **Copilot Student、Pro、Pro+、Business、Enterprise** プランを利用できる GitHub アカウント
- [ ] GitHub Codespaces へのアクセス

> [!TIP]
> 有料プランを利用していない場合でも、学生認証を受けた方は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使うエージェント、MCP、コードレビュー、Copilot CLI の機能が含まれているため、どのハーネスでも完了できます。

[callout-student-plan-education]: https://github.com/education/students

## はじめに

**[演習 0: 前提条件から開始する →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-agent-mode/
[ex3]: 3-mcp/
[ex4]: 4-custom-agents/
[ex5]: 5-managing-agents/
[ex6]: 6-iterating/
[foundry-toolkit]: 7-foundry-toolkit/
