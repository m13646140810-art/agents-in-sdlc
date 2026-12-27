---
title: "レッスン 12 - GitHub Pages でサイトをデプロイする"
description: "GitHub Copilot app で Pages ワークフローを設定し、pull request をレビューして、Space Quiz の公開を確認します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

GitHub Pages にデプロイして、Space Quiz を一般公開しましょう。Copilot はワークフローの準備とデプロイを支援しますが、変更をレビューし、サイトが公開されたことを確認するのは開発者の役割です。

このレッスンでは、次のことを行います。

- GitHub Pages へのデプロイを設定するよう Copilot に依頼する。
- マージ前にワークフローと pull request をレビューする。
- デプロイの進行を確認し、公開されたサイトを検証する。

## シナリオ

Space Quiz はすでに GitHub リポジトリにありますが、簡単に試せる場所が必要です。GitHub Pages に単一ファイルのサイトを公開すると、サーバーや実行時の依存関係を追加せずに、公開 URL から利用できるようになります。

## デプロイの準備を Copilot に依頼する

> [!WARNING]
> pull request の作成では、コードの commit と push が行われる場合があります。プロンプトを送信する前に、承認設定と対象リポジトリを確認してください。**Approve all** が有効な場合、別途確認を求められないことがあります。

`space-quiz` の Copilot app セッションで、次のプロンプトを送信します。

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## ワークフローと pull request をレビューする

1. README がない場合にのみ追加されたことを確認します。
2. ビルドとデプロイの手順、トリガー、権限など、pull request の変更をレビューします。
3. ワークフローがマージされていない pull request ではなく、既定のブランチからデプロイすることを確認します。
4. 修正があれば依頼し、更新された差分をレビューします。マージを承認する前に、必要な pull request チェックが成功するまで待ちます。

## マージとデプロイを承認する

> [!WARNING]
> 次のプロンプトは、レビュー済みの pull request のマージ、リポジトリの Pages 設定変更、サイトの公開をエージェントに許可します。レビューを完了し、リポジトリと pull request を確認してから送信してください。承認設定によっては、別途確認されずに実行される場合があります。

`<PR_NUMBER>` をレビューした pull request の番号に置き換えてから、別のプロンプトとして送信します。

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![3段階の図。Space Quiz の pull request がマージされた状態、Build website・Upload artifact・Deploy to Pages の各手順が成功した GitHub Actions の Deploy website 実行、yourname.github.io/space-quiz/ で公開された Space Quiz を示しています。](../../../_images/first-steps-app-pages-deploy.svg)

## デプロイを確認する

1. GitHub Actions のデプロイ実行が成功するまで確認します。
2. 報告された URL を開き、Space Quiz が読み込まれることを確認します。

エージェントが Pages の有効化や pull request のマージを実行できない場合は、具体的な手順に従ってください。デプロイが成功し、公開サイトが読み込まれるまでタスクは完了していません。

## まとめと次のステップ

Space Quiz を公開し、エージェントの報告だけに頼らず、サイトが表示されることを確認しました。次は[レッスン 13「レビューと次のステップ」][next-lesson]に進みます。

[next-lesson]: ../13-review/
