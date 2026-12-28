---
title: "レッスン 1 - ターミナルからクイズを作成する"
description: "Copilot CLI に詳細なリクエストを 1 つ送り Space Quiz 全体を作成し、テーマを絞った改善を 1 つ行います。"
authors:
  - jamesmontemagno
lastUpdated: 2026-09-28
---

詳細なリクエストを 1 つ送ってプロジェクト全体を作成し、エージェントの提案内容を承認する前に確認してから、小規模で範囲を絞った変更を加えます。

このレッスンでは、次のことを行います。

- `index.html` に依存関係のないクイズを作成します。
- セッションからブラウザーでクイズを開きます。
- テーマを絞った変更を 1 つ加えて検証します。

## クイズを作成する

Copilot CLI セッションで次のプロンプトを送信します。

```plaintext
Create a space exploration quiz with 10 questions, a progress bar, score counter, and colorful animated feedback (green for correct, red shake for wrong). Show a results screen with an emoji reaction at the end. Single index.html, no server or dependencies. Accessible, keyboard-navigable, and respects prefers-color-scheme.
```

1. 提案された計画を読み、ファイルの変更を承認します。
2. ブラウザーで `index.html` を開き、いくつかの問題に回答します。セッションから起動する場合、macOS では `!open index.html`、Windows では `!start index.html`、Linux では `!xdg-open index.html` を実行します。

## 小さな変更を加えて確認する

範囲を絞ったリクエストがどう動くか確認できるよう、改善を 1 つだけ依頼します。

```plaintext
The results screen feels flat. Give it a stronger sense of arrival: animate the score counting up and make the emoji reaction larger. Change nothing else.
```

1. ブラウザーでページを再読み込みし、最後までクイズに回答します。
2. まだ Git に何もないため、比較できる差分がないことを確認します。プロジェクトを公開した後は状況が変わります。

## まとめと次のステップ

クイズを作成し、範囲を絞ったリクエストで改善しました。[レッスン 2: プロジェクト指示を記録する][next-lesson]に進みます。

[next-lesson]: ../2-project-instructions/
