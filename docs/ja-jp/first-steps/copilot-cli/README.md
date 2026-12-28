---
title: "GitHub Copilot CLI のはじめの一歩"
description: "Space Quiz を作成して公開しながら、GitHub Copilot CLI をターミナル中心のワークフローで体験します。"
slug: ja-jp/first-steps/copilot-cli
authors:
  - jamesmontemagno
lastUpdated: 2026-10-05
---

GitHub Copilot CLI を初心者向けのハンズオンで体験しましょう。空のフォルダーからカラフルな Space Quiz を作り、ターミナル中心のワークフローを学びます。Git に変更を書き込む前に構築して差分を確認し、セッションを並行して実行し、編集前に計画してから、シェルを離れずに pull request を作成してマージします。

所要時間は約 60～90 分です。プロジェクトは実行時依存関係のない単一の HTML ファイルを使用するため、CLI とエージェント型ワークフローの学習に集中できます。

> [!NOTE]
> このワークショップは [James Montemagno][james] が作成し、[First Steps with GitHub Copilot][source-lab] をもとに編集しています。元のコンテンツは [MIT License][source-license] のもとで公開されています。

## レッスン

| レッスン | トピック | 内容 |
| ------ | ----- | ---------------- |
| [0. 前提条件とセットアップ][lesson-0] | セットアップ | 前提条件を確認し、Copilot CLI をインストールしてサインインし、モデルを選びます |
| [1. クイズを作成する][lesson-1] | 構築 | ターミナルからクイズを作り、1 つの変更に絞って作業します |
| [2. プロジェクト指示を記録する][lesson-2] | 指示 | `/init` を使ってエージェント指示を生成し、調整します |
| [3. プロジェクトを公開する][lesson-3] | 公開 | プロンプトまたは手動で初期化、コミット、公開します |
| [4. issue を並行して進める][lesson-4] | 実装 | バックログを作成してチャットに issue を追加し、`/diff` で確認して、worktree で 2 つ目のセッションを開始します |
| [5. 編集前に計画する][lesson-5] | 計画 | `/plan` を使って 2 つ目の issue に取り組む方針を決めます |
| [6. エージェントに見える範囲を把握する][lesson-6] | コンテキスト | `/context` と `/clear` でコンテキストを確認し、リセットします |
| [7. セッションを再開してリモートで使う][lesson-7] | 再開 | `/resume` でセッションを離れて再開し、任意で `/remote` を使って別のデバイスからローカルセッションを確認します |
| [8. 作成、レビュー、マージ][lesson-8] | レビュー | `/pr create` と `/pr agentmerge` で pull request を作成し、マージします |
| [9. 作業を委任する][lesson-9] | 委任 | 新機能を `/delegate` に任せ、クラウドセッションを確認します |
| [10. 振り返りと次のステップ][lesson-10] | 振り返り | ワークフローを振り返り、学習を続けます |

## はじめに

[レッスン 0: 前提条件とセットアップを開始する][lesson-0]。

[james]: https://github.com/jamesmontemagno
[source-lab]: https://github.com/jamesmontemagno/first-steps-with-github-copilot
[source-license]: https://github.com/jamesmontemagno/first-steps-with-github-copilot/blob/main/LICENSE
[lesson-0]: 0-prerequisites/
[lesson-1]: 1-build/
[lesson-2]: 2-project-instructions/
[lesson-3]: 3-publish/
[lesson-4]: 4-issues-and-sessions/
[lesson-5]: 5-plan-mode/
[lesson-6]: 6-context/
[lesson-7]: 7-resume-and-remote/
[lesson-8]: 8-pull-request/
[lesson-9]: 9-delegate/
[lesson-10]: 10-review/
