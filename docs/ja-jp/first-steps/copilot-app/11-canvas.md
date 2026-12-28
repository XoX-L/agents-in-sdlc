---
title: "レッスン 11 - Canvas を試す"
description: "Repository Issues Kanban Canvas をインストールし、issue カードからセッションを開始します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

**Canvas** は、自分とエージェントが同じ計画、ボード、チェックリスト、ダッシュボードを双方向に更新できる共有スペースです。リポジトリの issue を視覚的なワークフローに変換する Kanban Canvas を試しましょう。

このレッスンでは、次のことを行います。

- Canvas 拡張機能をインストールします。
- Canvas を Space Quiz リポジトリに接続します。
- issue を進行中の作業に移します。
- issue から作成されたセッションを確認します。

## Repository Issues Kanban Canvas をインストールする

1. [Canvas 拡張機能ギャラリー][canvas-gallery]を表示します。
2. [Repository Issues Kanban 拡張機能][kanban-extension]を開きます。
3. **Install in GitHub Copilot app** を選択し、インストールを承認します。
4. アプリで **Customize**、**Canvas** の順に開きます。
5. 拡張機能がインストールされていることを確認します。

## Canvas から作業を開始する

1. Canvas の **New session** を選択します。
2. `space-quiz` プロジェクトを選びます。
3. issue ボードを確認します。
4. issue カードを進行中の作業レーンに移します。
5. 自動生成されたセッションを開きます。
6. 選択した issue がセッションのコンテキストに含まれていることを確認します。

![Backlog、Plan、Ready、Implement の各レーンがある Repository Issues Kanban Canvas。issue 13「Review screen」を Backlog から Plan にドラッグ中で、issue 12「Per-question timer」は Backlog に残っています。](../../../_images/first-steps-app-canvas-kanban.svg)

カードをレーンにドロップすると、issue が読み込まれた新しいセッションに Canvas から引き継がれます。

> [!NOTE]
> 現在の Repository Issues Kanban 拡張機能では、ポインターを使ったドラッグ＆ドロップでカードを移動します。この操作ができない場合は、ボード上で issue 番号を確認し、**Issues** から issue を開いて **New session** を選択してください。カードを移動しなくても、同じく issue に基づいたセッションを作成できます。

Canvas を使うと、issue に基づいた状態を保ちながら、視覚的に作業を選択して開始できます。

## まとめと次のステップ

共有の視覚的なスペースからエージェントセッションを開始しました。[レッスン 12: GitHub Pages でサイトをデプロイする][next-lesson]に進みます。

[canvas-gallery]: https://awesome-copilot.github.com/extensions/
[kanban-extension]: https://awesome-copilot.github.com/extension/accessibility-kanban/
[next-lesson]: ../12-deploy-pages/
