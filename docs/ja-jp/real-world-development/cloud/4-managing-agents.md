---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の演習では、Copilot cloud agent にユーザー体験の改善と機能追加を目的とした3つのタスクを依頼しました。cloud agent は非同期かつ自律的に動作しますが、タスクを監視することも重要です。

cloud agent に割り当てたタスクは、GitHub.com の[agents ページ][agents-page]などで管理できます。Mission control から、開いている pull request (PR) があるエージェント タスクを一覧表示し、実行内容を確認したり、進行中のセッションに追加の指示を送ったりできます。

このレッスンでは、次のことを行います。

- agents ページで cloud agent のタスクを監視する。
- 進行中のセッションに指示を送り、機能を追加する。

## シナリオ

ハイコントラスト モードを作成するようエージェントに依頼した後、チームはライト モードも追加したいと考えました。サイトのスタイルと切り替え機能を変更しているため、同時に実装するのが合理的です。エージェントの作業に追加の指示を送り、ライト モードも含めてもらいます。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの現在の状態を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)を開きます。
2. メイン ペインと左ペインにあるタスク一覧を確認します。割り当てたタスクには、コードのドキュメント化、ゲームを変更する API の生成、Web サイトへのハイコントラスト モード追加などがあります。
3. 実行中のタスクを選び、Copilot が行った作業を確認します。リポジトリのチェックアウト、作業環境の作成、MCP サーバーの設定、タスクを完了するための操作などが表示されます。

> [!NOTE]
> 表示される手順は、Copilot の作業状態や採用した方法によって異なります。

4. 右側の PR ペインも確認します。PR と変更ファイルを表示して、進捗を監視できます。

## Cloud agent に追加の指示を送る

現在のタスクを確認したら、ハイコントラスト モードを実装中の Copilot に、ライト モードも追加するよう依頼します。

1. ハイコントラスト モードのタスクを参照するセッションを選択します。タイトルは Copilot が付けた名前や作業状態に応じて異なります。

    ![Mission control のアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業が始まるまで数分待ちます。
3. **Steer active session while Copilot is working** ダイアログに、次のプロンプトを入力します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

    ![Agents ページで、作業中の cloud agent セッションに指示するダイアログを示す画面](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot が指示を受け取り、作業計画に含めたことを確認します。

## Copilot に作業を続けてもらう

Copilot は更新されたタスクの作業を続けます。メッセージを送った時点で実行中の手順が完了してから、新しい依頼を取り込みます。

前と同様に数分かかることがあります。その間に、これまでの演習で学んだことを振り返りましょう。

## まとめと次のステップ

Copilot cloud agent タスクを監視し、案内する中心的な場所である Copilot agents ページを確認しました。ここから進行中と完了済みのタスクを追跡し、実行内容をレビューし、進行中のタスクに追加の指示を送れます。

- Mission control と agents ページで cloud agent のタスクを監視した。
- 進行中のセッションに指示し、機能を追加するよう依頼した。

アクセシビリティ機能の作業が進む間に、次は[Copilot が作成した pull request を反復して改善します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
