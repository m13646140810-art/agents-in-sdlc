---
title: "レッスン 1 - GitHub Copilot CLI のインストール"
description: "Codespace に Copilot CLI をインストールして認証し、プロジェクトの概要を把握して、用意されたフィルター Issue を見つけます。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

[GitHub Copilot CLI][about-copilot-cli] は、ターミナルで動作する強力なエージェント型コーディング アシスタントです。コードベースの調査、コードの生成、コマンドの実行、外部ツールとのやり取りをすべてコマンドラインから行えます。タスクを任せたり変更を依頼したりしながら、集中して作業できます。最初の手順は CLI のインストールです。使い慣れたツールを使ってインストールできます。

このレッスンでは、次のことを行います。

- npm で GitHub Copilot CLI をインストールする。
- GitHub アカウントで認証する。
- ワークショップ リポジトリを信頼して、簡単な会話を試す。
- 組み込みの GitHub MCP サーバーでフィルター機能の Issue を見つける。

## シナリオ

チームでは、増え続けるバックログを処理するために AI エージェントを使い始めています。Copilot CLI を使うと、多くの開発者が日常的に作業するターミナルでその機能を利用できます。このレッスンでは、残りのワークショップで使えるようにインストールと認証を行います。

## Copilot CLI をインストールする

Copilot CLI は [npm][install-cli]、WinGet、Homebrew でインストールできます。GitHub Codespaces には Node.js があらかじめインストールされているため、ここでは npm を使います。

1. Codespace に戻り、ターミナルを開きます。
2. Node.js がインストールされ、必要なバージョンを満たしていることを確認します。

   ```bash
   node --version
   ```

   バージョン 24 以上が表示されます。

3. Copilot CLI をグローバルにインストールします。

   ```bash
   npm install -g @github/copilot
   ```

4. インストールを確認します。

   ```bash
   copilot --version
   ```

   バージョン番号が表示されます。

## GitHub で認証する

Copilot CLI を初めて起動するとき、GitHub アカウントでの認証が求められます。

1. Copilot CLI を起動します。

   ```bash
   copilot
   ```

2. 認証を求められた場合は、device code の指示に従って認証し、Copilot CLI にアクセスを許可します。
3. Copilot CLI に次のプロンプトが表示されます。

   ```plaintext
   Copilot can read files in this folder and, with your permission, edit them or run code and shell commands. It will remember your permissions for the rest of this session.

   Do you trust the files in this folder?
   ```

4. パスが Tailspin Toys リポジトリであることを確認し、**Yes, and remember this folder for future sessions** を選択して信頼します。

> [!NOTE]
> Codespace では、GitHub セッションを使ってすでに認証されている場合があります。認証を求められずに Copilot CLI が起動すれば、そのまま進めてください。

## 概要を把握する

通常のシェル プロンプトで入力するコマンドは、Codespace で直接実行されます。Copilot CLI の起動後は、自然言語をエージェントに送り、slash command で会話を操作します。

1. `/model` を入力し、矢印キーで **Auto** を選び、<kbd>Enter</kbd> を押します。もう一度 <kbd>Enter</kbd> を押して確定します。
2. `/help` を入力し、インストール済みバージョンのコマンドを確認してから、<kbd>Esc</kbd> を押してヘルプを閉じます。
3. Copilot に簡単な質問をして、動作を確認します。

   ```plaintext
   What are the key files in this project?
   ```

4. 回答を読み、Copilot がリポジトリを調査してから答えることを確認します。
5. `/mcp list` を入力し、組み込みの GitHub MCP サーバーが使えることを確認します。
6. 次のプロンプトでフィルター機能の Issue を探します。

   ```plaintext
   Using GitHub MCP, find the issue in this repository titled "Allow users to filter games by category and publisher." Give me its URL and a short summary. Don't change anything.
   ```

7. URL を開いて Issue を読みます。小さな変更を終えた後にこの Issue に取り組みます。

> [!TIP]
> 通常の Copilot CLI セッションは、ターミナルで現在チェックアウトされているブランチを使い、自動的に worktree を作成しません。変更を始める前に機能ブランチを作成します。

## ワークショップ用のショートカットを使う

Copilot CLI は通常、許可されている範囲外のツールを使う前に確認を求めます。このワークショップでは、Codespace 内の確認を省略するため、ユーザーが承認したショートカット `--yolo` を付けて再起動します。

> [!CAUTION]
> `--yolo` を指定すると、完全な自動権限 (`--allow-all-tools`、`--allow-all-paths`、`--allow-all-urls`) が有効になります。Codespace や VM などの分離環境でのみ使用し、日常の開発用の既定値として alias に設定しないでください。詳しくは[ツール利用の許可と拒否][allow-all-warning]を参照してください。

後のレッスンで Issue や pull request を操作できるように、`--enable-all-github-mcp-tools` を指定すると、読み取りと書き込みを行う GitHub MCP ツールが有効になります。Codespace からローカル コンピューターへのアクセスは制限されていますが、認証済みの GitHub リソースは実際のものです。公開やマージの前に変更を確認してください。

1. `/exit` で Copilot CLI を終了します。
2. リポジトリのルートから再起動します。

   ```bash
   copilot --yolo --enable-all-github-mcp-tools
   ```

3. Copilot にプロジェクトについて簡単な質問をし、会話が動作することを確認してから `/exit` で終了します。

Copilot は会話を自動的に保存します。後で指示を変更したりエージェントを追加したりした後、`copilot --resume` を使うと、同じ機能の会話とブランチに戻れます。

## まとめと次のステップ

GitHub Copilot CLI をインストールして認証しました。次のことを行いました。

- npm で GitHub Copilot CLI をインストールした。
- GitHub アカウントで認証した。
- ワークショップ リポジトリを信頼し、簡単な会話を試した。
- 組み込みの GitHub MCP サーバーでフィルター機能の Issue を見つけた。

次は、[最初の小さな変更][next-lesson]を始め、Copilot CLI でゲームカードに星評価を表示します。

## リソース

- [GitHub Copilot CLI のインストール][install-cli]
- [GitHub Copilot CLI について][about-copilot-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-add-star-rating/
[install-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[allow-all-warning]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli#allowing-and-denying-tool-use
