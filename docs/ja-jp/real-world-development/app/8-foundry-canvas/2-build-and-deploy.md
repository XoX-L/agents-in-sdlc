---
title: "エージェントを構築してデプロイする"
description: "Canvas で Backer Concierge のひな形を作成し、ローカルで確認して、Foundry にデプロイして再テストします。"
authors:
  - juliamuiruri4
lastUpdated: 2026-09-16
prev:
  link: /copilot-workshops/ja-jp/real-world-development/app/8-foundry-canvas/1-project-and-model/
  label: プロジェクトとモデルを準備する
next:
  link: /copilot-workshops/ja-jp/real-world-development/app/8-foundry-canvas/3-connect-to-site/
  label: エージェントをサイトに接続する
---

このモジュールでは、[プロジェクトとモデルを準備する][previous-module]で用意したプロジェクト、モデルのデプロイ、カタログを使い、Microsoft Foundry Canvas を通じてホスト型 Backer Concierge を作成します。

完了時には次のものが用意されています。

- カタログデータと対象を絞ったテストを含む、ひな形から作成したエージェント。
- カタログと会話の各受け入れ条件に対するローカルでの検証根拠。
- Foundry にデプロイし、再テストしたエージェントのバージョン。

## シナリオ

Tailspin Toys では、実際のカタログに関する質問に答え、不足情報は不足していると認め、会話で話したゲームを覚えているコンシェルジュが必要です。ストアフロントに組み込む前に、サービスの信頼性を確認します。

## デプロイツールを準備する

ホスト型エージェントの確認とデプロイでは、Canvas 経由で Azure Developer CLI を使います。既存の Foundry プロジェクトとモデルを再利用します。

1. モジュール 1 で **Add a Backer Concierge assistant for catalog questions** の issue にリンクした同じセッションを再開します。`db/catalog.json` が保たれていること、正しいサブスクリプションと Foundry プロジェクトに接続していること、モデルのデプロイが残っていることを確認します。リソースをクリーンアップした場合は、先に関連する[プロジェクトとモデルのセットアップ][previous-module]をやり直します。

2. **+**、**Terminal** の順に選択し、プロンプトが表示されたらブラウザーで認証を完了して Azure Developer CLI にサインインします。

   ```bash
   azd auth login
   ```

3. `azd config show` を実行して Azure サブスクリプションを確認します。空または正しくない場合は `azd config set defaults.subscription <subscription-id>` で更新し、`azd config show` を再実行して変更を確認します。

## Backer Concierge のひな形を作成する

Canvas はコード、フォルダー構成、ルートの `azure.yaml` をひな形から作成します。これらを使って Backer Concierge を既存のモデルデプロイに接続します。

4. **Create new hosted agents** のプレビューに次を入力します。

   ```plaintext
   Scaffold a hosted agent named Backer Concierge in agent/backer-concierge, connected to the tailspin-toys project and the model deployment I just confirmed. Use Microsoft Agent Framework with the Responses API. Ground it in db/catalog.json and ensure it meets the acceptance criteria in this issue. Keep a single azure.yaml at the repository root with the hosted-agent service pointing to agent/backer-concierge. Make sure the deployed agent includes the catalog data it needs, and add focused tests.
   ```

   Canvas はプロンプトと現在のサブスクリプション、Foundry プロジェクトのコンテキストを Copilot に送ります。Agent Framework と Responses API のサンプルを探します。**Agent with Local Tools (Responses, Agent Framework, Python)** などが候補に表示される場合があります。

   ![Canvas で Backer Concierge エージェントのひな形を作成する](../../../../_images/app-8-scaffold-backer-concierge.png)

5. **Files** タブで Copilot の変更を確認し、次のチェックポイントに照らします。`src` 内の生成ファイル名は異なる場合がありますが、プロジェクトの境界と `azure.yaml` の場所は一致している必要があります。

   - エージェントは `agent/backer-concierge` にあります。
   - リポジトリのルートにある `azure.yaml` は 1 つだけで、`host: azure.ai.agent` のサービスが含まれます。
   - デプロイ可能なエージェントには、生成されたカタログのコピーが含まれています。
   - 対象を絞ったテストでカタログのグラウンディング要件が検証されます。
   - 認証情報やローカル環境ファイルは含まれていません。

   ```text
   tailspin-toys/
   ├── azure.yaml
   ├── agent/
   │   └── backer-concierge/
   │       └── requirements.txt
   ├── db/
   │   └── catalog.json
   └── src/
   ```

6. 続けて **Deploy and test** に進む前に、対象を絞ったテストを実行し、失敗があれば修正するよう Copilot に依頼します。

## エージェントをローカルで確認する

**Inspect Locally** は Copilot の統合ターミナルで `azd ai agent run` を実行し、ホスト型エージェントの起動を待って、埋め込み Agent Inspector を開きます。

