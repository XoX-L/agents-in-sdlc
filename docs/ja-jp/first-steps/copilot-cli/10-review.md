---
title: "レッスン 10 - 振り返りと次のステップ"
description: "Copilot CLI のワークフローを振り返り、学習を続けるためのリソースを確認します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-09-28
---

ターミナル中心のワークフローを完了しました。クイズを作成して差分を確認し、公開し、セッションを並行して実行し、編集前に計画し、セッションを再開し、pull request をマージして、新しい作業を委任しました。

## 完了したこと

次のことを行いました。

- Copilot CLI をインストールし、`/model` でモデルを選びました。
- プロンプト 1 つでクイズを作成して改善しました。
- `/init` でプロジェクトのルールを記録しました。
- プロンプトまたは手動でプロジェクトを公開しました。
- サイドパネルからチャットに issue を追加し、`/diff` で変更をレビューしました。
- `/worktree` を使って独自の worktree で 2 つ目のセッションを実行しました。
- コードを変更する前に `/plan` で 2 つ目の issue を計画しました。
- `/context` と `/clear` でコンテキストを確認して管理しました。
- `copilot --resume` と `/resume` でセッションを再開しました。
- `/pr create` と `/pr agentmerge` で pull request を作成してマージしました。
- `/delegate` で新機能を委任しました。

## さらに学ぶ

- [macOS、Windows、Linux に Copilot CLI をインストールする][install-cli]
- [Copilot CLI とスラッシュコマンド、フラグについて学ぶ][about-cli]
- [リポジトリと pull request に GitHub CLI を使う][gh-cli]
- [Git をインストールする][git]
- [実際のコードに適したプロンプトのベストプラクティスを学ぶ][best-practices]
- [Copilot のプランを比較する][copilot-plans]

同じ Space Quiz を別の方法で進めるには、[GitHub Copilot app のはじめの一歩ワークショップ][first-steps-app]または [Visual Studio Code のはじめの一歩ワークショップ][first-steps-vscode]に取り組みましょう。完全なアプリケーションとチームのバックログを使った、さらに詳しいシナリオに取り組む場合は、[実践的な GitHub Copilot CLI ワークショップ][real-world-cli]に進んでください。

[install-cli]: https://docs.github.com/copilot/how-tos/set-up/install-copilot-cli
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[gh-cli]: https://cli.github.com/
[git]: https://git-scm.com/downloads
[best-practices]: https://docs.github.com/copilot/get-started/best-practices
[copilot-plans]: https://github.com/features/copilot/plans
[first-steps-app]: ../../copilot-app/
[first-steps-vscode]: ../../vscode/
[real-world-cli]: ../../../real-world-development/cli/
