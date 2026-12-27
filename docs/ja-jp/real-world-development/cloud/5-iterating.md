---
title: "演習 5: GitHub Copilot の作業を反復する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、GitHub Copilot にユーザー体験の改善と機能追加を依頼しました。コードへのドキュメント追加、デザイン チーム向けの関連ゲーム機能、ハイコントラストとライト モードを含むアクセシビリティ機能を実装しました。ここでは、コードの変更を確認し、必要に応じて Copilot にフィードバックを送り、作業を改善します。

### シナリオ

生成 AI を導入しても、ソフトウェア設計と DevOps の基本は変わりません。生成されたコードをレビューし、通常の DevOps プロセスに従います。チームでコードレビューを有効にする前に、ドキュメント、関連ゲーム、アクセシビリティ機能に関する提案を確認しましょう。

## GitHub Copilot cloud agent のセキュリティ

Copilot cloud agent は非同期に、監視されずにタスクを実行するため、安全性を確保する制約があります。

- Copilot はリポジトリの読み取り権限を持ち、書き込みできるのは作業用ブランチだけです。
- Cloud agent は GitHub Actions 内で、一時的に分離された環境を作成して実行されます。
- GitHub Actions のワークフローは、人間が承認するまで実行されません。
- [外部リソースへのアクセスは既定で制限][agent-firewall]されており、MCP サーバーも対象です。

## 生成されたドキュメントをレビューする

最初に、コードへのドキュメント追加を GitHub Copilot cloud agent に依頼した pull request (PR) を確認します。GitHub.com の通常の PR 画面を使います。

> [!NOTE]
> PR を表示すると、Copilot がファイアウォールでブロックされたという警告が出る場合があります。既定では、Copilot の外部リソース (外部 MCP サーバーへの接続など) へのアクセスが制限されているため、想定される表示です。必要に応じて、[cloud agent のファイアウォールをカスタマイズまたは無効化][agent-firewall]できます。

1. 新しいブラウザー タブで github.com のリポジトリを開きます。
2. **Pull Requests** タブを選択します。
3. **Add missing documentation** など、同様のタイトルの PR を開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、PR のタイトルに **[WIP]** が付きます。作業が完了するまで待ちます。数分かかる場合があるため、その間に学んだことを振り返ってもかまいません。

4. **Files changed** タブを選択し、変更をレビューします。

    ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. 追加された TSDoc doc comment やその他のドキュメントを確認します。実際の変更内容は異なる場合があります。演習 1 で確認したカスタム指示に基づく TSDoc、TypeScript の規約、ファイル先頭のコメントにも注目してください。
6. 変更に問題がなければ **Conversation** タブに戻り、下にスクロールします。
7. ワークフローの承認が必要であることを示す表示を確認します。
8. 承認待ちのワークフローがあれば、**Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)

9. PR の checks セクションにワークフローが追加されたことを確認します。すべて順調であれば、Astro アプリのチェックが成功します。完了まで数分かかる場合があります。

## GitHub Copilot に変更を依頼する

Copilot との pull request 作業は一方向ではありません。チーム メンバーと同じように、PR のコメントやコードへのインライン コメントで Copilot にメンションできます。Copilot はコメントを確認して、新しいセッションで対応します。結果は確率的であるため、依頼内容を固定できません。たとえば、次のような変更を依頼できます。

- 各コード ファイルの先頭に、ファイルの役割を説明するコメントを追加する。
- TypeScript と Astro のファイルに TSDoc doc comment を追加する。
- Astro アプリの構成を説明する README を作成する。

1. 上記の案などから、コードベースに追加したいドキュメント変更を選び、**@copilot** にメンションしてコメントします。
2. **View Session** を選択し、Copilot が変更する様子を確認します。Copilot は更新用に新しいセッションを開始します。
3. **Back to pull request** を選択すると PR に戻れます。

    ![pull request に戻る](../../../_images/ex7-back-to-pr.png)

4. Copilot の作業が完了すると、PR に新しい commit が追加されます。
5. **Files changed** タブを選択し、変更をレビューします。

納得するまで反復できます。問題がなければ、draft から ready に変更し、`main` ブランチにマージできます。

![PR をレビュー可能にする](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

次に、ゲーム詳細ページに関連ゲームを表示する Issue に対応するため、Copilot が作成した PR を確認します。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** など、同様のタイトルの PR を開きます。
4. **Files changed** タブを選択し、生成されたコードをレビューします。
5. 変更に問題がなければ **Conversation** タブに戻り、下にスクロールします。
6. ワークフローの承認が必要か確認し、必要な場合は **Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)

