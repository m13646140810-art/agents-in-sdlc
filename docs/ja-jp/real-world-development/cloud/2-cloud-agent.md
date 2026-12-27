---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

技術的負債に悩んでいない組織はほとんどありません。未解決のセキュリティ問題、更新が必要なレガシーコード、実装する時間がなくバックログに残った機能要求などがあります。GitHub Copilot cloud agent は、コード更新や機能追加のようなタスクを自律的に実行します。作業が終わると、人間の開発者がレビューできる draft PR を作成します。時間のかかる作業を委任し、開発者はより大きな課題に集中できます。

この演習では、Copilot cloud agent を使って次のことを行います。

- コード生成用の環境をカスタマイズする。
- 操作を安全に行う方法を確認する。
- 範囲を明確にした Issue の重要性を学ぶ。
- Issue を Copilot に割り当てる。

## シナリオ

Tailspin Toys には、対応したい技術的負債があります。最初にサイトを作成した開発者はドキュメントを十分に整備しておらず、アプリケーションのエクスポートされた関数に TSDoc doc comment を追加したいと考えています。

また、デザイン チームはゲームを見つけやすくしたいと考えています。ゲームの詳細ページに同じカテゴリーの関連ゲームを表示し、UX の受け入れテストに使えるようにします。洗練された実装はまだ必要ありません。現在はほかに優先度の高い Issue があり、この作業は後回しになっています。

このように優先度が下がりやすい作業は、Copilot cloud agent に任せるのに適しています。非同期で作業を進めてもらい、開発者は別の作業に集中してから、成果をレビューできます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様にバックグラウンドでタスクを実行します。[GitHub Issue を Copilot に割り当てる](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)など、複数の方法で作業を依頼できます。割り当てると、Copilot は進捗を追跡する draft pull request を作成し、環境を設定してタスクを開始します。作業中でも完了後でもセッションを確認できます。提案された解決策のレビュー準備が整うと、PR で通知されます。

## 適切な範囲の指示が重要な理由

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。一見単純な操作にも複雑さが潜んでいるため、[cloud agent に依頼するタスクの範囲][cloud-agent-best-practices]を慎重に定めます。AI ペアプログラマーとして扱い、段階的に進めて、学びながら試し、結果に応じて調整してください。生成 AI を追加しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習で、カスタム指示が Copilot をガイドする方法を学びました。まだ確認していない場合は、cloud agent に作業を割り当てる前に、このリポジトリに含まれる指示ファイルを読み取り専用で確認してください。後でその影響を確認できます。

リポジトリの github.com の画面または Codespace で、次のファイルを開きます。

- `.github/copilot-instructions.md`: **Code standards** を確認し、TypeScript の規約と TSDoc doc comment の要件に注目します。
- `.github/instructions/unit-tests.instructions.md`: `applyTo` frontmatter を確認します。`**/*.test.ts` に一致するファイルに適用されます。

次の演習で **Code lacks documentation** Issue を cloud agent に割り当てたら、指示ファイルに基づいた TSDoc、TypeScript の規約、ファイル先頭のコメントが反映されているか確認します。後のレッスンでも PR のレビュー時に触れます。

## Copilot cloud agent の開発環境を設定する

コード作成には、必要な開発ツールや依存関係を準備する環境が必要です。Copilot にタスクを割り当てる場合も同じです。

Cloud agent は作業環境に GitHub Actions を使います。`.github/workflows/copilot-setup-steps.yml` に[セットアップ ワークフロー][setup-workflow]を作成すると、必要なツールや依存関係を利用できるように環境をカスタマイズできます。この演習では、学習用にあらかじめ設定されています。Node.js、プロジェクトの依存関係、エンドツーエンド テスト用のブラウザー、Astro アプリの SQLite データベースを用意します。

```yaml
name: "Copilot Setup Steps"

# リポジトリの "Actions" タブからセットアップ手順をテストできます。
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 手順に必要な最小限の権限を設定します。Copilot は操作用の独自トークンを受け取ります。
    permissions:
      # 依存関係のインストールなどでセットアップ手順中にリポジトリをクローンする場合は、`contents: read` 権限が必要です。クローンしない場合は、手順の完了後に Copilot が自動で行います。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js (アプリ全体は Astro + Drizzle/libSQL です)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # ビルドとテスト用のデータを用意するため、ローカル SQLite データベースを移行して初期データを投入します。
      - name: Set up the database
        run: npm run db:setup
```

