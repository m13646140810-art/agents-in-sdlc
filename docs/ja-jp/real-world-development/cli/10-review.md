---
title: "レッスン 10 - 振り返りと次のステップ"
description: "Copilot CLI のワークフロー、2つの pull request、再利用可能なカスタマイズを振り返り、追加のリソースを確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot CLI を使い、Tailspin Toys の一連のワークフローに取り組みました。次のことを行いました。

- Codespace を準備し、Copilot CLI をインストールして、プロジェクトを調べ、用意されたフィルター機能の Issue を確認した。
- 星評価を追加し、転送したブラウザーで結果を確認して、最初の pull request (PR) を手動でマージした。
- フィルター機能の Issue から始め、Plan モードでアプローチを決めて、Autopilot モードで構築し、Interactive モードでレビューした。
- カスタム指示でエージェントをガイドし、既存の `quality-checks` スキルをカスタマイズして、単体テスト、lint、型チェックを実行した。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーでフィルター機能を調べた。
- 要件、テストカバレッジ、スキルの結果、ブラウザーでの証拠を確認する品質保証 (QA) カスタムエージェントを作成して選択した。
- フィルター機能の変更全体をレビューし、Agent Merge を使って PR を処理した。
- コンテキスト、モデル、共有、cloud agent への任意の委任に役立つスラッシュ コマンドを確認した。

## リリースしたもの

ワークショップでは2つの PR を作成しました。どちらも最新の `main` を基にした別々のブランチで作業します。

1. **星評価:** 既存の `starRating` と、評価がないことを明示する表示をゲームカードに追加します。
2. **フィルター機能と品質ワークフロー:** フィルター機能を実装し、指示を更新して機能に適用し、`quality-checks` のレポートをカスタマイズし、QA プロファイルと関連するテストを追加します。

フィルター機能の計画から PR の作成まで、同じ会話とブランチを使いました。ワークショップを簡潔にするため、関連する作業を1つの PR にまとめました。

## 検証方法の違い

自動テスト、手動のブラウザー確認、MCP を使った Copilot によるブラウザー確認など、複数の方法でコードを検証しました。`quality-checks` スキルは単体テスト、lint、型チェックを実行し、更新した形式で結果を報告しました。QA では、これらの結果と要件およびテストカバレッジのレビューを組み合わせました。

追加したテストは、実際の不足を補う必要があります。追加テストが不要という QA の結果が正しい場合もあります。マージを承認する前にコードと検証結果を確認し、変更後は関連する結果を更新してください。

## ベストプラクティス

Copilot に与えるコンテキストとツールは、作業に影響します。このワークショップでは、指示を更新し、スキルをカスタマイズし、QA プロファイルを作成して、MCP サーバーを設定しました。これらのカスタマイズは会話間で再利用し、チームのニーズに合わせて調整してください。指示は標準を定め、スキルは繰り返し行うタスクを説明し、カスタムエージェントは専門家の役割を定義し、MCP サーバーは外部ツールに接続します。エージェントの要約だけでなく、変更とツールの実際の結果を確認してください。

タスクに合う**モードとモデル**を選びます。構築前にアプローチを検討するときは **Plan**、小さな変更に関与し続けるときは **Interactive**、範囲が明確なタスクには **Autopilot** を使います。定型的な変更には高速なモデル、複雑な作業には高性能なモデルを選びます。

コンテキストは、インフラストラクチャと同じくらい重要です。何を、なぜ、どのように構築するかを明確に伝えると、結果が大きく変わります。

## さらに確認すること

基本的なワークフローを学習しました。Copilot CLI には、ほかにも次の機能があります。

- `/review` を使って、コードレビューエージェントに変更を分析してもらう。
- `/rubber-duck` で問題について話し合い、別の視点を得る。
- `/fleet` で独立したサブタスクを並行して処理する。
- `/worktree` で別のタスクを分離する。
- `/delegate` でタスクを Copilot cloud agent に送る。

## 次のステップ

ツールを使いこなす最良の方法は、使い続けることです。実稼働のコード、趣味のコード、長年作りたいと思っていた小さなアプリで活用してください。学んだことをチームと共有し、チームからも学びましょう。そして、ドキュメントを確認してください。

ターミナルから Tailspin Toys を拡張するには、オプションの [Foundry Backer Concierge シリーズ][foundry]に進みます。ほかの環境での作業も確認するには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、または [Copilot cloud agent ワークショップ][cloud]を参照してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI のカスタマイズ][customize-cli]
- [Copilot CLI での pull request の管理][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
