---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

ここまでの演習で、ユーザー エクスペリエンスの改善や機能追加を目的とする 3 つの別々のタスクを Copilot cloud agent に依頼しました。cloud agent は非同期かつ自律的に作業するように設計されていますが、タスクを監視することも重要です。

cloud agent に割り当てたタスクを管理するツールは複数あります。たとえば GitHub.com の[エージェント ページ][agents-page]があります。このミッション コントロールでは、オープンなプルリクエスト (PR) があるすべてのエージェント タスクを確認できます。実行内容を調べたり、進行中のセッションに指示を与えたりできます。

このレッスンでは、次のことを行います。

- エージェント ページで cloud agent のタスクを監視する。
- 実行中のセッションを誘導して機能の追加を依頼する。

## シナリオ

ハイ コントラスト モードの作成をエージェントに割り当てた後、チームはライト モードも追加するよい機会だと考えました。サイトのスタイルを更新し、切り替え機能を追加しているため、同時に実装するのが合理的です。エージェントにライト モードとハイ コントラスト モードの両方を追加させるため、作業を誘導します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの現在の状態を確認しましょう。

1. [Copilot agents ページ](https://github.com/copilot/agents)に移動します。
2. メイン ペインと左ペインのタスク一覧を確認します。次のような、Copilot に割り当てたタスクが表示されます。
    - コードベースのドキュメントを更新する。
    - ゲームを変更するための API を生成する。
    - Web サイトにハイ コントラスト モードを追加する。
3. 実行中のタスクを選択し、Copilot が行った作業を確認します。次のような操作が含まれる場合があります。
    - リポジトリからコードをチェックアウトする。
    - Copilot の作業環境を作成する。
    - MCP サーバーをセットアップする。
    - 割り当てられたタスクを完了するための各種手順を実行する。

> [!NOTE]
> 表示される具体的な手順は、Copilot の作業状況や採用した方法によって異なります。

4. 右側に表示されるプルリクエスト (PR) ペインも確認します。PR や変更されたファイルを確認して、作業を監視できます。

## Cloud agent に指示を与える

実行中のタスクを確認したところで、ハイ コントラスト モードの作業中にライト モードの切り替えも追加するよう Copilot に依頼します。

1. ハイ コントラスト モードの追加に関するセッションを選択します。正確なタイトルは Copilot が付けた名前や作業状況によって異なります。

    ![ミッション コントロールのアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業を開始したことが示されるまで数分間セッションを確認します。以下のようなメッセージが表示されたら作業開始です。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Copilot の作業中にセッションを誘導するダイアログを強調表示したエージェント ページのスクリーンショット](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを認識し、作業計画に加えることを確認します。

## Copilot の作業を待つ

これまでと同様に、Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で作業中だった手順を終えると、新しい依頼をワークフローに取り込みます。

今回も数分かかります。ここで少し休憩して、ここまでに学んだことを振り返りましょう。

## まとめと次のステップ

このレッスンでは、GitHub Copilot cloud agent のタスクを監視、誘導するための中心的な場所である Copilot agents ページを確認しました。このミッション コントロールで、実行中および完了したすべてのタスクを追跡し、作業内容を確認し、実行中のタスクを変更するよう指示できます。

次の概念を確認しました。

- ミッション コントロールとエージェント ページで cloud agent のタスクを監視する。
- 実行中のセッションに追加の機能を依頼する。

Copilot がアクセシビリティ機能を実装している間に、Copilot が作成した[プルリクエストを反復的に改善][next-lesson]しましょう。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタム エージェントについて][custom-agents]

---

| [← 前のレッスン: カスタム エージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
