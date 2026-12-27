---
title: "演習 3 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

GitHub Copilot の[カスタムエージェント][custom-agents-concept]を使うと、開発ワークフローの特定のタスクや分野に合わせた AI アシスタントを作成できます。リポジトリの `.github/agents` にある Markdown ファイルでエージェントを定義し、特定の作業をより効果的に進めるための指示、ベストプラクティス、コーディング パターン、専門知識を提供します。チームの知識を再利用可能なエージェントとしてまとめられます。たとえば、[WCAG][wcag] 準拠を確認するアクセシビリティ エージェント、安全なコーディングを確認するセキュリティ エージェント、一貫したテスト パターンを維持するテスト エージェントを作成できます。

カスタムエージェントは、プロジェクト内の `.github/agents` またはグローバルな `~/.copilot/agents` にある Markdown ファイルで定義します。各ファイルには、少なくとも `name` と `description` を含む YAML frontmatter と、エージェントの動作、専門性、指示を記述する Markdown プロンプトが必要です。

### カスタムエージェントと agent skill の違い

カスタムエージェントと [agent skill][agent-skills-concept] には重なる部分があります。どちらも主に Markdown ファイルで定義し、AI に操作方法を伝えます。分かりやすく言うと、**カスタムエージェントは作業者、スキルはツール**です。

カスタムエージェントは専用のコンテキスト ウィンドウを持ち、スキル (場合によってはほかのエージェント) を使って作業を進めます。この演習のアクセシビリティ エージェントは、アクセシビリティ ガイドラインに沿ってサイトをレビューし、更新します。その作業で pull request のワークフローやテストを実行するスキルを使うこともできます。

> [!NOTE]
> カスタムエージェントの作成に唯一の正解はありません。AI のほかの用途と同様に、環境やシナリオに合わせて試し、反復してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

この演習では、次のことを確認します。

- カスタムエージェントの定義方法。
- カスタムエージェントへのタスクの割り当て方法。

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、すべてのユーザーがクラウドファンディング プラットフォームを利用できるように取り組んでいます。現在のダークテーマは、文字と背景のコントラストが十分でないため、読みづらいという意見が寄せられました。デザイン チームは、切り替え可能なハイコントラスト モードの実装を依頼しました。

アクセシビリティは重要なため、カスタムエージェントに機能の生成を依頼して、できるだけ早く実装します。

## アクセシビリティ カスタムエージェントを確認する

アクセシビリティ用のカスタムエージェントは、あらかじめ作成されています。Codespace に戻り、内容を確認します。

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` を含む YAML frontmatter を確認します。

> [!CAUTION]
> カスタムエージェントには `name` と `description` を含む frontmatter が必要です。

3. 続くセクションで、アクセシブルな Web サイトのコードを生成する際の主な責任、ベストプラクティス、HTML・CSS・JavaScript の例、一般的な問題を確認します。

## Issue を作成して割り当てる

Mission control は環境内のすべてのエージェントを操作する中心的な場所です。cloud agent へのタスク割り当て、進捗の監視、追加の指示を行えます。まず、ハイコントラスト モードの作成を Copilot に依頼しましょう。

1. リポジトリを開きます。
2. **Issues** タブ、**New issue**、**Blank issue** の順に選択します。
3. **Title** に `Add high contrast mode to website` と入力します。
4. **Description** に次の内容を入力します。

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

5. **Create** を選択します。
6. 右側の **Assign to Copilot** を選択し、一覧から **Accessibility agent** を選択します。

    ![カスタムエージェントとアクセシビリティ エージェントを選択した cloud agent の割り当て画面](../../../_images/ex5-select-custom-agent.png)

7. **Assign** を選択します。Copilot がバックグラウンドで作業を開始します。

## まとめと次のステップ

GitHub Copilot の[カスタムエージェント][custom-agents]を確認しました。カスタムエージェントは、特定のタスクや分野に合わせた専門的なアシスタントです。チームの知識や標準を再利用可能なエージェントとしてまとめられます。

- カスタムエージェントの定義方法を確認した。
- タスクを割り当てる方法を確認した。

Copilot がハイコントラスト モードを実装している間に、次は Mission control から[エージェント セッションを監視して案内します][next-lesson]。

## リソース

- [カスタムエージェントについて][custom-agents]
- [組織でカスタムエージェントを使用するための準備][org-custom-agents]
- [エンタープライズでカスタムエージェントを使用するための準備][enterprise-custom-agents]

---

| [← 前のレッスン: GitHub Copilot cloud agent][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
