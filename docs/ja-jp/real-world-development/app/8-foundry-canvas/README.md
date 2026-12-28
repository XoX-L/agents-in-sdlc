---
title: "任意: Foundry を組み込む"
slug: ja-jp/real-world-development/app/8-foundry-canvas
description: "安全に中断できる区切りを設けながら、Microsoft Foundry Canvas でカタログに基づく Backer Concierge を構築します。"
authors:
  - juliamuiruri4
lastUpdated: 2026-09-16
prev: { link: /copilot-workshops/ja-jp/real-world-development/app/10-review/, label: 振り返りと次のステップ }
next:
  link: /copilot-workshops/ja-jp/real-world-development/app/8-foundry-canvas/1-project-and-model/
  label: プロジェクトとモデルを準備する
---

この任意の学習では、GitHub Copilot app の Microsoft Foundry Canvas を使い、Tailspin Toys に **Backer Concierge** を追加します。カタログに基づくモデルの実験から、ホスト型エージェント、ローカル Web サイトへの統合へと進みます。

## 学習の流れ

各モジュールの最後にはチェックポイントと、安全に中断できる区切りがあります。Tailspin Toys の同じリポジトリ、worktree ブランチ、issue にリンクしたセッション、Foundry プロジェクト、モデルのデプロイを一連の作業で使い続けます。

- [プロジェクトとモデルを準備する][module-1]では、カタログの制約を決め、プロジェクトとモデルのデプロイを作成して Canvas で確認します。
- [エージェントを構築してデプロイする][module-2]では、Backer Concierge のひな形を作成してローカルでテストし、ホスト型エージェントをデプロイして再テストします。
- [エージェントをサイトに接続する][module-3]では、認証情報を安全に扱うローカルプロキシ、アクセシブルなチャットウィジェット、エンドツーエンドテストを追加します。

> [!IMPORTANT]
> Microsoft Foundry Canvas とホスト型エージェントはパブリックプレビューです。
>
> この学習では、モデルのデプロイやモジュール 2 以降のホスト型エージェントなど、課金対象となる Azure リソースを作成します。リソースを作成する前に、サブスクリプション、リージョン、クォータ、推定コストを確認して承認してください。プロジェクトとモデルだけで中断する場合も、リソースのクリーンアップが必要です。

1. [プロジェクトとモデルを準備する][module-1]から始めます。ワークショップコンテンツのリポジトリではなく、自分の Tailspin Toys リポジトリで作業してください。
2. コアワークショップを続ける場合は、[振り返りと次のステップ][core-review]に進みます。

## リソースをクリーンアップする

いずれかのチェックポイントで実験を終える場合は、不要なコストを避けるため Azure リソースを削除してください。クリーンアップすると後のモジュールで必要なリソースも削除されるため、続行する場合は再作成が必要です。

> [!WARNING]
> この演習専用で、保持する必要があるリソースが含まれていない場合に限り、`rg-tailspin-toys` を削除してください。共有のリソースグループを削除すると、関連のないリソースも削除されます。
>
> モジュール 1 で別のリソースグループ名を承認した場合は、以下のすべてのコマンドで `rg-tailspin-toys` をその名前に置き換えてください。

1. ローカルの Agent Inspector、Azure Function、または Astro 開発サーバーを起動したターミナルで停止します。
2. モジュール 2 または 3 でホスト型エージェントをデプロイした場合は、同じ Tailspin Toys worktree のターミナルを開き、同じ `azd` 環境を使って次を実行します。

   ```bash
   azd down --purge
   ```

3. 選択中のサブスクリプションと、ワークショップのリソースグループが残っているか確認します。

   ```bash
   az account show --output table
   az group exists --name rg-tailspin-toys
   ```

   コマンドが `false` を返した場合、クリーンアップは完了です。`true` を返した場合は、リソースグループ内のリソースを確認します。

   ```bash
   az resource list --resource-group rg-tailspin-toys --output table
   ```

   残っているリソースがすべてこの演習のものか確認します。モジュール 1 だけで終了した場合、`azd` サービスをデプロイしていなくても Foundry プロジェクトとモデルのクリーンアップが必要です。
4. ワークショップ専用のリソースグループが存在し、削除対象のリソースだけが含まれている場合は、次を実行します。

   ```bash
   az group delete --name rg-tailspin-toys --yes --no-wait
   ```

5. `--no-wait` は削除完了前に返るため、次のコマンドを実行し、`false` が返るまで繰り返します。

   ```bash
   az group exists --name rg-tailspin-toys
   ```

## リソース

Microsoft のドキュメントでは、Canvas、ホスト型デプロイ、権限について説明しています。

- [Microsoft Foundry Canvas とは][foundry-canvas]
- [Foundry Canvas で初めてのホスト型エージェントをデプロイする][hosted-agent-quickstart]
- [ホスト型エージェントの権限][hosted-agent-permissions]

[module-1]: ./1-project-and-model/
[module-2]: ./2-build-and-deploy/
[module-3]: ./3-connect-to-site/
[core-review]: ../10-review/
[foundry-canvas]: https://learn.microsoft.com/azure/foundry/agents/concepts/foundry-canvas
[hosted-agent-quickstart]: https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=canvas
[hosted-agent-permissions]: https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agent-permissions
