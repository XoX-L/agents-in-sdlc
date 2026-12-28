---
title: "レッスン 2 - 星評価を追加する: 小さな改善"
description: "GitHub Copilot app で最初のエージェントセッションを開始し、ゲームカードに小さな変更を加え、最初の pull request としてマージします。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

ワークスペースを確認して簡単なチャットを試したので、**エージェントセッション**を開始し、プロジェクトに最初の変更を加えます。作業は小さく保ちましょう。ゲームのデータにはすでに星評価がありますが、ホームページのゲームカードには表示されていません。エージェントに表示させ、変更をレビューして、最初の pull request としてマージします。

このレッスンでは、次のことを行います。

- エージェントセッションを開始し、セッションの構成を学びます。
- プロジェクトに対して小さくテーマを絞った変更をエージェントに依頼します。
- ワークスペースの差分ビューで変更をレビューします。
- アプリをローカルで実行し、ブラウザーで変更を確認します。
- 最初の pull request を作成してマージします。

## シナリオ

Tailspin Toys の各ゲームには星評価を設定でき、ゲーム詳細ページにはすでに表示されています。しかし、ホームページのゲームカードに表示されるのはタイトル、カテゴリ、パブリッシャー、説明だけです。練習として、既存の評価を各カードに表示するようエージェントに依頼します。範囲が小さく自己完結しているため、最初のセッションにぴったりです。

## セッションの構成

**セッション**は、独立したワークスペースで動くエージェントとの会話です。各セッションには専用の **Git worktree とブランチ**が割り当てられます。これにより、機能追加とバグ修正など複数の作業を同時に進めても、変更が衝突しません。サイドバーにはリポジトリごとにセッションがまとめて表示されます。セッションを選択すると切り替えられます。

セッションには、エージェントとの**会話**、エージェントがファイルを調査、編集する**ツールの実行状況**、差分付きの**変更ファイル一覧**が表示されます。

## セッションを開始して変更を依頼する

新しいセッションを開始してプロジェクトを確認し、機能を実装します。[アプリのセットアップ][prior-lesson]では GitHub リポジトリからプロジェクトを追加しました。そのリポジトリ用にセッションを作成して変更を依頼します。

1. GitHub Copilot app に戻るか、アプリを開きます。
2. サイドバーの上部にある **+** を選択してセッションを開始します。
3. リポジトリとして `tailspin-toys` を選択します。
4. プロンプトボックスの下で**新しい作業ツリー**と **Interactive** モードを選び、次のプロンプトで変更を依頼します。

    ```plaintext
    Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
    ```

5. <kbd>Enter</kbd> を押して Copilot にプロンプトを送信します。

Copilot app はまずプロジェクトの独立したコピーである新しい worktree を作成します。続いてプロジェクトを調査し、新機能に必要なファイルを探してコードを作成します。これで Copilot app を使って機能を追加できました。

## 差分をレビューする

小さな変更でも、AI が生成した変更はマージする前にレビューしてください。Copilot app 内で変更を確認しましょう。

1. アプリの右上で **Toggle review panel** を選択します。開いたパネルで **Changes** を選択し、変更ファイルと差分を確認します。

    ![Create PR の右側にある Toggle review panel ボタンを矢印で示した GitHub Copilot app の上部ツールバー](../../../_images/app-2-review-panel.png)

2. ゲームの詳細表示に使われる主要ファイル `GameCard.astro` にコードが追加されていることを確認します。評価があれば表示し、`starRating` が `null` なら `"No rating yet"` にする、次のような小さなブロックが追加されているはずです。

   ```astro
   {game.starRating !== null ? (
       <span class="text-xs font-medium px-2.5 py-0.5 rounded bg-amber-900/60 text-amber-300" data-testid="game-rating">
           ★ {game.starRating} / 5
       </span>
   ) : (
       <span class="text-xs font-medium text-slate-500" data-testid="game-rating-empty">
           No rating yet
       </span>
   )}
   ```

> [!NOTE]
> 生成 AI ツールは Copilot も含めて確率的に動作するため、実際のコードは上記と異なる場合があります。おおむね同じ実装になっているはずです。

## 変更を確認する

ブラウザーを開く前に、エージェントの自動チェック結果を確認します。数値の `starRating` と `null` の代替表示がテストされていることを確認してください。前提条件が不足していたりチェックがスキップされたりした場合、成功とはみなせません。インストール要求は承認前に確認してください。

コードを読むだけで動作すると判断せず、Copilot に Web サイトを開かせて更新後の UI を確認しましょう。Copilot にアプリを起動させ、ブラウザー Canvas で開くよう依頼します。

> [!TIP]
> Canvas は Copilot app 内で使えるインタラクティブなウィジェットです。この後でカスタム Canvas を調べて作成しますが、まずは組み込みのブラウザー Canvas を使います。

1. 次のプロンプトで、Copilot にアプリを起動してブラウザー Canvas でページを開くよう依頼します。

    ```plaintext
    Start the app and open it in the browser canvas.
    ```

2. しばらくするとアプリが起動し、Copilot app 内にブラウザーウィンドウが開きます。
3. 評価のあるゲームカードに 5 段階評価が表示されていることを確認します。
4. 終わったら、次のプロンプトを使ってこのセッションで起動した開発サーバーを停止するよう Copilot に依頼します。

    ```plaintext
    Stop the dev server and close the browser canvas.
    ```

## 最初の pull request を作成してマージする

機能を作成できました。新しいコードを既存のコードベースにマージする pull request (PR) を作成します。

1. 右上の **Create PR** を選択します。
2. プロンプトが表示されたら **Sign in with your browser** を選択し、認証手順に従います。
3. pull request を作成する前に、リポジトリのポリシーにより該当する issue が必要だと Copilot が説明した場合は、その手順に従うことを確認します。
4. Copilot が pull request を作成します。
5. チャットのすぐ上にある **PR** バブルを選択して、レビュー ペインで pull request を開きます。ここで必要に応じてレビューできます。
6. 準備ができたら **Ready to merge** を選択します。
7. 新しいダイアログで **Merge pull request** を選択して pull request をマージします。

## まとめと次のステップ

おめでとうございます。GitHub Copilot app を使って最初の変更をリリースしました。具体的には、次のことを行いました。

- エージェントセッションを開始し、セッションの構成を学びました。
- ゲームカードに小さくテーマを絞った変更を依頼しました。
- ワークスペースの差分ビューで変更をレビューしました。
- アプリをローカルで実行し、ブラウザーで星評価を確認しました。
- PR 1 を作成し、チェックをレビューして明示的にマージしました。

次は[フィルターの issue から始めて Plan モードと Autopilot モードを使い][next-lesson]、より大きな機能を構築します。

## リソース

- [GitHub Copilot app でエージェントセッションを操作する][agent-sessions]
- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app で issue と pull request を管理する][managing-issues-prs]

[prior-lesson]: ../1-install-copilot-app/#github-copilot-app-をインストールして設定する
[next-lesson]: ../3-agent-modes/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
