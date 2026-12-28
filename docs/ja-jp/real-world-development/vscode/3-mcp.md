---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: Agent モード][previous-lesson] · [次のレッスン: カスタム エージェント →][next-lesson]

Agent モードで絞り込み機能を作成しました。プルリクエストを開く前に、ブラウザーで実際に動作することを確認しましょう。自分でアプリをクリックして確認する代わりに、**Playwright MCP サーバー**を接続し、Copilot に実際のブラウザーで機能をテストしてもらいます。その後、ブランチを公開し、PR を作成します。

この演習では、次のことを行います。

- Model Context Protocol (MCP) とは何か、MCP サーバーが Copilot に新しいツールを追加する仕組みを学ぶ。
- Playwright MCP サーバーをワークスペースに追加する。
- Copilot に Playwright MCP サーバーを使わせ、ブラウザーで絞り込み機能を手動テストする。
- ブランチを公開し、絞り込み作業のプルリクエストを作成する。

## Model Context Protocol (MCP) とは

エディターの外部にアクセスできると、Agent モードの能力が大きく向上します。Model Context Protocol (MCP) は Copilot がそれを実現する手段であり、エージェントが外部のツールやサービスと通信するための標準です。

![Agent モードの内部と、コンテキスト、LLM、MCP サーバーや VS Code 拡張機能が提供するツールとのやり取りを示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) は、AI エージェントが外部のツールやサービスと通信する方法を提供します。MCP を使うと、AI エージェントは外部ツールやサービスとリアルタイムにやり取りできます。これにより、最新情報へのアクセス (リソース) や、ユーザーに代わった操作 (ツール) が可能になります。

これらのツールとリソースには、AI エージェントと外部のツールやサービスの橋渡しをする MCP サーバーを通じてアクセスします。MCP サーバーは、AI エージェントと外部ツール (既存の API や NPM パッケージなどのローカル ツール) 間の通信を管理します。各 MCP サーバーは、AI エージェントが利用できるツールとリソースのセットを提供します。

よく使われる既存の MCP サーバーには次のものがあります。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub リポジトリを管理する API にアクセスできます。AI エージェントがリポジトリの作成、更新、Issue やプルリクエストの管理などを行えます。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright を使ったブラウザー自動化機能を提供します。AI エージェントが Web ページへの移動、フォームの入力、ボタンのクリックなどを行えます。

