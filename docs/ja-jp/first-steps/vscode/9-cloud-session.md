---
title: "レッスン 9 - 次のアイデアをクラウドセッションに引き渡す"
description: "Copilot Chat のハーネスを Local から Cloud に切り替えて、独立して完了できる機能を委任し、pull request として受け取ります。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-05
---

ローカルでひと通りのワークフローを実践したので、望ましい結果がどのようなものか分かりました。今こそ、自分が離れている間に作業を進めてもらうタイミングです。Copilot Chat の実行ハーネスを自分のコンピューターから GitHub に切り替えられます。

このレッスンでは、次のことを行います。

- Copilot Chat のハーネスを **Local** から **Cloud** に切り替えます。
- 明確な受け入れ条件を備えた、独立して完了できる機能を委任します。
- 結果として作成された pull request をレビューします。

> [!NOTE]
> クラウドセッションには、対象となる有料 Copilot プランが必要です。Business と Enterprise では、管理者による有効化も必要な場合があります。

## クラウドに委任する

![Harness ピッカーを開いた VS Code の Copilot Chat の図。Copilot の下で Local ではなく Cloud が選択され、Claude や Codex など他のハーネスも表示されています。上部には新しい 3 つのカラーテーマを追加する依頼と、GitHub でセッションを確認するリンクを伴う「Working in the cloud」の状態が表示されています。](../../../_images/first-steps-vscode-cloud-harness.svg)

**Harness** ピッカーには、Copilot を **Local** または **Cloud** で実行する選択肢と、他のハーネスが表示されます。**Cloud** に切り替えると、次のリクエストは自分のコンピューターではなく GitHub で実行されます。

1. Copilot Chat で **Harness** ピッカーを開き、Copilot を **Local** から **Cloud** に切り替えます。
2. 新しいセッションを開始し、明確な受け入れ条件を備えた独立して完了できる機能を依頼します。

   ```plaintext
   Add a theme picker to the space quiz with three named themes: Deep Space, Launch Pad, and Lunar. Persist the choice in localStorage, keep everything in the single index.html with no dependencies, keep contrast accessible in every theme, and open a pull request when the tests pass.
   ```

3. ノート PC を閉じます。GitHub 上で作業が続き、pull request として届きます。
4. 自分で書いた場合と同じように、慎重に pull request をレビューします。

> [!TIP]
> **説明できる作業を委任する**
>
> クラウドセッションでは、明確な指示が大切です。受け入れ条件を書けない場合は、まだコンピューターから離れて任せられる状態ではありません。

## まとめと次のステップ

機能をクラウドセッションに委任し、結果をレビューしました。[レッスン 10: 振り返りと次のステップ][next-lesson]に進みます。

[next-lesson]: ../10-review/
