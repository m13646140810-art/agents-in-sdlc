---
title: "演習 4 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

GitHub Copilot の[カスタムエージェント][custom-agents-concept]を使うと、開発ワークフローの特定のタスクや分野に合わせた AI アシスタントを作成できます。リポジトリの `.github/agents` にある Markdown ファイルでエージェントを定義し、特定の作業を効果的に進めるための指示、ベストプラクティス、コーディング パターン、専門知識を提供します。チームの知識を再利用可能なエージェントにまとめられます。たとえば、[WCAG][wcag] 準拠を確認するアクセシビリティ エージェント、安全なコーディングを確認するセキュリティ エージェント、一貫したテスト パターンを維持するテスト エージェントを作成できます。

カスタムエージェントは、プロジェクト内の `.github/agents` またはグローバルな `~/.copilot/agents` にある Markdown ファイルで定義します。各ファイルには、少なくとも `name` と `description` を含む YAML frontmatter と、エージェントの動作や指示を記述する Markdown プロンプトが必要です。

### カスタムエージェントと agent skill の違い

カスタムエージェントと [agent skill][agent-skills-concept] には重なる部分があります。どちらも主に Markdown ファイルで定義し、AI に操作方法を伝えます。簡単に言うと、**カスタムエージェントは作業者、スキルはツール**です。

カスタムエージェントは専用のコンテキスト ウィンドウを持ち、スキル (場合によってはほかのエージェント) を使って作業を進めます。このラボでは、アクセシビリティ エージェントがアクセシビリティ ガイドラインに沿ってサイトをレビューし、更新します。その作業で pull request のワークフローやテストを実行するスキルを使うこともできます。

> [!NOTE]
> カスタムエージェントを作成する唯一の正解はありません。AI のほかの用途と同様に、環境やシナリオに合わせて試し、反復してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、すべてのユーザーがクラウドファンディング プラットフォームを利用できるように取り組んでいます。現在のダークテーマは、文字と背景のコントラストが不足していて読みづらいという意見が寄せられました。デザイン チームは、切り替え可能なハイコントラスト モードの実装を依頼しました。アクセシビリティは重要なため、カスタムエージェントを使って機能をできるだけ早く実装します。

この演習では、次のことを行います。

- 既存のアクセシビリティ カスタムエージェントを確認する。
- Copilot Chat でアクセシビリティ エージェントを使い、ハイコントラスト モードを実装する。

## アクセシビリティ カスタムエージェントを確認する

アクセシビリティ用のカスタムエージェントはすでに用意されています。Codespace に戻り、アクセシビリティ作業用に `main` から新しいブランチを作成します。演習 3 のフィルター PR と作業を分けます。

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` を含む YAML frontmatter を確認します。

> [!CAUTION]
> カスタムエージェントには `name` と `description` を含む frontmatter が必要です。

3. ファイルの残りを読み、アクセシブルな Web サイトのコードを生成する際の責任、ベストプラクティス、HTML・CSS・JavaScript の例、よくある問題を確認します。

## Copilot Chat でカスタムエージェントを使う

VS Code では、`.github/agents` に定義されたカスタムエージェントが Copilot Chat ビュー下部の agent picker に表示されます。選択すると、そのエージェントの指示とツールに合わせてチャット セッションが構成されます。

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に、Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択します。モードとモデルは演習ごとに指定します。

1. Chat ビューの agent picker で **Agent** を選択します (すでに選ばれている場合はそのままにします)。

   ![Chat ビューの agent picker](../../../_images/shared-chat-mode-selector.png)

2. チャット ビュー下部の agent picker を選択します。既定では、現在のエージェントが **default** と表示されます。
3. 一覧から **Accessibility agent** を選択します。
4. 次のプロンプトをアクセシビリティ エージェントに送信します。

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. Copilot Chat がコードベースを調査し、変更を提案してプロジェクト ファイルに適用します。各編集はファイル パスと差分とともにチャットに表示されます。
6. 変更されたファイルの一覧が更新されることを確認します。

> [!NOTE]
> この処理には数分かかる場合があります。Copilot は Astro コンポーネント、CSS、関連テストなどを変更します。

次の演習では、この作業の進行状況を確認して追加の指示を送ります。

## まとめと次のステップ

GitHub Copilot の[カスタムエージェント][custom-agents]を確認しました。カスタムエージェントは、特定のタスクや分野に合わせた専門的なアシスタントです。チームの知識や標準を再利用可能な形でまとめられます。

- カスタムエージェントの定義方法を確認した。
- Copilot Chat の agent mode でカスタムエージェントを使った。

次は[エージェントの作業を監視して案内し][next-lesson]、変更を確認しながら同じセッションにライト モードを追加します。

## リソース

- [カスタムエージェントについて][custom-agents]
- [IDE でカスタムエージェントを作成する][creating-custom-agents-ide]
- [VS Code のカスタムエージェント][custom-agents-vscode]
- [カスタムエージェントの構成][custom-agents-config]
- [awesome-copilot のカスタムエージェント][awesome-copilot-agents]

---

| [← 前のレッスン: Playwright MCP で機能をテストする][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
