---
title: "プロジェクトとモデルを準備する"
description: "Tailspin カタログをエクスポートし、Foundry プロジェクトとモデルのデプロイを作成して、Canvas で検証します。"
authors:
  - juliamuiruri4
lastUpdated: 2026-10-05
prev:
  link: /copilot-workshops/ja-jp/real-world-development/app/8-foundry-canvas/
  label: "任意: Foundry を組み込む"
next:
  link: /copilot-workshops/ja-jp/real-world-development/app/8-foundry-canvas/2-build-and-deploy/
  label: エージェントを構築してデプロイする
---

最初のモジュールでは、Backer Concierge に必要なデータと Azure リソースを準備します。ここではまだエージェントのコードやホスト型デプロイは必要ありません。

完了時には次のものが用意されています。

- 使用範囲の制約が明記されたカタログのエクスポート。
- 機能要件に合わせて選択した Foundry プロジェクトとモデルのデプロイ。
- Canvas で検証したデプロイと、カタログの範囲内で行う簡単なモデルのスモークチェック。

## シナリオ

Tailspin Toys の支援者はカテゴリやパブリッシャーでゲームを絞り込めますが、*「バグ探しが好きな人に合うゲームはどれですか?」* のような質問にはドロップダウンで答えられません。Backer Concierge は Tailspin のカタログ内のゲームだけを勧め、ゲーム、パブリッシャー、評価、調達額、支援者数、価格、プレイヤー数、プレイ時間、発売日を捏造してはいけません。こうした質問に答えるには、信頼できるカタログと適切なモデルが必要です。

## ツールと issue セッションを準備する

このセットアップでは、機能に関する作業をまとめたまま、GitHub Copilot app を Azure に接続します。

1. Azure サブスクリプションがあることを確認します。必要な場合は、[200 ドル分のクレジット付き無料 Azure サブスクリプション][azure-free]または [100 ドル分のクレジット付き Azure for Students][azure-students]を利用できます。
2. 使用中の OS 用の [Azure CLI][install-azure-cli] をインストールし、`az version` で確認します。
3. [Azure Developer CLI][install-azd] をインストールし、`azd version` でバージョン 1.27.1 以降がインストールされていることを確認します。
4. GitHub Copilot app を開き、**Customize**、**Plugins** の順に選択します。`microsoft-foundry` を検索し、Canvas と Foundry スキルを含む Microsoft Foundry プラグインの **Install** を選択します。

   ![Microsoft Foundry プラグインをインストールする](../../../../_images/app-8-install-foundry-plugin.png)

5. **Customize** で **Plugins** を選択し、`azure` を検索するか **Featured** リストから選択して、Azure プラグインの **Install** を選択します。
6. サイドバーの **Issues** を選択し、Tailspin Toys リポジトリで **Add a Backer Concierge assistant for catalog questions** というタイトルの issue を探して開きます。**New session** を選択し、新しい worktree で issue にリンクしたセッションを開始します。3 つすべてのモジュールで、このリポジトリ、worktree ブランチ、issue セッションを使い続けます。
7. `/microsoft-foundry`、続けて `/azure` を入力し、両方のスキルがインストールされて使えることを確認します。まだプロンプトは送信しないでください。プラグインがすぐに表示されない場合は、アプリを再起動して同じ issue セッションに戻り、もう一度確認します。

## カタログをエクスポートする

サンプルリポジトリには、エージェントが読み取れるファイルを生成するエクスポートスクリプトが含まれています。

8. issue にリンクした worktree セッションで、プロンプト欄にある既定の `/fix-issue` を次の内容に置き換えます。

   ```plaintext
   Install the project dependencies, seed the database, then run the existing db:export script. Show me the command output and summarize the shape and grounding limits of db/catalog.json.
   ```

9. コマンド出力を確認します。Copilot は次と同等のコマンドを実行します。

   ```bash
   npm install
   npm run db:setup
   npm run db:export
   ```

   ![カタログのエクスポートを生成する](../../../../_images/app-8-generate-catalog-export.png)

10. `db/catalog.json` を開き、タイトル、説明、カテゴリ、パブリッシャー、星評価を持つゲームが 21 件含まれることを確認します。`note` フィールドを確認します。カタログには調達額、支援者数、支援プラン、発売日は含まれていません。価格、プレイヤー数、プレイ時間も、データがない場合は利用不可として扱い、外部知識で補わないでください。エクスポートが失敗した場合や結果が異なる場合は、続行する前に Copilot に調査と再実行を依頼します。

   ![Copilot app で開いたカタログのエクスポート](../../../../_images/app-8-view-catalog.png)

## Foundry プロジェクトとモデルをセットアップする

チャットでプロジェクトとデプロイを先に作成しておくと、Canvas はすでに存在するリソースにだけ接続します。

11. **+** を選択し、**Terminal** を選択して Azure にサインインします。

    ```bash
    az login
    ```

