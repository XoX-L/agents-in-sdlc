---
title: "レッスン 9 - issue トリアージを自動化する"
description: "最近作成された未完了 issue を要約する週次の自動化を作成して実行します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-09-28
---

自動化を使って、繰り返し行う issue トリアージを、スケジュールに従って動作するエージェントワークフローに変えます。

このレッスンでは、次のことを行います。

- 週次の自動化を作成します。
- 自動化を Space Quiz プロジェクトに接続します。
- 自動化をすぐに実行し、結果を確認します。

## 自動化を作成する

![Copilot app の Automations ビュー。All、Local、Cloud のフィルター、検索ボックス、Templates と New automation のボタン、および space-quiz プロジェクトの週次自動化カード「Issue triage」と「Accessibility audit」が表示されています。](../../../_images/first-steps-app-automations.svg)

自動化は、同じプロンプトをそれぞれ独立したセッションでスケジュールに従って実行するため、作業中のセッションに影響しません。**All**、**Local**、**Cloud** で絞り込め、任意の自動化をオンデマンドで実行できます。

1. **Automations** を開きます。
2. 新しい週次自動化のテンプレートを選びます。
3. 次のプロンプトを入力します。

   ```plaintext
   Review the latest GitHub issues created and still open in the last week, and provide a summary table ranked by severity and priority.
   ```

4. セッションモードを **Autopilot** に設定します。
5. モデルを **Auto** に設定します。
6. `space-quiz` プロジェクトを選択します。
7. **Create** ドロップダウンを開き、**Create and run** を選択します。

生成された要約を確認し、リポジトリで最近作成された未完了 issue が含まれていることを確認します。

## まとめと次のステップ

スケジュールに従って実行する、再利用可能なエージェントワークフローを作成しました。[レッスン 10: リモートでセッションを続ける][next-lesson]に進みます。

[next-lesson]: ../10-remote/