他にも、さまざまなツールやリソースにアクセスできる MCP サーバーが多数あります。GitHub はエコシステムの発見性と貢献を促進するため、[MCP レジストリ](https://github.com/mcp)をホストしています。

> [!CAUTION]
> セキュリティに関して、MCP サーバーはプロジェクト内の他の依存関係と同様に扱ってください。利用前にソース コードを慎重に確認し、発行元を検証して、セキュリティへの影響を検討します。信頼できる MCP サーバーのみを使い、機密リソースや操作へのアクセスを許可する際は注意してください。

## MCP の構成を確認する

`.vscode/mcp.json` ファイルで、この VS Code ワークスペースが利用できる MCP サーバーを設定します。

1. Codespace で `.vscode/mcp.json` を開きます。
2. `github` サーバーがすでに設定されていることを確認します。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

この `github` エントリはプロジェクト テンプレートに含まれています。そのため、前の演習で Copilot が Issue のバックログを読み取れました。[リモート GitHub MCP サーバー][remote-github-mcp-server]を使うため、ローカルへのインストールは不要です。VS Code は HTTP 経由で接続し、Copilot が初めてツールを使用するときに GitHub で認証します。

## Playwright MCP サーバーを追加する

次に、2 つ目のサーバーを追加します。[Playwright MCP サーバー][playwright-mcp-server]を使うと Copilot が制御できるブラウザーを利用できるため、機能テストに最適です。

1. `.vscode/mcp.json` で `github` の隣に `playwright` エントリを追加し、ファイルを次のようにします。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. ファイルを保存します。

リモートの `github` サーバーと異なり、`playwright` は **ローカル** サーバーです。VS Code がマシン上で `npx @playwright/mcp@latest` を実行して起動します。`--headless` フラグにより、画面を表示せずにブラウザーを実行します。Codespace には表示用デスクトップがないため必要です。

> [!NOTE]
> Tailspin Toys プロジェクトはエンドツーエンド テストにすでに Playwright を使っているため、必要なブラウザーは通常インストール済みです。後で Copilot がブラウザーの不足を報告した場合は、`npx playwright install chromium` を実行するよう依頼して、もう一度試してください。

## サーバーを起動して信頼する

VS Code は MCP サーバーを **必要に応じて起動**します。Copilot が初めてサーバーのツールを必要としたときに VS Code が起動し、サーバーを信頼するか確認します。

1. `.vscode/mcp.json` で `playwright` エントリの上に **Start** 操作が表示されます。選択してサーバーを起動し、設定が正しいことを確認します。
2. サーバーを信頼するか求められた場合は、構成を確認して、起動を許可します。

手動での起動は省略できます。その場合、次の手順で Copilot がツールを初めて必要としたときに、VS Code がサーバーを起動して信頼を確認します。

## 絞り込み機能をテストする

[Playwright MCP サーバー][playwright-mcp-server]により、Copilot が実際のブラウザーを操作できます。アプリを自分でクリックして確認する代わりに、エージェントがページを開き、移動し、フィルターを適用して結果を読み取り、内容をまとめます。会話を離れずに機能が期待どおり動作するか確認できます。

Playwright MCP サーバーは、スクリーンショットではなくページの[アクセシビリティ ツリー][playwright-mcp-server]を使って動作します。つまり、エージェントは支援技術と同様に、ラベルのある構造化要素 (ボタン、リンク、リスト項目) をもとに判断します。簡単な機能チェックが、アクセシビリティの基本確認にもなります。

サーバーが接続され、アプリが実行中の状態で、Copilot に作成した絞り込み機能をテストさせます。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP サーバーを通じてブラウザーを起動し、各手順を実行して結果を報告します。要約を Issue の受け入れ基準と照らし合わせます。問題がある場合は、追加質問をするか、プルリクエストを作成する前にコード修正を依頼します。

> [!NOTE]
> テストするには、アプリが `http://localhost:4321` で実行されている必要があります。開発サーバーを停止した場合は、プロンプトを送る前に再起動してください。Copilot が Playwright MCP サーバーを初めて使うときに、ブラウザーのダウンロードが必要な場合があります。ブラウザーがないと報告された場合は `npx playwright install chromium` を実行するよう依頼して、再試行します。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開してプルリクエストを作成する

機能が動作することを確認したので、チームのレビュー用にプルリクエスト (PR) を作成します。最初に `filtering-vscode` ブランチを公開します。

1. Codespace の **Source Control** パネルに移動し、Copilot による変更を確認します。
2. **+** アイコンを選択して変更をステージングします。
3. **Sparkle** ボタンを使ってコミット メッセージを作成します。

   ![変更内容を示す Source Control パネルのスクリーンショット](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択してブランチをリポジトリにプッシュします。

## プルリクエストを作成する

github.com や GitHub コマンド ライン インターフェイス (CLI) など、プルリクエストを作る方法はいくつかあります。GitHub Copilot を使っているので、PR の作成も依頼しましょう。関連 Issue を見つけ、関連付けて PR を作成できます。

1. Copilot Chat パネルに移動し、**New Chat** を選択して新しいセッションを開始します。
2. Copilot が GitHub ツールを使用できるよう、エージェント ドロップダウンで **Agent** が選択されていることを確認します。
3. Copilot に次のように依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 情報の収集や操作の実行を許可するよう求められたら、必要に応じて **Continue** を選択します。GitHub ツールを初めて使うときは、GitHub への認証が求められることがあります。画面の指示に従います。
5. Copilot が Issue を検索し、該当するものを見つけて PR を作成する様子を確認します。
6. Copilot が生成したリンクを選択し、プルリクエストを確認します。ただし、**まだマージしないでください**。

## まとめと次のステップ

おめでとうございます。この演習では次のことを行いました。

- Model Context Protocol (MCP) と、MCP サーバーが Copilot に新しいツールを追加するしくみを学びました。
- Playwright MCP サーバーをワークスペースに追加しました。
- 出荷前に、ブラウザー上で絞り込み機能を手動テストしました。
- ブランチを公開し、絞り込み作業のプルリクエストを作成しました。

MCP サーバーを使って機能を *テスト* しましたが、MCP は Copilot を拡張する方法の 1 つにすぎません。次は、アクセシビリティのレビューなど、対象を絞ったタスクを効率化する[カスタム エージェント][next-lesson]を作成しましょう。

## リソース

- [MCP とは何か、なぜ話題になっているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP レジストリ][mcp-registry]
- [VS Code の MCP サーバー][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