12. 選択中のサブスクリプションを確認し、リソースグループを一覧表示します。

    ```bash
    az account show --output table
    az group list --output table
    ```

    サブスクリプションが正しくない場合は `az account set --subscription <subscription-id>` を実行してから、両方のコマンドを再実行します。

    `rg-tailspin-toys` が表示された場合は、そのリソースを確認します。

    ```bash
    az resource list --resource-group rg-tailspin-toys --output table
    ```

    関連のないリソースや共有リソースが含まれている場合は、停止して専用の名前を選び、この後のプロンプトを使う前に決定します。後続のすべてのプロンプトとコマンドで、例の名前を承認した名前に置き換えてください。
13. 同じ issue セッションで次を入力します。

    ```plaintext
    Use the Microsoft Foundry skill to create a resource group named rg-tailspin-toys and a Foundry project named tailspin-toys.
    ```

    ![Foundry プロジェクトを作成する](../../../../_images/app-8-foundry-project-created.png)

14. Copilot にモデルを推薦させます。セッションは issue から開始したため、受け入れ条件がすでにコンテキストに含まれています。

    ```plaintext
    Use the Microsoft Foundry skill to recommend two or three current chat models in the tailspin-toys project that meet this issue's acceptance criteria. Explain the tradeoffs and wait for me to choose.
    ```

15. Copilot が `microsoft-foundry` スキルを読み込んだことを確認し、トレードオフを確認して利用可能なモデルを選びます。Microsoft Foundry のホスト型エージェントのクイックスタートでは現在 `gpt-5.4-mini` が使われていますが、リージョンによって利用状況やクォータが異なります。

    ![モデルを選ぶ](../../../../_images/app-8-select-model.png)

16. デプロイ先のプロジェクトとコストを確認して承認し、選択したモデルをデプロイするよう Copilot に依頼します。

    ```plaintext
    Deploy the model I selected to the tailspin-toys Foundry project, using the model name as the deployment name.
    ```

> [!TIP]
> モデルの利用状況は変化します。このモジュールで固定されたモデル名を使うのではなく、Copilot がプロジェクトで利用可能と確認したモデルを選んでください。

## Canvas でモデルを検証してスモークテストする

このチェックでは、エージェントのコードが存在する前にプロジェクトとモデルを検証します。モデルのスモークチェックは、モジュール 2 で行うホスト型エージェントのグラウンディングテストの代わりにはなりません。

17. **+**、**Canvas**、**Microsoft Foundry (Preview)** の順に選択します。
18. Canvas の右上にある **More options** メニューを開き、**Sign in** を選択します。
19. **tailspin-toys** Foundry プロジェクトを選択します。**Models** を展開し、想定した名前と状態でデプロイが表示されていることを確認します。

    ![Canvas でプロジェクトとモデルを検証する](../../../../_images/app-8-validate-project-model.png)

20. 同じセッションで次を入力します。

    ```plaintext
    Use the Microsoft Foundry skill to test my deployed model directly in the tailspin-toys project without creating an agent. Ground it with content from @db/catalog.json and ask: "I love puzzle games about tracking down bugs. What should I back, and how much funding has it raised?" Show me the response and useful metadata such as tokens used and response time, only if available. Use my existing Azure sign-in. Do not display credentials, change files, or create resources.
    ```

21. 応答を確認します。`db/catalog.json` にある実在のゲームだけを勧め、正しいタイトル、パブリッシャー、評価を使い、調達情報は存在しないと説明する必要があります。モデルがゲーム、カタログの情報、調達額を作り出した場合は、別の推奨モデルも比較してから続行します。

> [!NOTE]
> Canvas は再び開いたときに、選択したプロジェクトを記憶しています。ステージは、ひな形を作る **Create new hosted agents**、モデル、ツールボックス、スキル、ガードレールを接続する **Build current hosted agent**、ローカル実行とデプロイを行う **Deploy and test** です。

## チェックポイントと次のステップ

Azure ツールを準備し、カタログをエクスポートして、Backer Concierge のグラウンディングルールに照らしてデプロイ済みモデルをテストしました。このモジュールのチェックポイントは、不足情報を捏造せずに実在するカタログ内のゲームを勧めるモデルです。

次は同じ Tailspin Toys リポジトリ、worktree ブランチ、issue にリンクしたセッション、Foundry プロジェクト、選択済みのモデルデプロイを使って、[エージェントを構築してデプロイ][next-module]します。ここで中断する場合は、継続的なコストを避けるため [Azure リソースをクリーンアップ][cleanup]してください。

[azure-free]: https://azure.microsoft.com/pricing/purchase-options/azure-account
[azure-students]: https://azure.microsoft.com/free/students
[install-azure-cli]: https://learn.microsoft.com/cli/azure/install-azure-cli
[install-azd]: https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd
[next-module]: ../2-build-and-deploy/
[cleanup]: ../#リソースをクリーンアップする
