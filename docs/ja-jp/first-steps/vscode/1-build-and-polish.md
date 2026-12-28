---
title: "レッスン 1 - ワークスペースで構築する"
description: "VS Code で Space Quiz を作成し、統合ブラウザーでプレビューして、選択した要素を仕上げます。"
authors:
  - jamesmontemagno
lastUpdated: 2026-09-28
---

エディター、チャット、ファイル、プレビューを同じ場所で使いましょう。クイズを作成して統合ブラウザーでプレイし、特定の要素をチャットに直接渡してテーマを絞った変更を行います。

このレッスンでは、次のことを行います。

- 単一の `index.html` にクイズを作成します。
- 統合ブラウザーでクイズをプレビューします。
- ブラウザーで要素を選択して仕上げます。

## クイズを作成する

Copilot Chat で次のプロンプトを送信します。

```plaintext
Create a colorful, accessible space exploration quiz with 10 questions in a single index.html. Add a progress bar, score counter, animated correct and incorrect feedback, and a results screen. Use no server or dependencies. Open it in the VS Code integrated browser.
```

1. エディターで生成されたファイルを確認します。
2. 統合ブラウザーを開き、いくつかの問題に回答します。
3. **Source Control** を開き、いつでも変更されたファイルと差分を確認します。

## 要素を選んで仕上げる

統合ブラウザーから特定の要素をそのままチャットに渡せるため、対象のボタンを説明する必要はありません。

1. 統合ブラウザーでクイズを開き、ブラウザーツールバーから要素の選択を開始します。
2. 回答ボタンを選択し、次のチャットメッセージに要素を添付します。
3. 次のプロンプトを送信し、プレビューが再読み込みされるのを確認します。

   ```plaintext
   Using the selected element, make the answer buttons feel more tactile: add a subtle press state, a clearer focus ring for keyboard users, and a smoother transition into the correct and incorrect colors. Change nothing else.
   ```

4. 変更を残す前に、**Source Control** で差分を読みます。
5. <kbd>Tab</kbd> キーで回答を移動し、フォーカスリングが見えることを確認します。

## まとめと次のステップ

エディターを離れずにクイズを作成し、プレビューして仕上げました。[レッスン 2: プロジェクト指示を記録する][next-lesson]に進みます。

[next-lesson]: ../2-project-instructions/
