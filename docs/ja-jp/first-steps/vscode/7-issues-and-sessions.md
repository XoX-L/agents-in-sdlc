---
title: "レッスン 7 - issue を計画して実装する"
description: "GitHub ツールを使って Copilot Chat から issue を作成し、新しいチャットセッションで 1 つ実装します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-09-28
---

GitHub MCP を有効にすると、Copilot はチャットから issue を直接作成して読み取れます。

このレッスンでは、次のことを行います。

- Copilot Chat からテーマを絞った GitHub issue を 3 つ作成します。
- 1 つの issue 用に新しいチャットセッションを開始します。
- issue を実装して検証します。

## issue を作成する

次のプロンプトを送信します。

```plaintext
Review the space quiz and suggest three focused feature ideas. Use the GitHub tools to create a separate issue for each with a clear title, user-focused description, and acceptance criteria. Do not implement them yet.
```

## issue を 1 つ実装する

1. アクティビティバーの **GitHub** ビューを開き、新しい issue を確認します。
2. issue を 1 つ選び、Copilot Chat の **+** ボタンを選択して、その issue 用の新しいセッションを開始します。
3. 元のセッションを比較用に残したまま、Agent モードで issue を実装します。
4. pull request を作成する前に、[レッスン 3][lesson-3]の統合ブラウザーによるスモークテストを実行します。

## まとめと次のステップ

issue を作成し、そのうち 1 つを専用セッションで実装しました。[レッスン 8: レビューしてマージする][next-lesson]に進みます。

[lesson-3]: ../3-inspect-and-test/
[next-lesson]: ../8-review-and-merge/
