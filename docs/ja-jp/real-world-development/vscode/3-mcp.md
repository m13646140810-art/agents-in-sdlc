---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: Agent mode][previous-lesson] · [次のレッスン: カスタムエージェント →][next-lesson]

Agent mode でフィルター機能を構築しました。pull request を開く前に、ブラウザーで実際に動作することを確認します。自分でアプリを操作する代わりに、**Playwright MCP サーバー**を接続し、Copilot にブラウザーで機能をテストさせます。その後、ブランチを公開して PR を作成します。

この演習では、次のことを行います。

- Model Context Protocol (MCP) と、MCP サーバーが Copilot にツールを追加する方法を学ぶ。
- Playwright MCP サーバーをワークスペースに追加する。
- Copilot にブラウザーでフィルター機能を手動テストするよう依頼する。
- ブランチを公開し、フィルター機能の pull request を開く。

## Model Context Protocol (MCP) とは

Copilot がエディターの外部にアクセスできると、agent mode はさらに便利になります。Model Context Protocol (MCP) は、エージェントが外部ツールやサービスとやり取りするための標準的な方法です。

![Agent mode がコンテキスト、LLM、MCP サーバーや VS Code 拡張機能から提供されるツールと連携する仕組みの図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) を使うと、AI エージェントは外部のツールやサービスと通信できます。MCP によって、最新情報を取得したり (resources)、ユーザーに代わって操作したり (tools) できます。

MCP サーバーは、AI エージェントと外部ツールやサービスをつなぎます。既存の API や NPM パッケージなどのローカル ツールへのアクセスを管理します。各 MCP サーバーは、エージェントが使える別々のツールやリソースを提供します。

よく使われる MCP サーバーを次に示します。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub リポジトリの管理 API にアクセスし、リポジトリや Issue、pull request の作成・更新などを行えます。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright を使ってブラウザーを自動操作し、ページへの移動、フォームへの入力、ボタンの選択などを行えます。

ほかにも多くの MCP サーバーがあります。GitHub はエコシステム内での発見と貢献を促進するために [MCP registry](https://github.com/mcp) をホストしています。

> [!CAUTION]
> MCP サーバーは、プロジェクト内のほかの依存関係と同様に扱ってください。使用する前にソースコードを確認し、発行元を検証して、セキュリティへの影響を検討します。信頼できるサーバーだけを使い、機密リソースや操作へのアクセス許可には注意してください。

## MCP の設定を確認する

`.vscode/mcp.json` は、この VS Code ワークスペースで利用できる MCP サーバーを設定します。

1. Codespace で `.vscode/mcp.json` を開きます。
2. すでに設定されている `github` サーバーを確認します。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

この `github` エントリはプロジェクト テンプレートに含まれています。前の演習で Copilot が Issue のバックログを読み取れたのはそのためです。[リモート GitHub MCP サーバー][remote-github-mcp-server]を使うため、ローカルにインストールする必要はありません。VS Code は HTTP で接続し、Copilot が最初にツールを使うとき GitHub で認証します。

## Playwright MCP サーバーを追加する

[Playwright MCP サーバー][playwright-mcp-server]を追加すると、Copilot が操作できるブラウザーを利用できます。

1. `.vscode/mcp.json` の `github` と並べて `playwright` エントリを追加します。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. ファイルを保存します。

`github` はリモート サーバーですが、`playwright` はローカル サーバーです。VS Code は `npx @playwright/mcp@latest` を実行して起動します。`--headless` は画面を表示せずにブラウザーを実行します。デスクトップ画面のない Codespace ではこのオプションが必要です。

> [!NOTE]
> Tailspin Toys はエンドツーエンド テストに Playwright を使っているため、ブラウザーは通常すでにインストールされています。Copilot がブラウザー不足を報告した場合は、`npx playwright install chromium` を実行して、再度試してください。

## サーバーを起動して信頼する

VS Code は必要に応じて MCP サーバーを起動します。Copilot が初めてサーバーのツールを使うときにサーバーを開始し、信頼するか確認します。

1. `.vscode/mcp.json` の `playwright` エントリの上に表示される **Start** を選択し、設定が正しいことを確認します。
2. VS Code がサーバーを信頼するか確認した場合は、設定をレビューして信頼できる場合に許可します。

手動での起動は任意です。省略した場合は、次の手順で Copilot がツールを初めて使うときに VS Code がサーバーを起動し、信頼を確認します。

## フィルター機能をテストする

Playwright MCP サーバーを使うと、Copilot はブラウザーを開いてページに移動し、フィルターを適用して結果を確認し、内容をまとめられます。会話を離れずに、機能が期待どおりに動作するかすばやく確認できます。

Playwright MCP サーバーはスクリーンショットではなく、ページの[アクセシビリティ ツリー][playwright-mcp-server]を使います。つまり、ボタン、リンク、リスト項目など、ラベル付きの構造化要素を使って推論します。簡単な機能確認を、アクセシビリティの簡易チェックにもできます。

サーバーを接続してアプリを起動した状態で、次のプロンプトを Copilot に送ります。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP サーバー経由でブラウザーを起動し、各手順を実行して結果を報告します。Issue の受け入れ条件と照らし合わせ、問題があれば質問してから pull request を作成します。

> [!NOTE]
> テストする前に、アプリが `http://localhost:4321` で実行されていることを確認します。開発サーバーを停止していた場合は再起動してください。初回は Playwright MCP サーバーがブラウザーをダウンロードすることがあります。不足が報告された場合は、`npx playwright install chromium` を実行して再試行します。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開して pull request を作成する

機能を確認できたら、チームがレビューできるように pull request (PR) を開きます。まず、`filtering-vscode` ブランチを公開します。

1. Codespace の **Source Control** パネルで Copilot の変更を確認します。
2. **+** を選択して変更をステージします。
3. **Sparkle** ボタンで commit message を生成します。

   ![Source Control パネルに Copilot の変更が表示された画面](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択してブランチをリポジトリに push します。

## pull request を作成する

pull request は github.com や GitHub CLI からも作成できます。ここでは GitHub Copilot に PR を作成してもらい、関連する Issue と結び付けます。

1. Copilot Chat パネルに移動し、**New Chat** を選択します。
2. GitHub ツールを使用できるよう、agent picker で **Agent** を選択します。
3. 次のプロンプトで PR の作成を依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 必要に応じて **Continue** を選択し、情報の取得や操作を許可します。GitHub ツールを初めて使うときは GitHub の認証を求められる場合があります。
5. Copilot が Issue を検索し、正しいものを見つけて PR を作成したことを確認します。
6. Copilot が生成したリンクを選択して PR をレビューします。まだマージしないでください。

## まとめと次のステップ

この演習では、次のことを行いました。

- Model Context Protocol (MCP) と、MCP サーバーが Copilot にツールを追加する方法を学んだ。
- Playwright MCP サーバーをワークスペースに追加した。
- ブラウザーでフィルター機能を手動テストした。
- ブランチを公開し、フィルター機能の PR を開いた。

MCP サーバーで機能をテストしました。次は、アクセシビリティ確認などの作業を効率化する[カスタムエージェントを作成します][next-lesson]。

## リソース

- [MCP とは何か、なぜ注目されているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code の MCP サーバー][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