7. PR の checks セクションにワークフローが追加され、Astro アプリのチェックが成功することを確認します。
8. **任意:** Codespace でこのブランチに切り替えて、関連ゲーム機能を手動でテストできます。ターミナルを開き、Copilot が作成したブランチ名 (例: **copilot/fix-8**) を `<branch-name>` に置き換えて、次のコマンドを実行します。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot が関連ゲーム機能を作成しました。コメントで Copilot に依頼し、反復して調整できます。たとえば、表示する関連ゲームの数の調整や、カスタム指示の更新より前に割り当てたタスクに対して TSDoc を追加するよう依頼できます。前の PR と同様に、**Conversation** タブでコメントすると、Copilot は内容を確認して新しいセッションを開始します。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティ カスタムエージェントで実装した機能をレビューします。この PR には、演習 3 で依頼したハイコントラスト モードと、演習 4 で追加依頼したライト モードの両方が含まれます。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** など、同様のタイトルの PR を開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、PR のタイトルに **[WIP]** が付きます。完了するまで数分待ちます。

4. **Files changed** タブを選択し、生成されたコードをレビューします。
5. 実装を確認し、次の点に注目します。
   - モードを切り替える UI コンポーネント
   - ユーザー設定を保存する local storage
   - ハイコントラスト モードとライト モード用の CSS やスタイル
   - アクセシビリティ属性 (ARIA ラベル、キーボード操作など)
   - モード切り替えを管理する JavaScript/TypeScript コード
6. 変更に問題がなければ **Conversation** タブに戻り、下にスクロールします。
7. ワークフローの承認が必要か確認します。
8. 承認待ちであれば **Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)

9. PR の checks セクションにワークフローが追加され、チェックが成功することを確認します。
10. **任意:** Codespace でブランチを切り替えて、アクセシビリティ機能を手動で確認できます。ターミナルで `<branch-name>` を Copilot が作成したブランチに置き換え、次のコマンドを実行します。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    次にアプリケーションを起動して、ブラウザーでハイコントラスト モードとライト モードを切り替え、ページを再読み込みした後も設定が保持されることを確認します。

アクセシビリティ エージェントが、ベストプラクティスに従って機能を実装するよう Copilot をガイドしたことを確認してください。アクセシビリティ上の懸念や改善点があれば、前の PR と同様にコメントで **@copilot** に更新を依頼できます。

## オプションの演習 - 作業を続けて委任する

Cloud agent には、実際のバックログ項目を割り当てて別の作業に集中する方法が適しています。次のような Issue を作成して Copilot に割り当ててみましょう。

- ゲーム詳細ページに支援者向け問い合わせフォームを追加する。
- ゲーム一覧ページにページネーションを実装する。
- データアクセス ヘルパーに入力検証とエラー処理を追加する。

## まとめ

Cloud agent のハーネスを完了しました。各レッスンで、次のことを行いました。

- このリポジトリのカスタム指示を確認し、cloud agent の出力への影響を学んだ。
- Issue を Copilot cloud agent に割り当て、環境の設定、計画、非同期の作業を確認した。
- アクセシビリティ用のカスタムエージェントを作成して使用し、ハイコントラストとライト モードを追加した。
- Copilot agents ページを Mission control として使い、セッションを監視して途中で案内した。
- Copilot の pull request をレビューし、`@copilot` へのメンションで変更を依頼し、ワークフローを承認した。

## レビューと次のステップ

Cloud agent のハーネスを完了しました。学んだ内容を別の環境でも試すには、次のハーネスを参照してください。

- 🖥️ **[VS Code ハーネス](../../vscode/)**: IDE を離れずに Copilot Chat の agent mode と MCP 統合を確認します。
- 💻 **[CLI ハーネス](../../cli/)**: Plan と Autopilot、agent skill、カスタム QA エージェント、Playwright MCP、Agent Merge、cloud agent への任意の `/delegate` で、ターミナルから変更をリリースします。

自分のリポジトリでも、cloud agent にリファクタリングやテストカバレッジの Issue を割り当てたり、別の分野のカスタムエージェントを作成したり、別の技術スタック用の `copilot-setup-steps.yml` を設定したりできます。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent セットアップ ワークフローのベストプラクティス][cloud-agent-best-practices]
- [Copilot cloud agent のファイアウォールを設定する][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
