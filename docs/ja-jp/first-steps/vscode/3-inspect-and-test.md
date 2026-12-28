---
title: "レッスン 3 - コンテキストを確認してテストする"
description: "Copilot Chat リクエストに添付されたコンテキストを確認し、Git に変更を書き込む前にブラウザーレベルのスモークテストを実行します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-09-28
---

公開する前に、Copilot に見えている内容を確認し、クイズが動作することを確かめます。

このレッスンでは、次のことを行います。

- チャットリクエストに含まれるコンテキストを確認します。
- ブラウザーレベルのスモークテストを実行します。
- Git に進む前に失敗を修正します。

## 右下でコンテキストを確認する

VS Code では、Copilot Chat 入力欄の右下に現在のコンテキストが表示されます。

1. チャット入力欄の**右下**にあるコンテキストインジケーターを開きます。
2. リクエストに含まれるファイル、カスタム指示、シンボルを確認します。
3. 関連しないコンテキストを削除するか、クイズのファイルを追加してから続けます。

## Git に書き込む前に構築してテストする

リポジトリを初期化したり、何かをコミットしたりする前に、統合ブラウザーとスモークテスト用のプロンプトを使います。

```plaintext
Run a browser-level smoke test for the quiz. Check keyboard navigation, score updates, correct and incorrect feedback, and the results screen. Fix any failures, then report what passed.
```

1. スモークテストを実行し、統合ブラウザーを確認します。
2. 失敗があれば修正し、すべて成功するまでテストを再実行します。
3. ビルドとテストが成功してから Git に進みます。

## まとめと次のステップ

Copilot に見えている内容を確認し、公開する前にクイズをテストしました。[レッスン 4: プロジェクトを公開する][next-lesson]に進みます。

[next-lesson]: ../4-publish/
