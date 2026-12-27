---
title: "レッスン 4 - カスタム指示による Copilot のガイド"
description: "リポジトリの指示を確認し、ドキュメント標準を追加して、フィルター機能のコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うとき、コンテキストは重要です。タスクを特定の方法で実行する必要がある場合は、そのガイダンスを Copilot が参照できるようにします。[指示ファイル][instruction-files]には、必要なコードの内容だけでなく、コードの構成方法も記載します。フィルター機能を構築したので、Copilot が使用した指示を確認し、ドキュメント標準を追加して、コードに適用します。

このレッスンでは、次のことを行います。

- リポジトリの指示とパス固有の指示ファイルがエージェントにどのように渡されるかを確認する。
- コーディング標準に従うよう指示ファイルを更新する。
- 指示ファイルがコードに与える影響を確認する。

## シナリオ

優れた開発チームと同様に、Tailspin Toys にも開発プラクティスのガイドラインと要件があります。

- コメントはコードを言い換えるのではなく、意図や自明でない判断を説明します。
- `db/` と `src/lib/` のエクスポートされた関数には、目的、パラメーター、戻り値を TSDoc/JSDoc で記載します。注入可能な `db` 引数がある場合は、その引数も説明します。
- 再利用可能な Astro コンポーネントでは `Props` の契約を文書化し、関連コードを変更したらコメントも最新の状態にします。
- 既存のフォーマットと lint の指針を維持します。

指示ファイルを使って、Copilot がこれらのプラクティスに沿って作業するために必要な情報を提供します。

## 指示ファイル

カスタム指示を使うと、Copilot にコンテキストと設定を提供し、コーディングスタイルや要件を理解させることができます。希望するコーディング規約、ライブラリ、コードに含めるコメントの種類などを指定して、Copilot からより適切な提案やコードスニペットを得られます。リポジトリ全体に適用する指示も、特定のファイル種類に適用する指示も作成できます。

指示ファイルには次の2種類があります。

- `.github/copilot-instructions.md` は、リポジトリに対する**すべての**リクエストで Copilot に送信される単一の指示ファイルです。プロジェクト全体の技術スタック、構築するものの概要、ベストプラクティスなど、ほとんどのチャットや CLI リクエストで役立つ情報を記載します。
- `.github/instructions/*.instructions.md` は、特定の言語、ファイル種類、タスクに関するガイドラインを提供します。

> [!NOTE]
> ほかの形式や環境でのサポートは異なります。形式を利用する前に、[カスタム指示のサポート リファレンス][custom-instructions-support]を確認してください。

## このプロジェクトのカスタム指示ファイルを確認する

スタータープロジェクトには、すでに複数の指示ファイルが用意されています。変更前に内容を確認し、指示の影響を把握しましょう。

1. Codespace に戻ります。
2. Codespaces エディターで `.github/copilot-instructions.md` を開きます。
3. プロジェクトの概要とコーディングガイダンスを確認します。この指示は、このリポジトリで Copilot を使うすべてのやり取りに適用されます。
4. `.github/instructions` フォルダーを開き、ファイルを確認します。Astro ファイル、Drizzle データレイヤー、テストなどの指示があります。
5. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。このフィールドは、指示を適用するファイルを決める glob を設定します。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの指示ファイルや既存プロジェクト ファイルへのリンクを確認します。これにより、指示を再利用できる小さなファイルに分割し、Copilot が参照する例を指定できます。

## チームのガイダンスに合わせて指示ファイルを更新する

既存のファイルはよい出発点ですが、まだ不足があります。新しく生成する TypeScript にドキュメントを追加するため、中心となる `copilot-instructions.md` を更新します。

1. `.github/copilot-instructions.md` を開き、**Code formatting guidance** セクションを探します (35行目付近)。
2. セクションの最後の箇条書きとして、次の行を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存されます。

## 更新したガイダンスを使用する

Copilot CLI は会話の開始時にリポジトリの指示を読み込みます。指示を保存したら、フィルター機能のコンテキストを保持するため、会話を終了して再開します。

1. フィルター機能の会話が開いている場合は、`/exit` を入力して閉じます。Copilot CLI は会話を自動的に保存します。
2. リポジトリのルートで `game-filters-cli` ブランチにいることを確認し、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   選択を求められた場合は、フィルター機能の会話を選び、`game-filters-cli` ブランチがチェックアウトされていることを確認します。

3. 次のプロンプトを使い、更新したガイダンスを適用するよう依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力し、変更された TypeScript ファイルを確認します。生成された TSDoc コメントが内容を正確に説明していることを確認します。

## まとめと次のステップ

Copilot CLI が指示ファイルからコンテキストを取得する仕組みを確認し、機能に新しい標準を適用しました。具体的には、次のことを行いました。

- リポジトリの指示とパス固有の指示ファイルを確認した。
- コーディング標準を守るよう指示ファイルを更新した。
- 指示ファイルがコードに与える影響を確認した。

次は、[再利用可能な quality-checks スキルをカスタマイズして実行し][next-lesson]、lint とテストを一貫して行います。

## リソース

- [Copilot CLI のカスタム指示][instruction-files]
- [カスタム指示のサポート][custom-instructions-support]
- [カスタム指示を作成するためのベストプラクティス][instructions-best-practices]
- [Awesome Copilot - 指示ファイルなどのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
