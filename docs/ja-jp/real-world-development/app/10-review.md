---
title: "レッスン 10 - 振り返りと次のステップ"
description: "2 つの PR、Canvas 演習、再利用可能な品質プラクティスを含む Copilot app のワークフローを振り返り、関連リソースを確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot app を使い、Tailspin Toys の一連のワークフローに取り組みました。次のことを行いました。

- リポジトリを接続し、アプリのワークスペースと用意されたバックログを確認して、簡単なチャットを試しました。
- 星評価に絞ったセッションを開始し、ブラウザー Canvas で結果を確認して、最初の pull request (PR) を手動でマージしました。
- フィルターの issue から始めて **Plan** モードで方針を定め、**Autopilot** モードで構築して、**Interactive** モードでレビューしました。
- カスタム指示でエージェントを導き、既存の `quality-checks` スキルをカスタマイズして、単体テスト、lint、型チェックを実行しました。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーでフィルターを確認しました。
- 品質保証 (QA) カスタムエージェントを作成して選択し、要件、テスト範囲、スキルの結果、ブラウザーでの根拠を評価しました。
- フィルターの変更全体をレビューし、2 つ目の PR で **Agent Merge** を許可しました。
- 既存の Database Explorer Canvas を使い、リポジトリを参照するトリアージ Canvas を作成してテストしました。

## リリースした内容

このワークショップでは、更新済みの `main` からそれぞれ独自のブランチを作り、2 つの PR マイルストーンに取り組みます。

1. **星評価:** 既存の `starRating` と未評価状態の明示的な表示をゲームカードに追加します。
2. **フィルターと品質ワークフロー:** フィルターを実装し、指示を更新して機能に適用し、`quality-checks` のレポートをカスタマイズし、QA プロファイルを作成して関連テストを追加します。

フィルターを計画して PR を開くまで、同じセッション、worktree、ブランチを使いました。ワークショップを簡潔にするため、この作業を 1 つの PR にまとめました。その後、既存の Database Explorer を使い、PR ワークフローを繰り返さずにリポジトリを参照するトリアージ Canvas を作成しました。

## さまざまな検証方法

自動テスト、自分で行うブラウザーの確認、MCP を通じた Copilot のブラウザー操作など、複数の方法でコードを確認しました。`quality-checks` スキルは単体テスト、lint、型チェックを実行し、新しい形式でレポートしました。QA はこれらの結果と要件、テスト範囲のレビューをまとめて PR の確認を支援しました。

追加したテストで実際の不足が解消される必要があります。QA の実行で新しいテストが不要と判断されることもあります。ツールの不足、スキップされたチェック、失敗は成功ではなく、対処が必要です。マージを許可する前にコードと根拠を確認し、変更後は影響する検証結果を更新してください。

## ベストプラクティス

Copilot に与えるコンテキストとツールが作業内容を左右します。このワークショップでは、指示を更新し、スキルをカスタマイズし、QA プロファイルを作成し、MCP サーバーを設定し、Canvas を作成しました。これらのカスタマイズはセッション間で再利用し、チームのニーズに合わせて調整できます。指示は標準を設定し、スキルは繰り返し作業を説明し、カスタムエージェントは専門的な役割を定義します。MCP サーバーは外部ツールに接続し、Canvas は共有のインタラクティブなスペースを提供します。エージェントの要約だけではなく、実際の変更とツールの結果を確認してください。

タスクに合った**モードとモデル**を選びます。構築前に方針を考えるには **Plan**、テーマを絞った変更を自分で確認しながら進めるには **Interactive**、作業範囲が明確で独立している場合に限って **Autopilot** を使います。日常的な編集には高速なモデルを、複雑な作業には推論能力の高いモデルを選びます。

インフラと同様にコンテキストも重要です。*何を*、*なぜ*、*どのように*作るのかを明確に伝えることで、結果は大きく変わります。簡単なチャットは、実際のセッションを始める前にアイデアの範囲を定めるのに役立ちます。

## さらに試す

基本的なワークフローを学びました。次の機能も試してみましょう。

- [**Automations**][using-automations]: 最近の作業の要約など、定期的またはオンデマンドのタスクに使います。導入前にスケジュール、権限、範囲を確認してください。自動化の作成は次のステップであり、このワークショップの演習には含まれません。
- **Rubber duck**: 問題について話し合い、構築前に質の高いフィードバックを得ます。
- [`/chronicle`][chronicle]: セッションで起きたことを物語形式で生成します。
- [Bring your own key (BYOK)][byok]: Ollama、Foundry Local、LM Studio 経由のローカルモデルを含め、独自のプロバイダーのモデルを使います。
- [Deep links][deep-links]: アプリを開き、リポジトリ、セッション、プロンプトを直接表示します。

## 次のステップ

どのツールも、使い続けることで上達します。製品コード、趣味のコード、何年も作ろうと思いながら手を付けていなかった小さなアプリなどで活用してください。チームと学んだことを共有し、互いの経験から学びましょう。ドキュメントも引き続き確認してください。

GitHub Copilot のエコシステムをさらに試す場合は、[VS Code ハーネス][vscode-harness]、[Copilot CLI ハーネス][cli-harness]、または [Cloud agent ハーネス][cloud-harness]を確認してください。

## リソース

- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app を使い始める][getting-started]
- [GitHub Copilot app をカスタマイズする][customize]
- [自動化を使う][using-automations]
- [Canvas 拡張機能を使う][canvas-docs]

[vscode-harness]: ../../vscode/
[cli-harness]: ../../cli/
[cloud-harness]: ../../cloud/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[customize]: https://docs.github.com/copilot/how-tos/github-copilot-app/customize-github-copilot-app
[using-automations]: https://docs.github.com/copilot/how-tos/github-copilot-app/using-automations
[canvas-docs]: https://docs.github.com/copilot/how-tos/github-copilot-app/working-with-canvas-extensions
[chronicle]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/chronicle
[byok]: https://docs.github.com/copilot/how-tos/github-copilot-app/use-byok-models
[deep-links]: https://docs.github.com/copilot/how-tos/github-copilot-app/open-with-deep-links
