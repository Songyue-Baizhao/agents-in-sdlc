---
title: "レッスン 4 - custom instruction で Copilot をガイドする"
description: "リポジトリの instruction を確認し、ドキュメント標準を追加して、フィルタリング機能のコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で進める必要がある場合は、Copilot がそのガイダンスを利用できるようにします。[instruction file][instruction-files] では、必要なコードだけでなく、その構成方法も指定できます。フィルタリング機能を作成したので、Copilot が参照した instruction を確認し、ドキュメント標準を追加して、コードに適用します。

このレッスンでは、次のことを行います。

- リポジトリの instruction とパス単位の instruction file が、エージェントにどう渡されるかを確認します。
- コーディング標準が守られるように instruction file を更新します。
- instruction file がコードに与える影響を確認します。

## シナリオ

優れた開発チームと同じように、Tailspin Toys にも開発プラクティスに関するガイドラインと要件があります。たとえば次のとおりです。

- コメントでは、コードを言い換えるのではなく、意図や自明でない判断を説明します。
- `db/` と `src/lib/` の export 関数では、目的、パラメーター、戻り値を TSDoc/JSDoc で説明します。`db` 引数を注入できる場合は、その引数も記載します。
- 再利用可能な Astro component では `Props` の契約を文書化し、関連するコードを変更するときはコメントも最新の状態に保ちます。
- 既存のフォーマットと lint のガイダンスを維持します。

instruction file を使い、これらのプラクティスに沿ってタスクを実行するための情報を Copilot に渡します。

## Instruction file

custom instruction を使うと、コーディング スタイルや要件を Copilot に伝えるコンテキストや設定を提供できます。コーディング規約、ライブラリ、コメントの書き方などを指定できます。リポジトリ全体向けにも、特定のファイル種別向けにも instruction を作成できます。

instruction file には 2 種類あります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべて**のリクエストで Copilot に送信される単一の instruction file です。ほとんどのリクエストに関連する、プロジェクト レベルの情報を含めます。
- `.github/instructions/*.instructions.md` は、特定の言語、ファイル種別、タスク向けのガイドラインを提供します。

> [!NOTE]
> ほかの instruction 形式のサポート状況は、環境によって異なります。形式を利用する前に、[custom instruction のサポート リファレンス][custom-instructions-support]を確認してください。

## このプロジェクトの custom instruction file を確認する

スターター プロジェクトには、あらかじめ instruction file が用意されています。変更の影響を確認する前に、ファイルを確認しましょう。

1. Codespace に戻ります。
2. Codespaces エディターで（ターミナルではなく）`.github/copilot-instructions.md` を開きます。
3. プロジェクトの簡潔な説明とコーディング ガイダンスを確認します。これらの instruction は、このリポジトリで Copilot を使うすべてのやり取りに適用されます。
4. `.github/instructions` フォルダーを開き、ファイルを確認します。Astro ファイル、Drizzle データ レイヤー、テストなどの instruction があります。
5. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドでは、instruction の適用対象を決める glob が設定されています。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの instruction file やプロジェクト ファイルへのリンクを確認します。大きな instruction を小さく再利用しやすい単位に分け、Copilot に例を示せます。

## チームのガイダンスに合わせて instruction file を更新する

既存のファイルは有用ですが、まだ不足があります。中核となる `copilot-instructions.md` を変更し、新しく生成する TypeScript に TSDoc comment が追加されるようにします。

1. `.github/copilot-instructions.md` で、**Code formatting guidance** という見出しを探します。35 行目付近にあります。
2. 最後の箇条書きとして、次の内容を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

変更は自動的に保存されます。

## 更新したガイダンスを使う

Copilot CLI は会話の開始時にリポジトリの instruction を読み込みます。フィルタリング会話のコンテキストを保ったまま、新しいガイダンスを読み込めるよう、instruction を保存したあとに会話を終了して再開します。

1. フィルタリング会話がまだ開いている場合は、`/exit` を入力して終了します。Copilot CLI は会話を自動的に保存します。
2. `game-filters-cli` ブランチのリポジトリ root から、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   選択画面が表示されたら、フィルタリング会話を選び、`game-filters-cli` ブランチがチェックアウトされていることを確認します。

3. 更新したガイダンスをコードに適用するよう、Copilot に依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力して変更された TypeScript ファイルを確認します。新しい TSDoc comment が追加され、コードを正確に説明していることを確認してください。

## まとめと次のステップ

Copilot が instruction file からコンテキストを取得する仕組みを確認し、新しい標準を機能に適用しました。このレッスンでは、次のことを行いました。

- リポジトリの instruction とパス単位の instruction file がエージェントにどう渡されるかを確認しました。
- コーディング標準が守られるように instruction file を更新しました。
- instruction file がコードに与える影響を確認しました。

次は、[再利用可能な quality-checks skill をカスタマイズして実行し][next-lesson]、lint とテストが一貫して実行されるようにします。

## リソース

- [Copilot CLI に custom instruction を追加する][instruction-files]
- [custom instruction のサポート][custom-instructions-support]
- [custom instruction を作成するためのベスト プラクティス][instructions-best-practices]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
