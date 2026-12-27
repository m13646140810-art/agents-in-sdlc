---
title: "演習 2 - Copilot Agent Mode で機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションへの簡単な変更でも、通常は複数のファイルを更新し、テストを実行する必要があります。必要なファイルを探して変更し、テストを実行し、デバッグして、変更し忘れたファイルを見つけ、さらに更新する、といった作業が続きます。

こうした作業に役立つのが Copilot Agent Mode です。

Agent Mode は IDE 内でより自律的に動作します。開発者と同じように、まずプロジェクトの構成を調べ、必要な変更を行い、テストなどのタスクを実行して、検出した問題を自動的に修正します。Agent Mode を使って、サイトに機能を追加する方法を確認しましょう。

> [!NOTE]
> agent mode と cloud agent は名前が似ていますが、異なる種類のエクスペリエンスを提供します。Agent mode は IDE 内で作業し、すばやくフィードバックを得ながらやり取りできます。Cloud agent はチーム メンバーのように非同期で動作し、Issue と pull request を通じてやり取りします。

この演習では、次のことを学びます。

- Copilot Agent Mode がプロジェクトを調査し、関連ファイルを特定して、複数のファイルを連携して変更する方法。
- UI とデータレイヤーをまたいで新機能を実装する方法。
- コードベースにマージする前に、生成された変更とテストをレビューする方法。

## シナリオ

ゲームの一覧が増えてきたため、カテゴリーとパブリッシャーで絞り込めるようにします。前の演習では publishers helper を追加しました。ここでは Copilot Agent Mode を使って、残りのデータレイヤー、UI、テストを実装します。

## Tailspin Toys Web サイトを実行する

変更前に、Tailspin Toys の Web サイトを確認して現在の機能を把握します。

この Web サイトは、開発者をテーマにしたボードゲームのクラウドファンディング プラットフォームです。ゲームの一覧と詳細を表示します。Astro アプリ1つで構成され、ビルド時にページを静的 HTML としてレンダリングします。ページは frontmatter から Drizzle ORM を使ってローカル SQLite データベースを直接検索します。別のバックエンド API やクライアント側 UI フレームワークはありません。データアクセスの再利用可能な helper は `src/lib/` に置き、インタラクティブな機能には標準 DOM API を使う小さな Astro `<script>` を使用します。

### Web サイトを起動する

単一の Astro 開発サーバーを起動する `npm run dev` タスクが用意されています。Codespace で次の手順を実行します。

1. 前の演習の `main` ブランチにいることを確認します。
2. Codespace のターミナルを開き、<kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押します。
3. フィルター機能用のブランチを作成します。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーが起動すると、次のような URL が表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くダイアログが表示された場合は、**x** を選択して閉じます。

5. ターミナルに表示された Astro サーバーのアドレス `http://localhost:4321` を、<kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら選択して Web サイトを開きます。

> [!NOTE]
> Codespace のターミナルで localhost URL を選択すると、Codespace でホストされる Web サーバーへのプライベート トンネル `https://<your-codespace-name>-4321.app.github.dev/` に自動的に転送されます。

### Web サイトを確認する

Web サイトを起動したら、次の機能を確認します。

- **ホームページ**: タイトル、画像、説明を含むボードゲームの一覧を表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、パブリッシャー、カテゴリーなどの情報が表示されます。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に、Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択します。モードとモデルは各手順で指定します。

サイトの最初の実装は動作しますが、新しい機能を追加します。テンプレートからプロジェクトを作成すると、Issue のバックログも自動的に作られています。Copilot に内容を表示してもらいましょう。

