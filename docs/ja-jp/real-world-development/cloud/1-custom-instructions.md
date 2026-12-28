---
title: "演習 1 - カスタム指示 (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を活用するうえで、コンテキストは重要です。タスクを特定の方法で実行する必要がある場合や、Copilot に知っておいてほしい背景情報がある場合、その情報にアクセスできるようにしましょう。[指示ファイル][instruction-files]を使うと、Copilot は何をするかだけでなく、どのように実行するかも理解できます。

この演習では、次のことを行います。

- リポジトリのカスタム指示とパスに応じた指示ファイルを通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot に伝わるしくみを確認します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加します。

> [!NOTE]
> VS Code や CLI のハーネスとは異なり、ここではプロンプトの変更前後を比較しません。Copilot cloud agent は GitHub の Issue に対して非同期で動作するため、影響をリアルタイムで並べて示すのは困難です。このハーネスの後半で cloud agent が作成したプルリクエストを確認すると、指示ファイルの影響を確認できます。

## 指示ファイル

### シナリオ

Tailspin Toys には、開発作業に関するガイドラインと要件があります。たとえば次のとおりです。

- データ レイヤーには必ずユニット テストを用意する。
- UI はダーク モードで、現代的な印象にする。
- コードのドキュメントは TSDoc のドキュメント コメントとして追加する。
- 各ファイルの先頭に、ファイルの役割を説明するコメント ブロックを追加する。

指示ファイルを使うと、Copilot がこれらの開発慣行に沿ってタスクを実行するための情報を提供できます。

### カスタム指示

カスタム指示を使うと、Copilot がコーディング スタイルや要件を理解できるよう、コンテキストや好みを提供できます。コーディング規約、ライブラリ、コードに含めたいコメントの種類などを指定でき、提案やコード スニペットをより適切に誘導できます。リポジトリ全体、または特定の種類のファイルに向けた指示を作成できます。

指示ファイルは次の 2 種類です。

- `.github/copilot-instructions.md` は、リポジトリに関する **すべて** のリクエストで Copilot に送られる単一の指示ファイルです。技術スタック、構築中のものの概要、ベスト プラクティスなど、ほとんどのチャットや CLI リクエストに関係するプロジェクト レベルの情報を記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイルの種類に指針を与えるファイルです。TypeScript や Astro などの言語、UI コンポーネントの作成やユニット テストの追加などのタスクに向けて作成できます。

> [!NOTE]
> IDE で作業する場合、指示ファイルは Copilot Chat でのコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリ レベルの指示と、`applyTo` frontmatter を持つ `*.instructions.md` ファイルの両方をコード生成時に使います。
>
> また、Copilot は AGENTS.md や CLAUDE.md など、[他の標準形式の指示ファイル][custom-instructions-support]もサポートしています。

### 指示ファイルを管理するためのベスト プラクティス

指示ファイルの作成に関する詳しい説明はこのワークショップの範囲外ですが、サンプル プロジェクトには代表的な方法が示されています。基本的には、次の点を意識してください。

- `copilot-instructions.md` には、何を作っているか、プロジェクトの構造、全体的なコーディング標準など、プロジェクト レベルのガイダンスを記載します。
- `*.instructions.md` には、ユニット テスト、Astro コンポーネント、データ レイヤーなどのファイルの種類や、特定のタスクに対する指示を記載します。
- 自然な言葉を使い、明確に記述します。コードをどのように書くべきか、または書くべきでないかの例も示します。

