---
title: "レッスン 2 - プロジェクト指示を記録する"
description: "Copilot Chat で /init を実行して Space Quiz 用の .github/copilot-instructions.md を生成し、内容を調整します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-05
---

ワークスペースでクイズが動作するようになったので、実際のプロジェクトを説明するリポジトリのカスタム指示を生成します。Copilot はチャットの各リクエストでこの指示を読み込みます。

このレッスンでは、次のことを行います。

- `/init` でリポジトリのカスタム指示を生成します。
- `.github/copilot-instructions.md` を保存する前に確認します。
- 指示を整理して、自分に合わせて調整します。

## `/init` でルールを記録する

1. Copilot Chat で `/init create simple rules for the project` を実行します。
2. 生成された `.github/copilot-instructions.md` ファイルを保存する前に確認します。
3. 単一ファイル、依存関係なし、アクセシビリティ対応、ブラウザーでのテストなど、このプロジェクトに合う指針だけを残します。

![エディターで .github/copilot-instructions.md を開き、Explorer で index.html の隣に選択した VS Code の図。ファイルのタイトルは Space Quiz で、依存関係とビルド手順のない単一の index.html、キーボードで到達できるすべての回答、両方のテーマでの prefers-color-scheme への対応というルールが記載されています。「How I like code written」セクションには、小さな関数、早期リターン、巧妙なワンライナーの回避、本当に意外なことだけにコメントする方針が書かれています。](../../../_images/first-steps-vscode-instructions.svg)

リポジトリのカスタム指示は `.github/copilot-instructions.md` に保存され、すべてのチャットリクエストに適用されます。

> [!IMPORTANT]
> **実行するタイミングが重要です**
>
> `/init` は現時点のワークスペースを読み取ります。クイズを作成した後に実行すると、実際のコードに基づいた指示が生成されます。

## 自分に合わせて調整する

指示ファイルには、プロジェクトに関する事実だけでなく、毎回のプロンプトで繰り返す内容も追加できます。たとえば、コードの書き方、命名規則、避けるライブラリ、コメントの量などです。今後のセッションは、プロンプトを読む前にこのファイルを読み込みます。

## まとめと次のステップ

実際のコードに基づくカスタム指示をワークスペースに追加できました。[レッスン 3: コンテキストを確認してテストする][next-lesson]に進みます。

[next-lesson]: ../3-inspect-and-test/
