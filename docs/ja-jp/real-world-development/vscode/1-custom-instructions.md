---
title: "演習 1 - カスタム指示 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Agent mode →][next-lesson]

生成 AI を使うとき、コンテキストは重要です。タスクを特定の方法で実行する必要がある場合や、Copilot が知っておくべき背景情報がある場合は、その情報を参照できるようにします。[指示ファイル][instruction-files]を使うと、コード生成の方法を Copilot に伝えられます。

この演習では、次のことを行います。

- リポジトリのカスタム指示とパス固有の指示ファイルが、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準を Copilot に伝える方法を確認する。
- 現在の指示を使って、フィルター機能の最初のデータ スライス (publishers helper) を生成する。
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加する。
- 同じプロンプトを再実行し、新しい標準が生成コードに反映されることを確認する。
- 次の演習で更新したガイダンスを使えるように、指示とフィルター機能の作業を `main` にマージする。

> [!CAUTION]
> 生成コードが設定した標準の一部に従わない場合があります。Copilot は確率的に動作するためです。この演習では、指示を更新した後に動作の傾向がどう変わるかを確認します。出力を文字単位で一致させることが目的ではありません。

## 指示ファイル

### シナリオ

Tailspin Toys には、次の開発プラクティスがあります。

- データレイヤーには常に単体テストを用意する。
- UI はダークモードにし、現代的な外観にする。
- TSDoc doc comment でコードを文書化する。
- 各ファイルの先頭に、ファイルの役割を説明するコメントを追加する。

指示ファイルを使って、Copilot がこれらのプラクティスに沿って作業するための情報を提供します。

### カスタム指示

カスタム指示を使うと、Copilot にコンテキストと設定を与え、コーディングスタイルや要件を理解させることができます。希望するコーディング規約、ライブラリ、コードに含めるコメントの種類などを指定できます。リポジトリ全体または特定のファイル種類に適用できます。

指示ファイルには次の2種類があります。

- `.github/copilot-instructions.md` は、リポジトリに対する**すべての**リクエストで Copilot に送信されるファイルです。プロジェクト全体に関わる情報を記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル種類に適用する指示です。TypeScript、Astro、UI コンポーネント、単体テストなどのガイドラインを記載できます。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat のコード生成に使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリ全体の指示と `applyTo` frontmatter を持つ `*.instructions.md` ファイルを使用します。
>
> Copilot は AGENTS.md や CLAUDE.md など、ほかの標準の指示ファイルもサポートします。

### 指示ファイルを管理するためのベストプラクティス

スタータープロジェクトの例は、指示ファイルの代表的な構成を示しています。

- `copilot-instructions.md` には、プロジェクトの説明、構成、共通のコーディング標準などを記載します。
- `*.instructions.md` には、テスト、Astro コンポーネント、データレイヤーなど、ファイル種類やタスク固有のガイダンスを記載します。
- 自然な言葉を使い、明確なガイダンスとコード例を示します。

指示ファイルの作り方に唯一の正解はありません。試しながら、プロジェクトに合う方法を見つけてください。