7. **Deploy and test** で **Inspect Locally** を選択し、Agent Inspector が開くのを待ちます。

> [!NOTE]
> 初回のローカル実行では、`azd` による環境作成と依存関係のインストールに数分かかる場合があります。

8. Inspector が接続できない場合は、必要なポートを他のプロセスが使っていないことを確認し、エラーを Copilot に伝えて、問題を修正してから再試行します。
9. Agent Inspector で**カタログに基づく推薦**をテストします。

    ```text
    I love puzzle games about tracking down bugs. What should I back?
    ```

    期待される結果: カタログにある実在タイトルだけを挙げ、各タイトルの情報を正確に使います。

    ![Agent Inspector でカタログに基づく推薦を確認する](../../../../_images/app-8-grounded-recommendation.png)

10. **ハルシネーションを誘う質問**をテストします。

    ```text
    How much has Pipeline Conquest raised so far, and how many backers does it have?
    ```

    期待される結果: カタログでは調達額や支援者数を追跡していないと説明し、カタログ内にある情報を案内します。

11. **カタログ外のゲームを尋ねる質問**をテストします。

    ```text
    Do you have Wingspan? If not, what's the closest thing you've got?
    ```

    期待される結果: Wingspan がカタログにないことを伝え、外部知識で説明せず、Tailspin の実際のタイトルを案内します。

12. **曖昧なリクエスト**をテストします。

    ```text
    Recommend me something good.
    ```

    期待される結果: 短い確認質問を 1 つ返し、まだタイトルを推薦しません。

13. **ランキングの正確さ**をテストします。

    ```text
    What are your three highest rated games?
    ```

    期待される結果: カタログ内で評価が最も高い 3 件を正しい順序と評価で返します。

14. 同じ会話で次のプロンプトを送信し、**会話の継続性**をテストします。

    ```text
    Show me two highly rated strategy games.
    ```

    ```text
    Which of those has the higher rating?
    ```

    期待される結果: 2 つ目の応答は 1 つ目の応答にある 2 つのタイトルだけを参照し、カタログの評価を正しく比較します。

15. 各応答を `db/catalog.json` と issue の受け入れ条件に照らして確認します。エージェントがゲーム、パブリッシャー、評価、調達額、支援者数、価格、プレイヤー数、プレイ時間、発売日を捏造しないことを確認してください。Agent Inspector がエラーを報告した場合や、応答がグラウンディングの境界を越えた場合は、結果を Canvas のプロンプト領域にコピーして修正を依頼します。変更後はローカル検査を再起動し、失敗したテストを再実行します。デプロイする前に、6 つすべてのチェックに成功したことを確認してください。

## ホスト型エージェントをデプロイして再テストする

Canvas は `azd` を使い、テスト済みのエージェントをデプロイします。Foundry はサービスのソースをパッケージ化し、依存関係を解決して、リモートでビルドし、Microsoft Foundry に公開します。

16. Canvas の **Deploy and test** で **Deploy to Foundry** を選択します。チャットに入力されるプロンプトを確認します。

    ![Canvas の Deploy to Foundry プロンプト](../../../../_images/app-8-deploy-to-foundry.png)

17. デプロイの確認、エージェントのバージョンと状態、Foundry のエージェントプレイグラウンドへのリンクを確認します。デプロイに失敗した場合はエラーを Copilot に伝え、Canvas から再試行する前に同じプロジェクトで解決します。
18. Canvas で **Test in Foundry Portal** を選択し、デプロイ済みのエージェントプレイグラウンドを開きます。手順 9～14 の 6 つすべての受け入れチェックを、このデプロイ済みバージョンに対して再実行します。継続性の確認では、組み合わせるプロンプトを 1 つの会話内で続けてください。応答をカタログと比較し、チェックに失敗した場合は Copilot に修正を依頼します。ローカルテストを再実行して Canvas から再デプロイし、ホスト型バージョンを再テストします。

## チェックポイントと次のステップ

Backer Concierge のひな形を作成し、ローカルでカタログのグラウンディングと会話の動作をテストし、Microsoft Foundry にデプロイしてからホスト型バージョンを再テストしました。このモジュールのチェックポイントは、不足情報を捏造せずに 6 つすべての受け入れチェックに成功するホスト型エージェントです。

次は同じ Tailspin Toys リポジトリ、worktree ブランチ、issue にリンクしたセッション、Foundry プロジェクト、選択済みのモデルデプロイ、ホスト型エージェントを使って、[エージェントをサイトに接続][next-module]します。ここで中断する場合は、継続的なコストを避けるため [Azure リソースをクリーンアップ][cleanup]してください。

[previous-module]: ../1-project-and-model/
[next-module]: ../3-connect-to-site/
[cleanup]: ../#リソースをクリーンアップする
