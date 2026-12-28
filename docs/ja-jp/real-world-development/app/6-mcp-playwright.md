---
title: "レッスン 6 - Playwright MCP で機能を検証する"
description: "Customize から Playwright MCP を設定し、既存の機能 worktree でブラウザーを使ったフィルターの動作を確認します。"
authors:
  - geektrainer
lastUpdated: 2026-07-09
---

すでに説明したように、コードを書くこと以外にも開発で行う作業はたくさんあります。データや外部サービスを使ったり、Copilot で追加の自動化を利用したりする必要があります。そこで MCP サーバーが役立ちます。MCP サーバーを使うと、Copilot app の組み込み機能を拡張し、さらに多くのツールやサービスを利用できます。

このレッスンでは、次のことを行います。

- Model Context Protocol (MCP) と GitHub Copilot app での利用方法を学びます。
- Playwright MCP サーバーを追加します。
- エージェントにブラウザーを操作させ、フィルター機能を確認します。

## シナリオ

単体テストとエンドツーエンドテストは重要ですが、UI の更新を検証するには実際に UI を操作する必要があります。Copilot に開発中の Web サイトをユーザーのように使わせ、変更後の動作を確認することで、変更に対する信頼性を高めます。

## Model Context Protocol (MCP) とは

[Model Context Protocol (MCP)][mcp-blog-post] は、AI エージェントが外部のツールやサービスと通信するための仕組みです。MCP を使うと、AI エージェントはリアルタイムに外部ツールやサービスと通信できます。最新情報にアクセスしたり（リソース）、ユーザーの代わりに操作を実行したり（ツール）できます。

これらのツールとリソースは、AI エージェントと外部のツールやサービスをつなぐ MCP サーバーを介して利用します。MCP サーバーは既存の API や npm パッケージなどのローカルツールと AI エージェントとの通信を管理します。各 MCP サーバーは、それぞれ異なるツールとリソースを提供します。

よく使われている MCP サーバーの例:

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub リポジトリを管理する API にアクセスできます。新しいリポジトリの作成、既存のリポジトリの更新、issue や pull request の管理などを AI エージェントに依頼できます。
- **[Playwright MCP Server][playwright-mcp-server]**: Playwright を使ったブラウザー自動化機能を提供します。Web ページへの移動、フォームへの入力、ボタンの選択などを AI エージェントに依頼できます。

他にも、さまざまなツールやリソースを提供する MCP サーバーがあります。GitHub は、エコシステム内の発見とコントリビューションを促すために [MCP レジストリ](https://github.com/mcp)をホストしています。

> [!CAUTION]
> MCP サーバーは他の依存関係と同様に扱ってください。利用前にソースコードを確認し、発行元を検証して、セキュリティへの影響を検討します。信頼できる MCP サーバーだけを使い、機密性の高いリソースや操作へのアクセスを許可する際は注意してください。

## Playwright MCP サーバーを追加する

サイドバーの **Customize** から MCP サーバーを管理します。リポジトリや Copilot CLI に設定したサーバーがすでにアプリで使える場合があるため、重複して追加する前に確認してください。利用可能な設定方法については[アプリのカスタマイズに関するドキュメント][customize-app]を参照してください。

1. サイドバーで **Customize** を選択します。
2. **All types** ドロップダウンを開いて **MCP** を選択し、**Installed** で既存の Playwright サーバーを確認します。
3. Playwright がまだインストールされていない場合は、利用可能なサーバーから **Playwright** を探して **Add server** を選択します。
4. 承認前に発行元、設定、インストール時のプロンプトを確認します。プロンプトに従ってサーバーを追加します。組織のポリシーや不足している前提条件により、セットアップがブロックされる場合があります。
5. **Interactive** モードのフィルターセッションに戻り、Playwright MCP ツールを使えることを確認します。

セットアップに失敗した場合は、続行する前に設定または権限の問題を解決してください。

## Playwright で機能を確認するよう Copilot に依頼する

issue と計画上の判断は、すでにコンテキストに含まれています。Copilot にサーバーを起動させる前に、前に起動した開発サーバーを停止します。

1. 次のプロンプトで、新機能を検証するよう Copilot に依頼します。

    ```plaintext
    Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
    ```

> [!NOTE]
> 使用する MCP サーバーを Copilot に明示する必要はありません。通常は現在のコンテキストから適切なサーバーを判断します。ただし、重要だと分かっていることは伝えておくと役立ちます。

2. Copilot の動作を確認します。

Copilot はサーバーを起動し、ブラウザーを開いて Web サイトを操作します。完了するとサーバーを停止して結果を報告します。

## まとめと次のステップ

おめでとうございます。GitHub Copilot app から Playwright MCP サーバーを使って、実際のブラウザーで機能を確認しました。次のことを行いました。

- Model Context Protocol (MCP) と GitHub Copilot app での利用方法を学びました。
- Playwright MCP サーバーを追加しました。
- エージェントにブラウザーを操作させ、フィルター機能を確認しました。

次は[QA カスタムエージェントを作成し][next-lesson]、スキルとブラウザーツールを専門的な役割として組み合わせます。

## リソース

- [MCP とは何か、なぜ話題になっているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub Copilot app で MCP サーバーを設定する][customize-app]

[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[customize-app]: https://docs.github.com/copilot/how-tos/github-copilot-app/customize-github-copilot-app
