---
title: "レッスン 5 - 編集前に計画する"
description: "Copilot Chat を Plan モードに切り替えてワークスペースを調査させ、ファイルを編集する前に方針を提案させます。"
authors:
  - jamesmontemagno
lastUpdated: 2026-09-28
---

Plan モードではワークスペースを調査して実装計画を作成し、ファイルには触れません。

このレッスンでは、次のことを行います。

- Copilot Chat を Agent から Plan に切り替えます。
- 提案された計画を確認し、調整します。
- Agent に戻して計画を実装します。

## 編集する前に方針を決める

1. Copilot Chat を開き、入力欄の上にある**モードのドロップダウン**を使います。
2. **Agent** から **Plan** に切り替えます。
3. 次のプロンプトで次の機能を説明し、Copilot にワークスペースを調査させます。

   ```plaintext
   Plan how to add a review screen that shows every question with the answer I chose. Investigate the existing quiz, list the changes you would make, call out accessibility and single-file risks, and stop before editing.
   ```

4. 計画を読み、修正を依頼してから **Agent** に戻し、実装させます。

> [!TIP]
> **Plan モードが役立つ場面**
>
> 方針が曖昧な作業、複数の領域にまたがる作業、元に戻すのが難しい作業では Plan モードを使います。誤った方針を修正する最も簡単なタイミングは、最初の編集を行う前です。

## まとめと次のステップ

Copilot がコードを書く前に、作業方針を合意できました。[レッスン 6: Copilot に GitHub 対応ツールを提供する][next-lesson]に進みます。

[next-lesson]: ../6-github-mcp/
