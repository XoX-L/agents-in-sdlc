---
title: "レッスン 5 - quality-checks スキルをカスタマイズして使う"
description: "既存の quality-checks スキルを確認し、レポート形式をカスタマイズしてフィルター機能を検証します。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

コードを書くこと以外にも、開発で行う作業はたくさんあります。手動でコードの動作を確認し、指示ファイルで標準に従うようにしました。では、テストや lint、継続的インテグレーション (CI) の他の作業はどうでしょうか。

こうした作業には**エージェントスキル**が適しています。スキルを使うと、Copilot はこのような操作を適切に実行する方法を理解できます。

このレッスンでは、次のことを行います。

- 既存の `quality-checks` スキルを確認します。
- 結果のレポート形式をカスタマイズします。
- スキルを実行し、出力を確認します。

## シナリオ

Tailspin Toys では、単体テスト、lint、型チェックに `quality-checks` スキルを使います。チームでは結果を読みやすくするため、レポートを改善したいと考えています。

## 指示、スクリプト、リソース

エージェントスキルは、エージェントが必要なときに読み込む、再利用可能なタスク指示、実行可能なスクリプト、補助リソースをまとめたものです。基本的には、スキル名が付いたフォルダーと、その中の `SKILL.md` ファイルで構成されます。Markdown ファイルにはスキルの名前と説明を定義する frontmatter、処理の概要、スキルを呼び出すタイミングの指針が含まれます。フォルダーには、呼び出し時にスキルが使うスクリプトや他のリソースを含めることもできます。

> [!NOTE]
> スキルに追加のフォルダーやファイルは必須ではありません。この例では、テストと lint を実行するために `npm` コマンドを使うので、補助ファイルは必要ありません。

スキルはプロジェクトの `.github/skills` フォルダーに配置すると、チームで共有、再利用できるリポジトリアセットになります。または Copilot のルートフォルダー、通常は `~/.copilot/skills` に配置できます。

## スキルを確認する

Tailspin Toys チームが単体テスト、lint、型チェックを実行するために作成した `quality-checks` スキルを確認します。

1. **Files** Canvas が開いていない場合は、レビュー パネルで **+** を選択し、**File** を選択します。
2. `.github/skills/quality-checks/SKILL.md` を検索します。
3. 先頭にある `name` と `description` を読みます。説明によって、Copilot がスキルを呼び出すタイミングを判断しやすくなります。
4. 指示を読み、テストと lint の手順を Copilot にどう案内するか確認します。

## 変更する前にスキルを実行する

スキルはスラッシュ (`/`) コマンドから直接呼び出すことも、自然言語で呼び出すこともできます。3 つのチェックを実行するよう Copilot に依頼します。

1. モードのドロップダウンから **Interactive** を選択し、Copilot が Interactive モードであることを確認します。
2. 次のプロンプトでスキルを呼び出します。

    ```plaintext
    Run the quality-checks skill for unit tests, lint, and type checks.
    ```

3. 最後に出力されるレポートを確認します。

## レポートをカスタマイズする

実行した内容、成功したかどうか、ツールが実際に報告した情報がわかる、よりよいレポートが必要です。スキルを更新してその形式でレポートさせましょう。

1. **Files** Canvas に戻ります。
2. 開いていない場合は `.github/skills/quality-checks/SKILL.md` を開きます。
3. 次のセクションをファイルの末尾に追加します。

    ```markdown
    ## Results output formatting

    Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
    ```

ファイルは自動的に保存されます。

## 更新したスキルを実行する

変更が実際に機能することを確認しましょう。前とまったく同じプロンプトを使います。

1. モードのドロップダウンから **Interactive** を選択し、Copilot が Interactive モードであることを確認します。
2. 次のプロンプトでスキルを呼び出します。

    ```plaintext
    Run the quality-checks skill for unit tests, lint, and type checks.
    ```

3. 最後に出力されるレポートを確認します。

## まとめと次のステップ

既存のエージェントスキルをカスタマイズして使用しました。このレッスンでは次のことを行いました。

- 単体テスト、lint、型チェックを行う `quality-checks` スキルを確認しました。
- 結果レポートの形式をカスタマイズしました。
- スキルを実行して出力を確認しました。

フィルターの機能 PR にもこの変更が含まれます。次は [Playwright MCP サーバー][next-lesson]を使い、Copilot がサイトを直接操作できるようにします。

## スキルのその他の例

コミュニティの例は参考資料であり、追加のタスクではありません。採用する前に前提条件と動作を確認してください。

- [Agent Skills 仕様][skill-spec]
- [コントリビューションのワークフロー: `make-repo-contribution`][contribution-example]
- [要件ドキュメント: `prd`][prd-example]
- [図とバンドルされたエクスポートスクリプト: `drawio`][drawio-example]
- [ブラウザーテスト: `webapp-testing`][browser-example]

上流のコントリビューション例の名前は `make-repo-contribution` です。以前の Tailspin テンプレートでは別の名前 `make-contribution` が使われていました。このワークショップはどちらのコントリビューションスキルにも依存しません。

[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
