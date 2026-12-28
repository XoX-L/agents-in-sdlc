---
title: "エージェントをサイトに接続する"
description: "認証情報を安全に扱うローカルプロキシを通じてホスト型 Backer Concierge を統合し、ウィジェットをエンドツーエンドでテストします。"
authors:
  - juliamuiruri4
lastUpdated: 2026-09-16
prev:
  link: /copilot-workshops/ja-jp/real-world-development/app/8-foundry-canvas/2-build-and-deploy/
  label: エージェントを構築してデプロイする
next: { link: /copilot-workshops/ja-jp/real-world-development/app/10-review/, label: 振り返りと次のステップ }
---

最後のモジュールでは、[エージェントを構築してデプロイする][previous-module]でテストしたホスト型エージェントを、ローカルで動作する Tailspin Toys Web サイトに接続します。

完了時には次のものが用意されています。

- Foundry の認証情報と会話識別子を保護するローカル Azure Functions プロキシ。
- エンドツーエンドの動作を確認したアクセシブルなチャットウィジェット。
- ローカルで検証した統合と、リソースをクリーンアップするチェックポイント。

## シナリオ

Tailspin Toys の支援者はゲームを見ながらカタログの案内を必要としています。Backer Concierge は会話を維持し、キーボード操作に対応し、利用できない情報やエラーを明確に扱う必要があります。その利便性のために、サービスの認証情報や内部会話の詳細をブラウザーに公開してはいけません。

## ホスト型エージェントのチェックポイントに戻る

統合では、Foundry リソースを新たに作成せず既存のホスト型エージェントを使います。

1. 前のモジュールで使った Tailspin Toys の同じリポジトリ、worktree ブランチ、**Add a Backer Concierge assistant for catalog questions** の issue セッションを再開します。ルートの `azure.yaml`、エージェントのソース、カタログがあることを確認し、記録したサブスクリプション、専用リソースグループ、Foundry プロジェクト、モデルデプロイ、テスト済みのホスト型エージェントのバージョンを確認します。
2. リソースをクリーンアップした場合は、統合の前に関連する[プロジェクトとモデル][project-module]と[テスト済みホスト型デプロイ][previous-module]を復元します。

## サーバー側プロキシを構築する

Tailspin Toys は完全な事前レンダリングサイトです。ブラウザーのコードからホスト型エージェントを直接呼び出したり、Foundry の認証情報を受け取ったりしてはいけません。ローカルの Azure Functions **サーバー側認証境界**が Foundry に認証し、エージェントの応答だけをブラウザーに返します。ブラウザーは不透明な会話ハンドルと各メッセージをプロキシに送信し、プロキシがそのハンドルを Foundry の会話に対応付けます。基になる識別子はブラウザーに公開されません。

Azure の認証情報にアクセスできるコードは、このプロキシだけです。このワークショップでは Function とサイトをローカルで実行し、Astro 開発サーバーから `/api` リクエストを Function に転送します。

> [!IMPORTANT]
> このワークショップのプロキシはローカル開発専用です。匿名でアクセスできる公開エンドポイントとしてデプロイしてはいけません。本番環境で統合する場合は、アプリケーションに合わせた認証と不正利用制御の設計が必要です。適切なレート制限またはクォータ、CORS 制限、監視、コスト管理も含めてください。

3. 同じ Copilot セッションで次を入力します。

   ```plaintext
   Add a local Azure Functions proxy in api for the static Astro site to call my deployed Backer Concierge during development. Use my existing local Azure sign-in, keep credentials and Foundry conversation identifiers out of the browser, return an opaque conversation handle, validate requests, sanitize errors, and add focused tests. Configure the Astro development server so /api requests reach the local Function. Don't create public deployment infrastructure.
   ```

4. 要求の検証、エラーのサニタイズ、不透明な会話ハンドル、サーバーだけが認証情報にアクセスする境界について、生成されたプロキシと対象を絞ったテストを確認します。テストを実行し、失敗があれば修正するよう Copilot に依頼します。
5. 別のターミナルを開き、Copilot が提示したコマンドでローカル Function を起動し、実行したままにします。
6. チャットに戻り、ローカルプロキシをテストするよう Copilot に依頼します。

   ```plaintext
   Test the local /api/concierge endpoint by asking "Which games are under $30?" Show me the sanitized response and confirm that no credentials or internal conversation identifiers are returned.
   ```

7. 応答を確認します。カタログに価格が含まれていないと説明する必要があります。Foundry トークン、認証情報、内部会話識別子、プロジェクトエンドポイント、スタックトレースが含まれないことを確認します。Function に接続できない場合、応答から詳細が漏れる場合、または価格を捏造した場合は、サニタイズ済みの失敗内容を Copilot に伝えて修正します。続行前にプロキシのテストを再実行してください。

   ![ローカルプロキシのテスト](../../../../_images/app-8-local-proxy-test.png)

## チャットウィジェットを作成してテストする

プロキシを実行したまま、ウィジェットに Web サイト上の会話を表示させます。Foundry の詳細は公開しません。

8. Copilot にサイト統合の作成を依頼します。

   ```plaintext
   Add an accessible Backer Concierge chat widget to the Astro site. Connect it to /api/concierge, preserve the conversation using the returned opaque handle, follow the existing design guidance, support keyboard use, keep Foundry details out of the browser, and add end-to-end tests covering the chat flow, conversation continuity, accessibility, error handling, and grounding boundaries.
   ```

9. 別のターミナルで Copilot が提示したコマンドを使って Astro 開発サーバーを起動します。サイトとローカル Function の両方を実行したままにします。
10. エンドツーエンドテストを実行するよう Copilot に依頼します。

    ```plaintext
    Run the end-to-end tests for the Backer Concierge widget in the Tailspin Toys site. Verify its core chat flow, conversation continuity, accessibility, error handling, grounding boundaries, and secure use of the local proxy. Report the results and include evidence for any failures.
    ```

11. レポートを確認し、ブラウザーで動作を検証します。キーボード操作と[ホスト型エージェントの受け入れチェック][agent-checks]の 2 ターンの会話も含めます。ブラウザーのリクエストは Foundry に直接ではなく、不透明なハンドルを付けて `/api/concierge` を経由することを確認します。応答に認証情報や内部 Foundry 識別子が公開されず、推薦や情報不足時の回答がカタログの範囲内に収まることも確認してください。失敗したテストがあれば Copilot で修正し、必要なら該当するローカルサービスを再起動してテストを再実行します。

    ![Backer Concierge ウィジェットのエンドツーエンドテスト結果](../../../../_images/app-8-e2e-test-results.png)

## チェックポイントと次のステップ

認証情報を安全に扱うローカルプロキシを作成し、アクセシブルなチャットウィジェットを接続して、ホスト型 Backer Concierge との会話全体を検証しました。このモジュールのチェックポイントは、カタログの境界を守り、ブラウザーに認証情報や内部 Foundry 識別子を出さない、ローカルでテスト済みのサイト統合です。プロキシやサイトを本番環境にデプロイしたものではありません。

試行を終えたら、両方のローカルサービスを停止し、[Azure リソースをクリーンアップ][cleanup]してください。その後、コアワークショップのルートにある[振り返りと次のステップ][core-review]に進みます。

[previous-module]: ../2-build-and-deploy/
[project-module]: ../1-project-and-model/
[agent-checks]: ../2-build-and-deploy/#エージェントをローカルで確認する
[cleanup]: ../#リソースをクリーンアップする
[core-review]: ../../10-review/
