---
title: "レッスン 9 - GitHub Copilot CLI のスラッシュコマンド"
description: "コンテキストの管理、モデルの選択、セッションの共有、任意のクラウド委任に使うスラッシュコマンドを確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

優れた CLI ツールと同じように、GitHub Copilot CLI にも多くのスラッシュコマンドがあります。高度な機能、内部情報、追加の設定オプションを利用できます。これまでに `/diff`、`/mcp`、`/skills`、`/agent`、`/pr` などを使いました。他の便利なコマンドも確認しましょう。

このレッスンでは、次のことを行います。

- `/context` と `/compact` で Copilot が会話のコンテキストを管理する方法を確認します。
- `/model` で利用可能なモデルを確認します。
- `/share` でセッションをエクスポートまたは共有する方法を学びます。
- 並行作業、worktree、cloud agent への委任に使える任意のコマンドを確認します。

## シナリオ

CLI の主なワークフローを終えました。ここではコンテキストの管理、モデルの切り替え、セッションの共有、任意で [Copilot cloud agent][about-cloud-agent] に作業を委任するなど、追加機能をいくつか確認します。

## Copilot CLI のコンテキストを確認する

規模が大きいタスクや複雑なタスクでは、モデルのコンテキストウィンドウの上限に近づくことがあります。Copilot CLI は必要に応じて会話を自動的に圧縮します。スラッシュコマンドで確認または圧縮することもできます。

1. Codespace に戻り、まだ起動していない場合はリポジトリのルートから Copilot CLI を起動します。
2. 次を入力します。

   ```plaintext
   /context
   ```

3. モデル、現在のトークン使用量、システム指示、ツール、メッセージ、空き容量の内訳を確認します。
4. 会話を圧縮します。

   ```plaintext
   /compact
   ```

5. もう一度 `/context` を入力して結果を比較します。会話が短い場合は、大きく変化しないことがあります。

> [!NOTE]
> ウィンドウが埋まると、Copilot CLI はコンテキストを自動的に圧縮します。タイミングを自分で選ぶには `/compact` を使います。関係のない別タスクに切り替えて新しい会話を始める場合は、`/clear` または `/new` を使います。

## モデルを選ぶ

モデルごとに得意分野が異なり、開発者によって好みも異なります。Copilot CLI では、利用可能なモデルを一覧表示して選べます。

1. 次を入力します。

   ```plaintext
   /model
   ```

2. 利用可能なモデルと使用状況の情報を確認します。
3. 現在のモデルを維持するか、別のモデルを選ぶか、<kbd>Esc</kbd> で一覧を閉じます。

## セッションを共有する

チームで共同作業し、学んだことを共有すると、AI ツールの活用をお互いに改善できます。`/share` コマンドを使うと、Markdown または HTML ファイルにセッションをエクスポートしたり、共有リンクを作成したり、GitHub gist を公開したりできます。

1. `/help` を入力し、インストール済みバージョンで利用できる `/share` のオプションを確認します。
2. セッションを共有する場合は、たとえばローカルの Markdown エクスポートに `/share file` を使うなど、ニーズに合った出力先を選びます。
3. エクスポートした内容を誰かに送信したり公開したりする前に確認します。セッションのエクスポートには、プロンプト、応答、プロジェクトの詳細が含まれる場合があります。

リンクや gist の公開は任意です。チームが共有を意図していないリポジトリや会話の内容を公開しないでください。

## 任意: 作業の規模を広げる、または委任する

ワークショップの主要な内容は完了しました。Copilot CLI には、大きなタスク向けのコマンドもあります。

- `/fleet` は独立したサブタスクに分割し、サブエージェントに並行して実行させます。
- `/worktree` は別のタスク用に隔離された Git worktree を作成します。
- `/delegate` はタスクを Copilot cloud agent に送信します。エージェントは非同期に作業し、pull request を作成することがあります。

これらのコマンドは追加の worktree やリモート作業を作成するため、任意の内容です。試す場合は新しく範囲を明確にしたタスクから始め、通常のワークフローで結果をレビューしてください。非同期エージェントについてさらに学ぶ場合は、[cloud agent ワークショップ][cloud-workshop]に進みます。

## まとめと次のステップ

Copilot CLI のスラッシュコマンドを使うと、設定やセッションの共有、内部動作の確認ができます。このレッスンでは次のことを行いました。

- `/context` と `/compact` で Copilot が会話のコンテキストを管理する方法を確認しました。
- `/model` で利用可能なモデルを確認しました。
- `/share` でセッションをエクスポート、共有する方法を学びました。
- 並行作業、worktree、cloud agent への委任に使える任意のコマンドを確認しました。

Copilot CLI には、他にも多くのスラッシュコマンドがあります。[学んだことを振り返り][next-lesson]、これからの学習に進みましょう。

## リソース

- [Copilot CLI コマンドリファレンス][cli-reference]
- [Copilot CLI のコンテキスト管理][context-management]
- [Copilot cloud agent について][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