指示ファイルに唯一の正解はありません。AI の使い方と同様、プロジェクトで試しながら見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、充実した指示ファイル群を用意しましょう。このプロジェクトには、[UI の更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク向けの指示があります。
>
> Copilot に指示ファイルを生成してもらうこともできます。方法は利用する環境によって異なります。たとえば VS Code の **Configure Chat → Generate Agent Instructions** や Copilot CLI の `/init` があります。該当する環境のレッスンで、関連する箇所を紹介します。
>
> テンプレートや出発点を探している場合は、指示ファイル、カスタム エージェントなどを集めた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

このリポジトリに用意されている指示ファイルを読みましょう。コアの `copilot-instructions.md` と、さまざまなタスク用の `*.instructions.md` ファイルがあります。エディターまたは GitHub Web UI で開きます。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡単な説明や、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の下にある **GitHub Actions Workflows** のガイダンスにも注目してください。これらの内容は Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開いて内容を確認します。Astro ファイル、Drizzle データ レイヤー、テストなどの指示があります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドが、リポジトリ ルートからの相対 glob を指定します。この例では `**/*.test.ts` に一致する TypeScript テスト ファイルが対象です。
5. このプロジェクトでユニット テストを作成するための指示を確認します。
6. 最後に `.github/instructions/drizzle.instructions.md` の末尾までスクロールします。`unit-tests.instructions.md` などの他の指示ファイルや、既存ファイルへのリンクがあります。大きな指示を再利用可能な小さなファイルに分け、コード生成時に参考となる例を Copilot に示せます。ここにあるパスはリポジトリ ルートではなく、指示ファイルからの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング標準が記載されていますが、コード内のドキュメントに関する要件はまだありません。次の手順で TSDoc ドキュメント コメントとファイル コメント ヘッダーのルールを追加します。

## リポジトリ標準を追加する

ここで編集するのは、コード内に TSDoc ドキュメント コメントとファイル レベルのコメント ヘッダーを記述するという、プロジェクト全体のルールです。後の演習で cloud agent が Issue に取り組むとき、このルールを参照します。

編集の前に、作業用ブランチを準備します。cloud agent は Issue の対象ブランチから指示を読みますが、変更をきれいにコミットしておきます。

1. Codespace のターミナルで新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

前に説明したように、`.github/copilot-instructions.md` はプロジェクト レベルの情報を Copilot に提供します。コーディング標準を記述し、コード提案を改善します。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. 27 行目付近にある **Code formatting requirements** セクションを見つけます。プロジェクトのコーディング標準は記載されていますが、コード内のドキュメントに関するルールがありません。そのため、生成されたヘルパーにはドキュメント コメントがありませんでした。
3. 既存の標準の直後に、次の Markdown を追加します。ファイル コメント ヘッダーと TSDoc ドキュメント コメントを追加するよう Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、リポジトリ レベル (`.github/copilot-instructions.md`) に全体的な指示を作成することも、特定の言語、ファイルの種類、タスク向けに `*.instructions.md` を作成することもできます。追加したドキュメント コメントのルールのようなプロジェクト全体の標準は、リポジトリ レベルのファイルに記載します。

## 指示の変更をコミット、プッシュ、マージする

Cloud agent は、Issue が対象とするブランチから指示ファイルを読み込みます。次の演習で Copilot に Issue を割り当てると、Copilot は `main` からブランチを作成します。指示を読み込めるよう、変更を `main` に取り込む必要があります。

1. ステージングしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` へのプルリクエストを作成してマージします。次の演習で割り当てられた Issue に取り組むとき、cloud agent はこの指示を読み込みます。

> [!TIP]
> このワークショップで `main` に直接作業したい場合は、ブランチを省略して `main` に直接コミットできます。ブランチを使うのは、実際のプロジェクトでの作業方法を再現するためです。

## まとめと次のステップ

このプロジェクトで Copilot が指示ファイルからコンテキストを取得する方法を確認し、`.github/copilot-instructions.md` にリポジトリ全体の標準を追加しました。このハーネスの後半で cloud agent が作成するプルリクエストに、その標準が反映されます。

次は [Copilot cloud agent に最初の Issue を割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタマイズに使う指示ファイル][instruction-files]
- [カスタム指示作成のベスト プラクティス][instructions-best-practices]
- [Copilot のカスタム指示を改善する 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — 指示ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
