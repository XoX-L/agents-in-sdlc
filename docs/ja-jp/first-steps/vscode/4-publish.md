---
title: "レッスン 4 - プロジェクトを公開する"
description: "VS Code に組み込まれた Source Control 連携だけを使って、Space Quiz を初期化、コミット、公開します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-09-28
---

テスト済みのクイズを、組み込みの Git 連携だけを使って GitHub に公開します。実際に変更された内容に基づいて、Copilot にコミットメッセージの下書きを作成させます。

このレッスンでは、次のことを行います。

- **Source Control** からリポジトリを初期化します。
- ステージ済み差分からコミットメッセージを生成します。
- 新しい公開 GitHub リポジトリにブランチを公開します。

## 初期化、コミット、公開

1. **Source Control** を開き、**Initialize Repository** を選択します。
2. ファイルをステージします。
3. コミットメッセージ欄の**きらめきペン**アイコンを選択し、Copilot にステージ済み差分からメッセージを書かせます。メッセージを読み、誤りがあれば編集してからコミットします。
4. **Publish Branch** を選択し、GitHub に `space-quiz` という公開リポジトリを作成します。
5. テスト済みのファイルが GitHub にあることを確認します。

![VS Code の Source Control ビューの図。Changes リストに index.html と .github/copilot-instructions.md が表示されています。コミットメッセージ欄のきらめきボタンの吹き出しには「Copilot wrote your message」とあり、メッセージは「Add per-question timer to the quiz」です。Commit ボタンの下には Create Pull Request ボタンが強調表示され、「Commit first, then this button appears right inside Source Control」と説明されています。](../../../_images/first-steps-vscode-commit.svg)

きらめきボタンはステージ済み差分からコミットメッセージを下書きします。コミットすると、**Source Control** から pull request も作成できます。

## まとめと次のステップ

テスト済みのクイズを GitHub に公開しました。[レッスン 5: 編集前に計画する][next-lesson]に進みます。

[next-lesson]: ../5-plan-mode/
