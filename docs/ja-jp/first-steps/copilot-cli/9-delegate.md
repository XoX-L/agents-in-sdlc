---
title: "レッスン 9 - ワークフローに慣れたら作業を委任する"
description: "/delegate に Space Quiz の新機能を任せ、実行中は作業を続けて、CLI からクラウドセッションを確認します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-05
---

機能をリリースできました。望ましい結果がどのようなものか分かったので、新しいアイデアを目の前で処理させるのではなく、並行して進めてみましょう。このレッスンでは、完了したプレイ結果を投稿できるカードにする **共有可能なミッションレポート** を委任します。

このレッスンでは、次のことを行います。

- `/delegate` で新機能を委任します。
- 委任した作業が進行中でも、メインのセッションで作業を続けます。
- 委任の結果を受け入れる前に比較します。

> [!NOTE]
> `/delegate` とクラウドセッションには、対象となる有料 Copilot プランが必要です。Business と Enterprise では、管理者による有効化も必要な場合があります。

## 新機能を委任する

`/delegate` を実行し、次のタスクを渡します。

```plaintext
Delegate this: add a shareable mission report to the space quiz. At the end of a run, generate a compact summary card with the score, a rank title based on the percentage, and the slowest question. Add a Copy result button that puts a short plain-text version on the clipboard. Keep it in the single index.html with no dependencies, keep it keyboard accessible, and report back with what changed.
```

1. 委任したタスクの実行中はメインセッションで作業を続けます。
2. 受け入れる前に、委任の結果と自分のセッションの内容を比較します。
3. 仕様が明確で規模が大きい issue の場合は、**cloud session** を開始して CLI から進捗を確認します。

## まとめと次のステップ

機能全体を委任し、その結果をレビューしました。[レッスン 10: 振り返りと次のステップ][next-lesson]に進みます。

[next-lesson]: ../10-review/
