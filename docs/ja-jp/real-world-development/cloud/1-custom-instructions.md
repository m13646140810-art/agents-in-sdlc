---
title: "演習 1 - カスタム指示 (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使うとき、コンテキストは重要です。タスクを特定の方法で実行する必要がある場合や、Copilot が知っておくべき背景情報がある場合は、その情報を参照できるようにします。[指示ファイル][instruction-files]を使うと、Copilot に何をしてほしいかだけでなく、どのように実行するかも伝えられます。

この演習では、次のことを行います。

- リポジトリのカスタム指示とパス固有の指示ファイルを通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot にどう伝わるかを確認する。
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加する。

> [!NOTE]
> VS Code や CLI のハーネスとは異なり、ここではプロンプトの実行前後を比較しません。Copilot cloud agent は GitHub Issue に対して非同期に動作するため、リアルタイムの比較が難しいためです。後の演習で cloud agent が作成した pull request をレビューするときに、指示ファイルの影響を確認します。

## 指示ファイル

### シナリオ

Tailspin Toys には、開発プラクティスに関するガイドラインがあります。

- データレイヤーには常に単体テストを用意する。
- UI はダークモードにし、現代的な外観にする。
- TSDoc の doc comment でコードを文書化する。
- 各ファイルの先頭に、そのファイルの役割を説明するコメントを追加する。

指示ファイルを使って、Copilot がこれらのプラクティスに沿って作業できるようにします。

### カスタム指示

カスタム指示は、コーディングスタイルや要件を Copilot が理解するためのコンテキストと設定を提供します。推奨するコーディング規約、ライブラリ、コメントの形式などを指定できます。リポジトリ全体または特定のファイル種類に適用できます。

指示ファイルには次の2種類があります。

- `.github/copilot-instructions.md` は、リポジトリに関する**すべての**リクエストで Copilot に送信されるファイルです。技術スタックやプロジェクトの概要など、全体に関係する情報を記載します。
- `.github/instructions/*.instructions.md` は、言語やファイル種類、UI コンポーネントの作成や単体テストなど、特定のタスク向けの指示を記載します。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat のコード生成に使われます。コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリレベルの指示と `applyTo` frontmatter を持つ `*.instructions.md` ファイルを使用します。
>
> AGENTS.md や CLAUDE.md など、ほかの標準の指示ファイルも Copilot で使用できます。

### 指示ファイルを管理するためのベストプラクティス

このプロジェクトの例は、指示ファイルの代表的な構成を示しています。基本的には、次の点を意識します。

- `copilot-instructions.md` には、プロジェクトの説明、構成、共通のコーディング標準など、プロジェクトレベルのガイダンスを記載する。
- `*.instructions.md` には、単体テスト、Astro コンポーネント、データレイヤーなど、ファイル種類やタスク固有の指示を記載する。
- 自然な言葉を使い、明確なガイダンスとコードの良い例・悪い例を示す。

指示ファイルの作り方は1つではありません。試しながら、プロジェクトに合った方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトでは、充実した指示ファイルを用意しましょう。このプロジェクトには [UI][ui-instructions] や [Astro][astro-instructions] など、さまざまなタスク向けのファイルがあります。
>
> Copilot に指示ファイルの作成を依頼することもできます。VS Code では **Configure Chat → Generate Agent Instructions**、Copilot CLI では `/init` など、環境ごとに方法が異なります。
>
> ひな形や出発点として、指示ファイル、カスタムエージェント、リソースが集まった [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示を確認する

このリポジトリには、中心となる `copilot-instructions.md` と、さまざまなタスク向けの `*.instructions.md` ファイルが用意されています。エディターまたは GitHub の Web UI で開いて確認します。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡単な説明と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** には **GitHub Actions Workflows** の指針もあります。いずれも Copilot とのやり取りに適用されます。
3. `.github/instructions` フォルダーを確認します。Astro、Drizzle データレイヤー、テストなどの指示があります。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` を確認します。この glob は、どのファイルに指示を適用するかをリポジトリ ルートからの相対パスで指定します。たとえば `**/*.test.ts` に一致する TypeScript テストが対象です。
5. このプロジェクト固有の単体テスト作成指示を確認します。
6. `.github/instructions/drizzle.instructions.md` の末尾まで読み、`unit-tests.instructions.md` などの指示ファイルや既存ファイルへのリンクを確認します。パスはリポジトリのルートではなく、指示ファイルの場所を基準にします。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** にはコーディング標準が記載されていますが、コード内のドキュメントに関する要件はまだありません。次の手順で TSDoc doc comment とファイル コメントのルールを追加します。

## リポジトリ標準を追加する

次は、この演習で行う唯一の編集です。プロジェクト全体のルールとして、TSDoc doc comment とファイル先頭のコメントを追加します。Cloud agent は、このハーネスの後半で割り当てる Issue に取り組む際にこの指示を使います。

編集前に、新しいブランチを作成します。Cloud agent は Issue の対象ブランチから指示を読み取りますが、編集はブランチ上で行います。

1. Codespace のターミナルで、ブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. `.github/copilot-instructions.md` を再度開きます。
3. 27行目付近にある **Code formatting requirements** セクションを探します。コーディング標準はありますが、コード内ドキュメントのルールがないことを確認します。
4. 既存の標準の直後に、次の Markdown を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

5. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで見たように、リポジトリ全体の標準は `.github/copilot-instructions.md` に、言語やファイル種類、特定のタスク向けの指示は `*.instructions.md` に記載できます。今回追加した doc comment のルールのようなプロジェクト全体の標準には、リポジトリ レベルのファイルが適しています。

## 指示の更新を commit、push、マージする

Cloud agent は、Issue の対象ブランチから指示ファイルを読み込みます。次の演習では `main` からブランチを作成するため、変更した指示を `main` にマージしておく必要があります。

1. ファイルをステージして commit します。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチを push します。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` への pull request を作成し、マージします。次の演習で割り当てる Issue に cloud agent が取り組む際に、更新した指示が使われます。

> [!TIP]
> このワークショップでは `main` に直接作業してもかまいません。その場合はブランチを作成せず、`main` に直接 commit します。ここでは実際のプロジェクトの手順に近づけるため、ブランチを使います。

## まとめと次のステップ

このプロジェクトで Copilot が指示ファイルからコンテキストを取得する仕組みを確認し、`.github/copilot-instructions.md` に新しい標準を追加しました。後の演習で cloud agent が作成する PR に、その標準が反映されていることを確認します。

次は、[最初の Issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot をカスタマイズする指示ファイル][instruction-files]
- [カスタム指示を作成するためのベストプラクティス][instructions-best-practices]
- [Copilot のカスタム指示を改善する5つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot - 指示ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