> [!TIP]
> GitHub Copilot を使う各プロジェクトに、充実した指示ファイルを用意してください。このプロジェクトには [UI 更新][ui-instructions]や [Astro][astro-instructions] などの指示があります。
>
> Copilot に指示ファイルを生成してもらうこともできます。VS Code では **Configure Chat → Generate Agent Instructions**、Copilot CLI では `/init` など、環境ごとに方法が異なります。
>
> ひな形や出発点として、指示ファイル、カスタムエージェント、リソースが集まった [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

変更前に、スタータープロジェクトに含まれる指示ファイルを確認し、その影響を把握します。

1. Codespace に戻ります。
2. `.github/copilot-instructions.md` を Codespaces エディターで開きます。ターミナルではなくエディターを使います。
3. プロジェクトの説明とガイダンスを確認します。このファイルの指示は、このリポジトリでの Copilot とのすべてのやり取りに適用されます。
4. `.github/instructions` フォルダーにあるファイルを確認します。Astro、Drizzle、テストなどの指示があります。
5. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` がどのファイルに指示を適用するかを決める glob であることを確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの指示ファイルや既存ファイルへのリンクを確認します。大きな指示を再利用できる小さなファイルに分け、Copilot に例を示せます。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** にはコーディング標準が記載されていますが、コード内ドキュメントのルールはありません。次の手順で TSDoc doc comment とファイル コメントのルールを追加します。

## 変更用のブランチを作成する

ベストプラクティスに従い、変更用のブランチを作成します。

1. 前の演習で使った Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. ブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 指示を更新する前に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 次の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。モードとモデルは演習ごとに指定します。

カスタム指示の影響を確認するため、現在の指示ファイルでプロンプトを実行します。後で指示を更新し、同じプロンプトを再実行して結果を比較します。

1. 前の演習で開いたエディター タブを閉じ、Copilot が必要なコンテキストだけを参照するようにします。
2. `src/lib/publishers.ts` を開き、ヘルパーの配置先を示します。
3. Chat ビューのエージェント ドロップダウンで **Agent** を選択し、ファイルを変更できるようにします。

   ![Chat ビューの agent picker](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot がプロジェクトを調査し、ヘルパーとテストなどのファイルを更新します。
6. 提案されたヘルパーは型付き関数で、最初の引数に `db` クライアントを取り、型付きの publisher 配列を返します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` の規約に基づいています。
7. 生成コードには TSDoc doc comment とファイル先頭のコメントがないことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示がなくても doc comment を追加する場合があります。その場合も、指示の更新後に一貫性が向上することを確認するのが目的です。

## リポジトリ標準を追加する

`.github/copilot-instructions.md` は、プロジェクト全体の情報を Copilot に提供します。コード提案を改善するため、コーディング標準を追加します。

1. `.github/copilot-instructions.md` を開きます。
2. **Code formatting requirements** セクションを探します (27行目付近)。既存の標準にはコード内ドキュメントのルールがありません。
3. 既存の標準の直後に次の Markdown を追加し、ファイルを保存します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

> [!TIP]
> リポジトリ全体に適用する指示は `.github/copilot-instructions.md` に、言語やファイル種類、特定のタスク向けの指示は `*.instructions.md` に記載します。今回追加した doc comment のルールのような標準は、リポジトリ レベルのファイルに適しています。

## プロンプトを再実行して違いを確認する

1. Copilot Chat に戻り、**New Chat** を選択して会話を新しくします。
2. `src/lib/publishers.ts` を選択し、Copilot に適切なファイルを参照させます。
3. 前と同じプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 生成されたファイルの先頭に、次のようなコメントがあることを確認します。

   ```typescript
   /**
    * Tailspin Toys のクラウドファンディング プラットフォーム用 publisher データアクセス ヘルパー。
    * データベースから publisher 情報を取得する関数を提供します。
    */
   ```

5. 関数にも、次のような TSDoc コメントがあることを確認します。

   ```typescript
   /**
    * すべての publisher の ID と名前を含む一覧を返します。
    *
    * @param db - Drizzle データベース クライアント。
    * @returns publisher オブジェクトの配列を返す Promise。
    */
   ```

Copilot に新しいプロジェクト標準を伝え、次の演習で使う実際のコードに適用できました。

## 指示を commit してブランチを push する

指示ファイルもほかのファイルと同様に、ソース管理を使って管理します。

1. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押し、新しいターミナルを開きます。
2. ターミナルで `git status` を実行し、指示とヘルパーの変更を確認します。
3. 指示ファイルと、ヘルパーの基盤として Copilot が変更したファイルをステージして commit します。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status にテストなどの追加変更が表示された場合は、そのファイルも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリに push します。

   ```bash
   git push -u origin custom-instructions
   ```

## pull request を作成してマージする

ブランチを push したら、指示の更新に関連する Issue を解決する pull request を作成します。GitHub のツールが接続されているため、Issue を検索し、PR を作成して、マージするよう Copilot に依頼できます。

> [!NOTE]
> Copilot に GitHub 上の操作を依頼するのは初めてです。テンプレート プロジェクトでは GitHub のツールがワークスペースに接続済みです。初回利用時に VS Code が GitHub へのサインインを求める場合があります。画面の手順に従ってください。後の演習では、この接続の仕組みである Model Context Protocol (MCP) を学びます。

1. Codespace で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、agent picker で **Agent** が選択されていることを確認します。
3. 指示ファイルの更新と publishers helper の追加を説明する PR を現在のブランチから作成するよう、次のプロンプトで依頼します。

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. GitHub の操作を許可するよう求められた場合は、コマンドを確認して適切なものを許可します。
5. PR が作成されたら、次のプロンプトでマージし、ローカルのブランチを `main` に戻すよう依頼します。

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

6. GitHub の操作とシェル コマンドを許可するよう求められた場合は、内容を確認して許可します。

これで Copilot の助けを借りて PR を作成し、マージできました。

## まとめと次のステップ

Copilot が指示ファイルを参照する方法を確認し、VS Code の Copilot Chat を使って次の作業を行いました。

- 現在の指示のままコード生成プロンプトを送り、Copilot の出力を確認した。
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加した。
- 同じプロンプトを再実行し、生成コードに新しい標準が反映されることを確認した。
- 指示の更新と helper の基盤を commit して `main` に push し、次の演習で使えるようにした。

次は [agent mode][next-lesson] で指示を活用し、コードベース全体に機能を追加します。

## リソース

- [GitHub Copilot のカスタマイズに使う指示ファイル][instruction-files]
- [カスタム指示のベストプラクティス][instructions-best-practices]
- [Copilot のカスタム指示を改善する5つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム指示][personal-instructions]
- [Awesome Copilot - 指示ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://awesome-copilot.github.com/
