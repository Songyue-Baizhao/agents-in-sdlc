---
title: "レッスン 7 - QA agent を作成して使う"
description: "issue の要件、quality-checks skill、Playwright MCP を組み合わせる QA custom agent を作成します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

`quality-checks` skill で自動チェックを実行し、Playwright MCP でブラウザー上のフィルタリング機能を確認しました。今度は、明確な QA プロセスを持つ custom agent にこれらの機能をまとめます。

このレッスンでは、次のことを行います。

- custom agent が instruction、skill、MCP tool と連携する方法を確認します。
- 再利用できる品質保証プロファイルを作成して確認します。
- QA agent を選択し、フィルタリング issue に照らして結果をレビューします。

## シナリオ

Tailspin Toys では、pull request (PR) を作成する前に、要件、コード品質、自動チェック、テスト カバレッジ、ブラウザー上の動作を一貫して確認する必要があります。custom agent を使うと QA プロセスを調整し、再利用できるレポートを作成できます。

## Custom agent とは

custom agent は、Markdown プロファイルで定義する Copilot の専門的な構成です。プロファイルでは、agent の目的、instruction、使用できる tool を指定します。このワークショップでは、`.github/agents/qa.agent.md` に QA の役割を定義し、Copilot CLI で選択します。

ここまでに使ったカスタマイズには、それぞれ異なる役割があります。リポジトリの instruction はチームの標準を示し、`quality-checks` skill は繰り返し実行できるチェックをまとめます。Playwright MCP はブラウザー ツールを提供します。QA プロファイルは、これらを使って要件を評価し、結果を報告する方法を Copilot に伝えます。既存の機能を置き換えるものではなく、別の会話も必要ありません。

## QA プロファイルを作成する

機能の PR を開く前に、再利用できる QA プロファイルを Copilot に作成してもらいます。プロファイルでは、QA が実行するチェックと、その作業の範囲を定義します。

1. Codespace に戻り、フィルタリングの会話が Interactive モードであることを確認します。
2. 既定のエージェントに、新しい custom agent を作成するよう依頼します。

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## プロファイルを確認する

新しい agent を使う前に、Copilot が意図した QA の流れと制約を反映したことを確認します。これにより、検証だけを依頼したのに agent が機能を変更するような事態を防げます。

1. `/diff` を入力し、`.github/agents/qa.agent.md` を開きます。
2. frontmatter を確認します。`description` は必須です。`name` は省略できますが、設定すると agent の表示名が明確になります。
3. プロファイルの instruction を読み、QA が要件を確認し、リポジトリの instruction に従い、`quality-checks` skill を実行して、Playwright MCP を使うことを確認します。
4. QA が根拠を示して結果を報告し、実装コードを変更する前に確認を求め、変更を commit したり pull request を作成したりしないことを確認します。
5. 必要な役割や制約が含まれていない場合は、続ける前に既定の agent に修正を依頼します。

## issue に対して QA を実行する

Copilot CLI は、会話の開始時にプロジェクトの agent を読み込みます。プロファイルを作成したら同じフィルタリング会話を再開し、QA を選択します。そうすると、会話に含まれる issue と計画中の決定を利用できます。

1. 次のプロンプトを入力して agent を有効にします。

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 作成したばかりの agent は、利用可能な agent の一覧に表示されない場合があります。その場合でも、上記のコマンドで有効にできます。

2. 次のプロンプトで、QA agent に機能をレビューするよう依頼します。

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA agent が作業する様子を確認します。
4. 完了したら、agent の報告を読みます。

## まとめと次のステップ

再利用可能な専門的な役割をワークフローに加え、その作業をレビューしました。このレッスンでは、次のことを行いました。

- custom agent が instruction、skill、MCP tool と連携する方法を確認しました。
- 再利用可能な品質保証プロファイルを作成して確認しました。
- QA agent を選択し、フィルタリング issue に照らして結果をレビューしました。

実装、skill の更新、QA プロファイル、テスト、検証レポートがそろい、レビューの準備ができました。次は、[機能の PR にまとめ、Agent Merge を使います][next-lesson]。

## リソース

- [Copilot CLI 用 custom agent を作成する][create-agents]
- [Custom agent の設定][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
