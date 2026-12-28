---
title: "レッスン 4 - カスタム指示で Copilot を導く"
description: "リポジトリの指示を確認し、ドキュメント標準を追加してフィルターのコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-07-09
---

生成 AI を使うときは、コンテキストが重要です。特定の方法でタスクを行う必要があるなら、その指針を Copilot が利用できるようにします。[指示ファイル][instruction-files]では、求めるコードの内容だけでなく、*構成方法*も説明します。フィルターを構築したので、Copilot が使った指示を確認し、ドキュメント標準を追加して、コードに適用します。

このレッスンでは、次のことを行います。

- リポジトリの指示ファイルとパスごとの指示ファイルがエージェントに適用される仕組みを確認します。
- コーディング標準に従うよう指示ファイルを更新します。
- 指示ファイルがコードに与える影響を確認します。

## シナリオ

Tailspin Toys には、他の優れた開発チームと同じように、開発のガイドラインと要件があります。例:

- コメントでは、コードの言い換えではなく意図や自明でない判断を説明します。
- `db/` と `src/lib/` のエクスポートされた関数には、目的、パラメーター、戻り値を説明する TSDoc/JSDoc を記載します。該当する場合は注入可能な `db` 引数も含めます。
- 再利用可能な Astro コンポーネントには `Props` の契約を記載し、関連コードが変更された場合はコメントも最新に保ちます。
- 既存のフォーマットと lint の指針を維持します。

指示ファイルを使い、Copilot がこれらのプラクティスに沿ってタスクを実行できる情報を用意します。

## 指示ファイル

カスタム指示を使うと、Copilot にコンテキストや設定を与えられ、コーディングスタイルや要件を理解させやすくなります。優先するコーディング規約やライブラリ、コードコメントの種類も指定できます。リポジトリ全体に適用する指示や、特定のタスクやファイルの種類にだけ適用する指示を作成できます。

指示ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリ内の**すべての**リクエストで Copilot に送られる単一の指示ファイルです。技術スタック、構築中のアプリの概要、ベストプラクティスなど、ほとんどのチャットや CLI リクエストに関係するプロジェクト全体の情報を記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイルの種類に使えます。TypeScript や Astro などの言語、UI コンポーネントや単体テストの作成などを対象にガイドラインを指定できます。

> [!NOTE]
> 他の指示形式やサポート状況はハーネスによって異なります。特定の形式を前提にする前に、[カスタム指示のサポートリファレンス][custom-instructions-support]を確認してください。

## プロジェクトのカスタム指示ファイルを確認する

スタータープロジェクトには、すぐ使える指示ファイルが含まれています。変更を加える前に、既存の内容を確認してみましょう。

1. 前のレッスンで使ったセッションに戻ります。
2. 右上にレビュー パネルが表示されていない場合は、**Toggle review panel** を選択して開きます。

   ![Create PR の右側にある Toggle review panel ボタンを矢印で示した GitHub Copilot app の上部ツールバー](../../../_images/app-2-review-panel.png)

3. **+** アイコンを選択し、**Open in panel** から新しい Canvas を開きます。
4. **Files** を選択します。
5. **Gear** アイコンを選択し、**Show hidden files** にチェックが付いていることを確認します。
6. `.github/copilot-instructions.md` に移動します。
7. ファイルを確認し、プロジェクトの簡潔な説明や **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを読みます。**Code standards** の下には **GitHub Actions Workflows** の指針もあります。これらの内容は Copilot とのあらゆるやり取りに適用されます。
8. `.github/instructions` フォルダーに移動してファイルを確認します。Astro ファイル、Drizzle データレイヤー、テストなどの指示があります。
9. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドが、リポジトリのルートからの glob を定義し、適用対象のファイルを決めています。たとえば `**/*.test.ts` に一致する TypeScript のテストファイルに適用されます。
10. このプロジェクトの単体テスト作成に固有の指示を確認します。
11. 最後に `.github/instructions/drizzle.instructions.md` を開き、末尾までスクロールします。`unit-tests.instructions.md` などの他の指示ファイルや、プロジェクト内の既存ファイルへのリンクがあります。大きな指示を再利用できる小さなファイルに分け、コード生成時に参考にする例を Copilot に示せます。ここにあるパスはリポジトリのルートではなく、指示ファイルを基準とした相対パスです。

## チームの方針に合わせて指示ファイルを更新する

既存のファイルはよい出発点ですが、まだ不足があります。新たに生成する TypeScript ファイルに [TSDoc コメント][tsdoc]を追加するよう、中心となる `copilot-instructions.md` ファイルを編集します。

> [!NOTE]
> 指示ファイルは Copilot が生成するコードに大きく影響するため、明確な指針になるよう注意してください。Copilot に初版を作成させ、自分で要件を満たすか確認することもできます。よい出発点として、[Awesome Copilot の指示ファイル集][awesome-copilot]も利用できます。

1. 同じ Files Canvas で `.github/copilot-instructions.md` に移動します。
2. ファイルツールバーのコードボタン（`<>` アイコン）を選択し、編集可能なソースビューに切り替えます。
3. ファイルの中ほどにある **Code formatting requirements** の見出しを探します。
4. その見出しの最後の箇条書きとして、次の内容を追加します。

   ```plaintext
   All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存され、すぐに利用できます。

## 更新した指針を使う

指示ファイルを更新できたので、Copilot が生成するコードへの影響を確認しましょう。更新内容をレビューして必要な変更を行うよう依頼します。

> [!NOTE]
> 今回は変更直後の指示ファイルを使うよう Copilot に明示します。すでに指示ファイルがある状態でコードを作成する場合、Copilot は指示しなくても自動的に読み込みます。

1. 追加した要件に合わせてコードを更新するよう、指示ファイルを使うよう Copilot に依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

2. 右上の **Changes** を選択してコードの変更を開きます。

   ![Changes タブを矢印で示した GitHub Copilot app のセッションパネル](../../../_images/app-select-changes.png)

3. TypeScript ファイルを確認し、新しい TSDoc コメントが生成されていることを確認します。

## まとめと次のステップ

アプリが指示ファイルからコンテキストを取得する仕組みを確認し、新しい標準を機能に適用しました。具体的には、次のことを行いました。

- リポジトリの `copilot-instructions.md` とパスごとの `*.instructions.md` ファイルを確認しました。
- コーディング標準を適用するために指示ファイルを更新しました。
- 指示ファイルが生成コードに与える影響を確認しました。

次は[再利用可能な quality-checks スキルをカスタマイズして実行し][next-lesson]、lint とテストが一貫して実行されるようにします。

## リソース

- [GitHub Copilot をカスタマイズする指示ファイル][instruction-files]
- [GitHub Copilot app をカスタマイズする][customize-app]
- [効果的なカスタム指示を作成するためのベストプラクティス][instructions-best-practices]
- [Awesome Copilot — 指示ファイルなどのリソース集][awesome-copilot]

[next-lesson]: ../5-agent-skills/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[customize-app]: https://docs.github.com/copilot/how-tos/github-copilot-app/customize-github-copilot-app
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[tsdoc]: https://tsdoc.org/
[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