1. Chat ビューの agent picker で **Agent** を選択します。Agent はプロジェクト全体の変更を計画・実装し、ターミナル コマンドを実行してツールを呼び出せます。

   ![Chat ビューの agent picker](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデルの一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> このワークショップの作成者が特定のモデルを推奨するわけではありません。作成時に Claude Sonnet 4.5 を使ったため、手順にも記載しています。提案内容を比較的一貫させ、学習しやすくすることが目的です。LLM は確率的に動作するため、説明と異なる提案が出ることがあります。これは正常です。

> [!NOTE]
> LLM の確率的な性質により、Copilot が異なる MCP コマンドを使う場合がありますが、タスクを完了できるはずです。

3. 次のプロンプトでバックログの Issue を表示するよう Copilot に依頼します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Issue 一覧を表示するコマンドを実行するよう求められたら **Continue** を選択します。
5. 生成された Issue の一覧を確認します。

Copilot がユーザーにとって有用だと判断した順に、Issue を優先付けしたことを確認します。

## 指示ファイルを確認する

コードの生成を依頼する前に、Copilot にコンテキストを与える指示ファイルを確認します。Web サイトの機能追加の方法を説明する [user interface (UI) 指示ファイル](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)を使います。

1. Codespace で `.github/instructions/ui.instructions.md` を開きます。
2. 機能追加のガイダンスを確認します。アーキテクチャ、コンポーネントの設計、テスト可能性、アクセシビリティに関する原則が含まれています。
3. Astro、Tailwind CSS、Drizzle など、各ファイル種類の指示へのリンクも確認します。

> [!TIP]
> 指示ファイルから、別の指示ファイルやプロジェクト ファイルを参照できます。パスは指示ファイルからの相対パスです。指示を再利用可能な小さなファイルに分け、例やテンプレートを示せます。

## フィルター機能を実装する

フィルター機能を完成させるには、少なくとも次の3つの変更が必要です。

- データレイヤー (`src/lib/`) のフィルター処理を追加または改善する。
- フィルター動作のテストを追加または更新する。
- ゲーム一覧ページにフィルター UI を追加する。

変更をマージする前に、テストが成功する必要があります。これらの作業を Copilot Agent Mode に依頼します。

1. 現在の会話を続けるか、**New Chat** を選択します。
2. **Add Context**、**Instructions**、**ui** を選択します。

   ![UI 指示ファイルを選択する画面](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューの agent picker で **Agent** が選択されていることを確認します。
4. モデルに **Claude Sonnet 4.5** が選択されていることを確認します。
5. バックログにある関連 Issue の要件に基づいて機能を実装するよう、次のプロンプトで依頼します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調べて関連ファイルを見つけ、データレイヤー、UI、テストを更新する様子を確認します。

   ![Copilot がプロジェクト ファイルを調査する画面](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトを調査し、ファイルを変更してテストを実行します。タスクの複雑さやコードベースによって数分かかる場合があります。作業中、エディターに **Keep** と **Undo** が表示されることがあります。作業完了後、変更をまとめて確認できます。作業中に選択する必要はありません。

7. テストの実行を求められたら **Continue** を選択します。

   ![テストの実行を確認する Copilot Chat のダイアログ](../../../_images/ex3-agent-mode-run-tests.png)

8. 途中で一時停止したりテストが失敗したりする場合があります。Copilot はエラーがなくなるまで、コード生成とテストを繰り返します。

   ![Copilot Agent Mode の Chat セッション](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot などの AI ツールが生成したコードをレビューすることは常に重要です。

10. Web サイトを起動しているブラウザーに戻り、新しい機能を確認します。
11. 動作とコードを確認したら、Copilot Chat で **Keep** を選択します。

## まとめと次のステップ

GitHub Copilot Agent Mode を使い、Tailspin Toys の Web サイトに機能を追加しました。

- UI とデータレイヤーにまたがる機能を実装した。
- プロジェクトを調査して関連ファイルを特定し、複数のファイルを連携して変更した。
- コードベースにマージする前に、生成された変更とテストをレビューした。

次は [Playwright MCP サーバーで機能をテストし][next-lesson]、pull request を開きます。

### 追加の演習 - ページネーションを実装する

ゲーム一覧が大きくなったら、ページネーションが必要になります。この演習のスキルを使い、Copilot にサイトのページネーションを依頼してみましょう。既存の指示ファイルなどのベストプラクティスに従い、ページあたりの項目数をユーザーが選べるようにするか固定するかを検討します。希望する実装に必要な情報をプロンプトに含めてください。Copilot に変更を依頼し、コンテキストを追加しながら反復するのは通常の作業方法です。

## リソース

- [Copilot の ask、edit、agent mode: 機能と使い分け][choose-mode]
- [VS Code の agent mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
