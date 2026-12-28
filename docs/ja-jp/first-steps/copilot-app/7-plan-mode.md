---
title: "レッスン 7 - 編集前に計画する"
description: "2 つ目の issue で Plan モードを使い、ファイルを変更する前にエージェントがプロジェクトを調査して方針を提案するようにします。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-05
---

すべての issue で、すぐに編集を始める必要はありません。Plan モードではプロジェクトを調査して方針を提案し、コードを変更する前に承認を待ちます。

このレッスンでは、次のことを行います。

- 2 つ目の issue 用に Plan モードでセッションを開始します。
- エージェントが提案した計画を確認し、調整します。
- 計画を承認し、セッションの続行方法を選びます。

## コードを変更する前に方針を決める

1. **Issues** から**2 つ目の issue** を開き、**New session** を選択します。
2. セッション設定で **Interactive** または **Autopilot** ではなく **Plan** を選びます。
3. 次のプロンプトを送信し、ファイルを変更せずにエージェントに調査させます。

   ```plaintext
   Plan how to implement this issue. Investigate the existing quiz, list the files you would change, call out risks to accessibility and the single-file constraint, and stop before making any edits.
   ```

4. 提案された計画を読み、不足があれば修正を依頼します。
5. 計画を承認します。
6. プロンプトが表示されたら、セッションを **Interactive** モードと **Autopilot** モードのどちらで続けるか選びます。

> [!TIP]
> **Plan モードが役立つ場面**
>
> 方針が曖昧な作業、複数の領域にまたがる作業、元に戻すのが難しい作業では Plan モードを使います。誤った方針を修正する最も簡単なタイミングは、最初の編集を行う前です。

## まとめと次のステップ

エージェントがコードを書く前に、作業方針を合意できました。[レッスン 8: Copilot のレビューサイクルを完了する][next-lesson]に進みます。

[next-lesson]: ../8-review-loop/
