---
title: "レッスン 9 - Canvas を試して作成する"
description: "既存の Database Explorer Canvas を使い、リポジトリを参照するトリアージ Canvas を作成してレビューします。"
authors:
  - geektrainer
lastUpdated: 2026-09-17
---

これまではチャットを通じてエージェントに指示してきました。しかし、作業の多くは会話ではなく、ボード、ドキュメント、チェックリスト上で行われます。**Canvas** はアプリ内で自分とエージェントがそのような作業を行う共有スペースです。このレッスンでは、まず Tailspin Toys に含まれる Canvas を使い、その後、取り組んできたバックログ向けに新しい Canvas を作成します。

このレッスンでは、次のことを行います。

- Canvas とは何か、どのような場合に使うかを学びます。
- 既存の Database Explorer Canvas でプロジェクトデータを確認します。
- バックログのトリアージ用に共有 Kanban ボード Canvas を作成します。
- 新しい機能を実装せずに、新しい Canvas を確認して試します。

## シナリオ

Tailspin Toys には、データベースを確認する Canvas がすでに含まれています。Canvas がプロジェクトのデータをインタラクティブな画面にする仕組みを確認した後、新しい機能を始めずに次の作業を選ぶための再利用可能なボードを作成します。

## Canvas とは

[Canvas][canvas-docs] は、計画、トリアージボード、リリースチェックリスト、ダッシュボード、ドキュメントなどの成果物に使う、共有のインタラクティブなスペースです。チャットは意図の説明や曖昧さの解消に役立ちますが、ほとんどの作業は*画面上の成果物*で行われます。Canvas では、その成果物を直接使ってエージェントと共同作業できます。

Canvas は**双方向**です。エージェントは作業中に Canvas を更新し、自分も同じ画面を編集できます。Canvas を作成すると、エージェントはプロンプトとワークフローに基づいて構築します。作業中に機能の追加、削除、修正を依頼できます。作成後、Canvas はアプリの右側パネルに表示されます。

よくある例:

- その日の計画や issue、pull request の優先順位付けに使う **Markdown Canvas**。
- 人やエージェントがカードを追加し、列を移動する **エージェント型 Kanban ボード**。
- リポジトリの重要な issue や繰り返し現れるテーマをまとめる **issue トリアージボード**。

## Canvas を使う理由

チャットだけでは不十分で、構造化、反復、検証が必要なタスクには Canvas を使います。Canvas では次のことができます。

- ワークフローに合う成果物をエージェントの作業の基準にする。
- 共有スペース上で作業を直接誘導または修正し、その変更をエージェントに引き継がせる。
- チャットの返答だけでなく、成果物の見える変更として進捗を確認する。

## Database Explorer Canvas を使う

まずプロジェクトにある Database Explorer Canvas を使います。動作例を見ることで、自分で作成する前にリポジトリの範囲に限定された Canvas の動作を確認できます。

1. フィルターの pull request (PR) がマージ済みで、ローカルの `main` が最新であることを確認します。
2. GitHub Copilot app に戻り、**Home screen** を選択します。
3. `tailspin-toys` が選択中のリポジトリであることを確認します。
4. 更新済みの `main` を基にした**新しい作業ツリー**にセッションを作成し、**Interactive** モードを選択します。
5. 必要に応じてローカルデータベースを準備し、既存 Canvas を変更せずに開くよう Copilot に依頼します。

    ```plaintext
    Set up the local database if needed, then open the repository's Database Explorer canvas. Do not change any files.
    ```

6. Database Explorer で利用可能なテーブルを表示し、`games` を選択します。
7. 評価の高いゲームを 5 件表示する読み取り専用クエリを実行します。

    ```sql
    SELECT title, star_rating
    FROM games
    ORDER BY star_rating DESC
    LIMIT 5;
    ```

8. 結果が最大 5 件で、評価の高い順に並んでいることを確認します。
9. **Files** を開き、`.github/extensions/database-explorer/extension.mjs` を確認します。Canvas がプロジェクトとともに保存され、読み取り専用の `SELECT` と `WITH` 文だけを許可することを確認します。
10. セッションにファイル変更がないことを確認します。

## issue をトリアージする Canvas を作成する

今度は別の種類の共有スペースを作成します。プロジェクトのスコープでトリアージ Canvas を保存すると、チームでレビューして再利用できるリポジトリアセットになります。

1. 同じセッションで `/create-canvas` を入力し、作成する Canvas の説明を続けます。

   ```plaintext
   Create a Kanban triage canvas for this repo's open issues and save it under .github/extensions/. Highlight the three issues you'd prioritize and explain why, with the rest below. Include summaries and links.

   Give each card an "Add to current context" action that adds the issue details without starting work or changing the issue. Make it keyboard-accessible and open it so I can try it.
   ```

Copilot は `.github/extensions` に Canvas 拡張機能を作成し、アプリの右側パネルで共有スペースを開きます。生成された拡張機能は視覚的な成果物だけでなく、実行可能なリポジトリコンテンツです。続けてファイルと動作を確認します。

## Canvas を確認して試す

Canvas を共有する前に、実際のリポジトリの issue と比較し、操作を試します。これにより、内容の正確さ、アクセシブルな操作、作業を始めずに issue の情報を追加するアクションを確認できます。

1. **Changes** を開き、Canvas の定義がユーザーやセッションだけに保存されるのではなく、`.github/extensions/` にあるリポジトリ連動のファイルであることを確認します。既存の拡張機能とアプリケーションファイルが変更されていないことも確認します。
2. ボードと実際の未完了 issue を比較し、優先順位の説明を評価します。
3. カードとコントロールがキーボードで読みやすく操作しやすいことを確認します。
4. issue の **Add to current context** を選択し、詳細だけが会話に追加されることを確認します。実装や issue の状態変更が開始されてはいけません。
5. 修正を確認し、変更したファイルに適用される既存の検証を実行するよう Copilot に依頼します。インタラクティブな画面が開いたからといって正しいと決めつけず、結果とブロッカーを記録します。
6. Canvas を修正する必要がある場合は、トリアージの範囲内でテーマを絞った改善を依頼し、影響を受けるチェックを再実行します。この Canvas 作業の一部として、バックログの issue を実装しないでください。

手動マージと Agent Merge の両方をすでに練習したため、このワークショップでは別の PR を作成する前に終了します。本番では、他の人が利用する前に、チームの通常のプロセスで Canvas をレビューしてマージしてください。

## まとめと次のステップ

自分とエージェントが共同作業できる共有スペースを作成し、再利用しました。このレッスンでは、次のことを行いました。

- Canvas とは何か、どのような場合に使うかを学びました。
- 既存の Database Explorer Canvas でプロジェクトデータを確認しました。
- バックログをトリアージする共有 Kanban ボード Canvas を作成しました。
- 新しい機能を実装せずに、新しい Canvas を確認して試しました。

バックログを管理できるようになりました。[作成した内容を振り返り、次に進む方法を確認][next-lesson]しましょう。

## リソース

- [GitHub Copilot app で Canvas 拡張機能を操作する][canvas-docs]
- [Awesome Copilot の Canvas][awesome-copilot-canvases]
- [GitHub Copilot app について][about-copilot-app]

[next-lesson]: ../10-review/
[canvas-docs]: https://docs.github.com/copilot/how-tos/github-copilot-app/working-with-canvas-extensions
[awesome-copilot-canvases]: https://awesome-copilot.github.com/extensions/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