一般的な GitHub Actions ワークフローと同様ですが、次の点に注目してください。

- `copilot-setup-steps` というジョブが1つあり、Copilot が PR の作業を始める前に実行されます。
- `workflow_dispatch` トリガーを使うため、Copilot の実行を待たずにリポジトリの **Actions** タブから手動でテストできます。

## ドキュメントを追加する

ドキュメントは重要ですが、古くなっていたり不足していたりするプロジェクトは少なくありません。ドキュメントの不足は生産性を下げ、保守や新しい開発者の受け入れを難しくします。Copilot はドキュメントの作成に役立つため、この技術的負債は cloud agent に任せるのに適した Issue です。

1. 新しいブラウザー タブで github.com のリポジトリを開きます。
2. **Issues** タブ、次に **New issue** を選択します。
3. **Blank issue** を選択します。
4. **Title** に `Code lacks documentation` と入力します。
5. **Description** に次の内容を入力します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

6. **Create** を選択して Issue を作成します。
7. 右側の **Assign to Copilot** を選択して割り当てダイアログを開き、**Assign** を選択します。

    ![Issue に Copilot を割り当てる](../../../_images/shared-assign-copilot.png)

    ![Issue の Copilot 割り当て詳細](../../../_images/ex4-assign-copilot-details.png)

8. **Pull Requests** タブを選択し、新しく作成された PR を開きます。タイトルは `[WIP]: Code lacks documentation` のようになります。表示されない場合は、少し待ってからブラウザーを更新します。
9. 数分後に Copilot が作成した todo リストを確認します。

> [!NOTE]
> Copilot が環境を作り、プロジェクトを分析して作業計画を決めるため、PR に todo リストが表示されるまで数分かかる場合があります。

10. todo リストと、Copilot が完了する予定のタスクを確認します。
11. pull request のタイムラインを下にスクロールし、Copilot が Issue の作業を開始したことを確認します。
12. **View session** ボタンを選択します。

    ![Copilot セッションを表示する](../../../_images/ex4-view-session.png)

13. ライブ セッションを確認します。Copilot がコードを調べ、状態を理解し、計画を決めて実装する様子を確認できます。

> [!CAUTION]
> 更新された表示を確認するために、ブラウザー ウィンドウを更新する必要がある場合があります。

完了まで数分かかる場合があります。cloud agent の主な利点は非同期で作業できることです。その間に別の作業を進めるため、もう1つのタスクを Copilot cloud agent に割り当ててから、アプリケーションの機能追加に取り組みます。

## ゲーム詳細ページに関連ゲームを追加する

cloud agent の利点の1つは作業を分けられることです。デザイン チーム向けの関連ゲーム機能が短時間で済む場合でも、その間に別の作業ができます。cloud agent に割り当てましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブ、**New issue**、**Blank issue** の順に選択します。
3. **Title** に `Show related games on the game details page` と入力します。
4. **Description** に次の内容を入力します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

5. **Create** を選択して Issue を作成します。
6. 右側の **Assign to Copilot** を選択し、割り当てダイアログで **Assign** を選択します。

    ![Issue に Copilot を割り当てる](../../../_images/shared-assign-copilot.png)

まもなく Issue の最初のコメントに 👀 が表示されます。Copilot がタスクに取り組んでいることを示す印です。

![Copilot が Issue に取り組んでいることを示す目の絵文字](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は2つ目の依頼にも取り組んでいます。cloud agent はソフトウェア エンジニアと同様にバックグラウンドで作業するため、常に監視する必要はありません。完了後にレビューできます。次はカスタムエージェントを確認して使用します。

## まとめと次のステップ

[GitHub Copilot cloud agent][copilot-agents] を使って、Issue を Copilot に割り当て、非同期で対応させる方法を学びました。技術的負債の解消、新機能の作成、コードの移行などを依頼できます。次のことを行いました。

- コード生成用の環境をカスタマイズする方法を確認した。
- 操作を安全に行う方法を学んだ。
- 範囲を明確にした Issue の重要性を確認した。
- Issue を Copilot に割り当てた。

cloud agent がバックグラウンドで作業する間に、次は[カスタムエージェントの作成と使用][next-lesson]に進みます。[Cloud agent では MCP サーバー][cloud-agent-mcp]と、前の演習で確認したカスタム指示も使用できます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent セットアップ ワークフローのベストプラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
