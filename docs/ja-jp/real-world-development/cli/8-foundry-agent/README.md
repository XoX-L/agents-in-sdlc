---
slug: ja-jp/real-world-development/cli/8-foundry-agent
title: "任意: Foundry を組み込む"
description: "3 つのモジュールを通して、モデルの準備、カタログに基づくエージェントの構築とデプロイ、Tailspin Toys への接続を行います。"
authors:
  - juliamuiruri4
lastUpdated: 2026-09-16
---

この任意のシリーズでは、GitHub Copilot CLI と Microsoft Foundry Skill を使い、Tailspin Toys のカタログを会話型アシスタントにします。3 つのモジュールで、プロジェクトとモデルのセットアップからホスト型エージェント、動作する Web サイト統合まで進めます。

このシリーズでは、次のことを行います。

- Azure 環境を準備し、カタログに照らしてモデルをテストします。
- Backer Concierge ホスト型エージェントのひな形を作成し、テストしてデプロイします。
- ローカルのサーバー側プロキシとチャットウィジェットを通じてエージェントを Web サイトに接続します。

## シナリオ

Tailspin Toys の支援者はカテゴリやパブリッシャーでゲームを表示できますが、フィルターだけでは次のゲームを見つけられない場合があります。*「バグ探しが好きな人に合うゲームはどれですか?」* のような質問にはドロップダウンで答えられません。

Tailspin Toys では、会話を通じてゲームを見つける支援者向けの **Backer Concierge** が必要です。Tailspin のカタログにあるゲームを勧め、好みが曖昧な場合は短い確認質問をし、以前に提案したゲームについての追加質問を覚えている必要があります。

支援者には信頼できる回答が必要です。Concierge はカタログ内の情報だけを使い、情報がない場合は明確に伝えます。ゲーム、パブリッシャー、評価、調達額、支援者数、価格、プレイヤー数、プレイ時間、発売日を捏造してはいけません。

## 次のステップを選ぶ

各モジュールは同じ Tailspin Toys リポジトリ、ブランチ、Foundry プロジェクトを使い、前の内容を基に進めます。各モジュールには動作するチェックポイントがあります。

| モジュール | 内容 | 完了時 |
| --- | --- | --- |
| [1. プロジェクトとモデルを準備する][project-model] | ツールをセットアップしてカタログをエクスポートし、モデルを選択してテストします | カタログに関する質問へ正確に回答するデプロイ済みモデル |
| [2. エージェントを構築してデプロイする][build-deploy] | エージェントのひな形を作成し、動作をテストして Foundry にデプロイします | 動作する Backer Concierge ホスト型エージェント |
| [3. エージェントを Web サイトに接続する][connect-site] | ローカルプロキシとチャットウィジェットを作成し、全体の動作をテストします | ローカル Web サイトで使える Concierge |

> [!IMPORTANT]
> Microsoft Foundry のホスト型エージェントはパブリックプレビューです。
>
> このシリーズでは、モデルのデプロイやホスト型エージェントなど、課金対象となる Azure リソースを作成します。リソースを作成する前に、サブスクリプション、リージョン、クォータ、推定コストを確認してください。最初または 2 つ目のモジュールで中断する場合も、[クリーンアップ手順][cleanup]に従ってください。

1. 任意のシリーズを始めるには、[プロジェクトとモデルを準備する][project-model]に進みます。セットアップ手順はそのページにあります。
2. コアワークショップを続ける場合は、[振り返りと次のステップ][review]に進みます。

## リソースをクリーンアップする

いずれかのチェックポイントで実験を終える場合は、不要なコストを避けるため Azure リソースを削除してください。クリーンアップすると後のモジュールで必要なリソースも削除されるため、続行する場合は再作成が必要です。

> [!CAUTION]
> この演習専用で、保持する必要があるリソースが含まれていない場合に限り、`rg-tailspin-toys` を削除してください。共有のリソースグループを削除すると、関連のないリソースも削除されます。

1. ローカルのエージェント、Function、または Astro 開発サーバーを起動したターミナルで <kbd>Ctrl</kbd>+<kbd>C</kbd> を押して停止します。
2. Copilot CLI を終了します。モジュール 2 でエージェントのひな形を作成した場合は、Tailspin Toys リポジトリのルートから同じ `azd` 環境を使って次を実行します。

    ```bash
    azd down --purge
    ```

3. `az account show` で選択中のサブスクリプションを確認します。そのサブスクリプションの `rg-tailspin-toys` を確認し、残っているリソースがすべてこの演習のものか検証します。モジュール 1 で終了した場合、`azd` サービスのひな形を作っていなくても Foundry プロジェクトとモデルのクリーンアップが必要です。
4. ワークショップ専用のリソースグループが存在し、削除対象のリソースだけが含まれている場合は、次を実行します。

    ```bash
    az group delete --name rg-tailspin-toys --yes --no-wait
    ```

5. Azure portal でリソースグループの削除が完了したことを確認します。`--no-wait` コマンドは削除完了前に返ります。

## リソース

- [Azure Skills Plugin][azure-skills]
- [コーディングエージェントで Microsoft Foundry Skill を使う][foundry-skill]
- [Microsoft Foundry Skill で初めてのホスト型エージェントをデプロイする][hosted-agent-quickstart]
- [ホスト型エージェントの権限][hosted-agent-permissions]

[project-model]: 1-project-and-model/
[build-deploy]: 2-build-and-deploy/
[connect-site]: 3-connect-to-site/
[review]: ../10-review/
[cleanup]: #リソースをクリーンアップする
[azure-skills]: https://github.com/microsoft/azure-skills#github-copilot-cli
[foundry-skill]: https://learn.microsoft.com/azure/foundry/how-to/develop/use-microsoft-foundry-skill?tabs=copilot-cli
[hosted-agent-quickstart]: https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=foundry-skills
[hosted-agent-permissions]: https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agent-permissions
