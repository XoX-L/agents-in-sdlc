---
title: "レッスン 4 - issue を並行して進める"
description: "バックログを作成し、サイドパネルからチャットに issue を追加して、/diff で変更を確認し、worktree で 2 つ目のセッションを開始します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-09-28
---

バックログと実装のワークフローをターミナルで進め、独立した作業ごとに別のセッションを開きます。

このレッスンでは、次のことを行います。

- テーマを絞った GitHub issue を 3 つ作成します。
- サイドパネルからチャットに issue を追加して実装します。
- `/diff` で変更を確認します。
- 隔離された worktree で 2 つ目のセッションを開始します。

## バックログを作成する

次のプロンプトを送信します。

```plaintext
Review the space quiz and create three focused GitHub issues with clear titles, user-focused descriptions, and acceptance criteria. Do not implement them yet.
```

## このセッションで最初の issue に取り組む

1. <kbd>Left arrow</kbd> キーを押してサイドパネルを開き、<kbd>Tab</kbd> キーで **Issues** タブに移動します。
2. 最初の issue を選択し、<kbd>c</kbd> キーを押してコンテキストとしてチャットに追加します。最初に issue 全文を読むには、代わりに <kbd>Enter</kbd> キーを押します。
3. エージェントに issue の実装を依頼します。

![ターミナル内の Copilot CLI サイドパネル。Current、Sessions、Issues、Pull requests、Gists のタブのうち Issues が選択されています。space-quiz リポジトリの未完了 issue を絞り込む検索フィルターには「Add a score screen at the end of the quiz」という issue が 1 件表示されています。ヒントには Left arrow キーでパネルを開き、Tab でタブを移動することが示されています。下部には検索の slash、詳細の Enter、開く o、worktree の w、チャットの c、すべての項目の a が表示されています。](../../../_images/first-steps-cli-side-panel.svg)

サイドパネルの上部には各タブが並び、下部には選択中の項目に使えるキーが表示されます。

## `/diff` で変更を確認する

プロジェクトは公開済みなので、比較できる確実なバージョンがあります。`/diff` を使うと、公開済みバージョンからこの issue によって変更された内容だけを確認できます。レビューを依頼する前に行う作業です。

1. `/diff` を実行し、変更されたファイルをすべて読みます。
2. 問題があれば修正を依頼して、もう一度 `/diff` を実行します。
3. Git の状態を直接確認するときは、`!git status` または `!git diff` を実行します。

## 2 つ目の issue を並行して進める

1. もう一度サイドパネルを開き、**Sessions** タブに切り替えます。
2. 最初のセッションを維持したまま、2 つ目の issue 用に別のセッションを開始します。
3. 新しいセッションで `/worktree` を実行し、その場でブランチを切るのではなく隔離された worktree を作ります。2 つのセッションを互いに影響させず同時に実行できます。
4. <kbd>c</kbd> キーを押して、2 つ目の issue をセッションに追加します。
5. ここではセッションをそのままにします。次のレッスンでは、コードを書く前にこの issue の計画を立てます。

![/worktree を実行した後の Copilot CLI の表示。ブランチ issue-13-review-screen に worktree ../space-quiz-13 を作成し、このセッションはそこで作業するため main ブランチには影響しないと報告しています。](../../../_images/first-steps-cli-worktree.svg)

`/worktree` を実行すると、セッションは独自のブランチを持つ別のチェックアウトに移動するため、最初のセッションの作業を妨げません。

## まとめと次のステップ

最初の issue を実装して `/diff` で確認し、独自の worktree で 2 つ目のセッションを開始しました。[レッスン 5: 編集前に計画する][next-lesson]に進みます。

[next-lesson]: ../5-plan-mode/
