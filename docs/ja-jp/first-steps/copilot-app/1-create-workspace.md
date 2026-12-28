---
title: "レッスン 1 - Space Quiz のワークスペースを作成する"
description: "空のフォルダーで Space Quiz 用のローカル Interactive セッションを開始します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-09-28
---

Space Quiz 用のローカルワークスペースを作成し、エージェントが作業を始めた後も自分で進行を管理できるセッションを設定します。

このレッスンでは、次のことを行います。

- 空のローカルフォルダーを開きます。
- Interactive エージェントセッションを開始します。
- 最初のプロンプトを送信する前に、フォルダー、モード、モデルを確認します。

## ワークスペースを作成する

1. GitHub Copilot app を開き、サインインしていることを確認します。
2. **New**、**Open folder** の順に選択し、`space-quiz` という空のフォルダーを選びます。フォルダーがない場合は先に作成します。
3. セッションモードを **Interactive** に設定します。
4. [レッスン 0 のモデル優先順位][model-order]に従って、使用するモデルを選びます。
5. **Create** を選択します。セッションが開き、最初のプロンプトを待つ状態になります。

![プロンプトボックス、Interactive モード、Auto モデル、Default エージェントの選択欄と、Local main ブランチ上の space-quiz フォルダーが表示された Copilot app の New 画面。](../../../_images/first-steps-app-new-session.svg)

**New** 画面では、最初のプロンプトを入力する前にフォルダー、モード、エージェントを設定します。Interactive セッションでは作業を指示し、エージェントがプロジェクトを構築する各段階を確認できます。

## まとめと次のステップ

空の Space Quiz ワークスペースを用意できました。[レッスン 2: クイズを作成して仕上げる][next-lesson]に進みます。

[model-order]: ../0-prerequisites/#モデルを選ぶ
[next-lesson]: ../2-build-and-polish/
