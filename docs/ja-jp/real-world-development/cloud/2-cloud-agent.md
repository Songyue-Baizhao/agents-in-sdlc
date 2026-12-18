---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: Custom instruction][previous-lesson] |
|:--|

技術的負債に悩んでいない組織は、ほとんどないでしょう。未解決のセキュリティ問題、更新が必要なレガシー コード、実装する時間がなくバックログに残った機能リクエストなどがあります。GitHub Copilot cloud agent は、コードの更新や機能追加などのタスクを自律的に実行します。作業が完了すると、人間の開発者がレビューできる draft PR を作成します。面倒な作業を任せて開発プロセスを速め、開発者がより大きな課題に集中できるようにします。

Copilot cloud agent を使って、次のことを確認します。

- コード生成環境をカスタマイズする。
- 操作が安全に実行されるようにする。
- 範囲を明確に定義した issue の重要性を理解する。
- issue を Copilot に割り当てる。

## シナリオ

Tailspin Toys は技術的負債を解消したいと考えています。最初のサイトを作成した委託先は、十分なドキュメントを残していませんでした。まず、アプリケーションのすべての export 関数に TSDoc doc comment を追加します。

また、デザイン チームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリに属するほかのタイトルを「関連ゲーム」として表示し、閲覧を続けられるようにします。まだ完成度の高い実装は必要なく、UX の受け入れテストに使える状態にするのが目的です。現在は作業の妨げになっていますが、優先度がさらに高い issue もあります。

どちらも、優先度が下がりやすいタスクです。Copilot cloud agent に割り当てて非同期に作業させれば、開発者は別のタスクに集中し、あとから Copilot の作業をレビューできます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同じようにバックグラウンドで作業できます。たとえば [GitHub issue を Copilot に割り当てる](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)方法があります。割り当てると、Copilot は進捗を追跡する draft pull request を作成し、環境をセットアップしてタスクに取り組みます。作業中でも完了後でも、Copilot のセッションを確認できます。提案された解決方法のレビュー準備ができると、pull request でメンションされます。

## 範囲を明確にした instruction の重要性

GitHub Copilot に魔法のような力はありません。考える作業を省略できるわけではありません。一見簡単そうな作業も、詳しく調べると複雑さがわかります。[Copilot cloud agent に依頼するタスクの範囲を慎重に決めてください][cloud-agent-best-practices]。AI ペア プログラマーとして扱い、段階的に作業し、学び、試し、改善します。生成 AI を加えても、ソフトウェア開発の基本は変わりません。

## この repository の custom instruction

前の演習では、custom instruction と Copilot のガイド方法を確認しました。custom-instructions の演習を終えている場合は、`.github/copilot-instructions.md` の動作を確認したはずです。まだの場合は、ここで簡単に確認します。Copilot cloud agent に作業を割り当てる前に、この repository に用意された instruction file を読み取り専用で確認しておくと、あとで影響を見つけやすくなります。

repository の GitHub web UI、または起動済みの codespace で、次のファイルを開きます。

- `.github/copilot-instructions.md` — **Code standards** セクション、特に TypeScript の規約と TSDoc doc comment に関するルールを確認します。
- `.github/instructions/unit-tests.instructions.md` — `applyTo` frontmatter が `**/*.test.ts` file に instruction を適用することを確認します。

次のセクションで `Code lacks documentation` issue を cloud agent に割り当てたら、生成された pull request で TSDoc doc comment、TypeScript の規約、コメント ヘッダーを確認します。後の演習で PR をレビューするときに、もう一度取り上げます。

## Copilot cloud agent の開発環境をセットアップする

誰がコードを書く場合でも、通常は環境やセットアップ用スクリプトが必要です。タスクを Copilot に割り当てる場合も同じです。Copilot はソフトウェア エンジニアのように作業します。

cloud agent は作業環境として [GitHub Actions][github-actions] を使います。`.github/workflows/copilot-setup-steps.yml` に設定した[専用の setup workflow][setup-workflow]を作成して、作業前に実行できます。必要な開発 tool と依存関係を利用できるようになります。この lab の流れを簡単にし、学習に集中できるよう、あらかじめ設定されています。単一の Astro app のために、Node.js、プロジェクトの依存関係、end-to-end test 用のブラウザー、migration と seed 済みの SQLite database を用意します。

```yaml
name: "Copilot Setup Steps"

# repository の "Actions" タブから setup step をテストできます
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # *各 step* に必要な最小限の権限を設定します。Copilot の操作には専用の token が使われます。
    permissions:
      # 依存関係のインストールなど、setup step の一環で repository を clone する場合は `contents: read` 権限が必要です。setup step で clone しない場合は、完了後に Copilot が自動的に clone します。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / app のセットアップ - Node.js (app 全体が Astro + Drizzle/libSQL になりました)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # build と test でデータを使えるよう、ローカル SQLite database を migrate して seed します。
      - name: Set up the database
        run: npm run db:setup
```

一般的な GitHub workflow と似ていますが、重要な点がいくつかあります。

- `copilot-setup-steps` という 1 つの job が含まれています。Copilot が pull request の作業を開始する前に、GitHub Actions でこの job が実行されます。
- `workflow_dispatch` trigger を使うと、repository の **Actions** タブから workflow を手動で実行できます。Copilot に実行されるのを待たずに、正常に動作するか確認できます。

## ドキュメントを追加する

ドキュメントの重要性は広く理解されていますが、情報が古くなっていたり、ドキュメントがなかったりするプロジェクトは少なくありません。こうした技術的負債は放置されやすく、生産性を落とし、コードベースの保守や新しい開発者の受け入れを難しくします。Copilot はドキュメントの作成を得意としているため、cloud agent に依頼するのに適した issue です。バックグラウンドでドキュメントを作成してもらい、後の演習で結果をレビューします。

1. 新しいブラウザー タブで github.com の repository に移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい issue のダイアログを開きます。
4. **Blank issue** を選択して、空の issue を作成します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次の内容を入力します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選択して issue を作成します。
8. 右側の **Assign to Copilot** を選択して、割り当てのダイアログを開きます。

    ![issue に Copilot を割り当てる](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

    ![Copilot の割り当て詳細](../../../_images/ex4-assign-copilot-details.png)

10. **Pull Requests** タブを選択します。
11. 新しく作成された pull request (PR) を開きます。タイトルは `[WIP]: Code lacks documentation` などです。一覧に PR が表示されない場合は、少し待ってからブラウザーを更新してください。
12. 数分後に、Copilot が todo list を作成したことを確認できます。

> [!NOTE]
> Copilot の todo list が PR に表示されるまで数分かかる場合があります。Copilot は前の手順で説明した workflow を実行して環境を準備し、プロジェクトを分析して、問題に取り組む方法を決めています。

13. todo list と、Copilot が実行するタスクを確認します。
14. pull request の timeline を下にスクロールし、Copilot が issue の作業を開始したことを示す更新を確認します。
15. **View session** ボタンを選択します。

    ![Copilot のセッション画面](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された表示を確認するため、画面を更新する必要がある場合があります。

16. ライブ セッションをスクロールして、Copilot の作業を確認します。コードを調査して状態を理解し、考えながら適切な計画を決め、コードを作成する様子を確認できます。

数分かかる場合があります。Copilot cloud agent の主な目的は、作業を非同期で進め、ほかのタスクに集中できるようにすることです。この機能を使い、別のタスクも Copilot cloud agent に割り当ててから、アプリに機能を追加する作業に取り組みます。

## ゲーム詳細ページに関連ゲームを追加する

GitHub Copilot cloud agent の大きな利点の 1 つは、作業を分けられることです。自分があるタスクに集中する間、cloud agent は別のタスクに取り組めます。デザイン チーム向けの関連ゲーム セクションは時間のかからない作業かもしれませんが、その時間をほかのタスクに使えます。cloud agent に割り当てましょう。

1. github.com の repository に戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい issue のダイアログを開きます。
4. 空の template を使うため、**Blank issue** を選択します。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次の内容を入力します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. **Create** を選択して issue を作成します。
8. 右側の **Assign to Copilot** を選択して、割り当てのダイアログを開きます。

    ![issue に Copilot を割り当てる](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

まもなく、Copilot が作業を開始したことを示す 👀 が、issue の最初のコメントに表示されます。

![issue に取り組んでいることを示す Copilot の目の絵文字](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼に取り組んでいます。Copilot cloud agent はソフトウェア エンジニアと同じように作業するため、常に監視する必要はありません。完了してからレビューできます。次は custom agent の作成と使用を確認します。

## まとめと次のステップ

[GitHub Copilot cloud agent][copilot-agents] を確認しました。cloud agent に issue を割り当て、非同期に作業させることができます。技術的負債の解消、新機能の作成、別のフレームワークへのコード移行などに利用できます。

この演習では、次のことを行いました。

- コード生成環境をカスタマイズしました。
- 操作を安全に行う方法を確認しました。
- 範囲を明確に定義した issue の重要性を学びました。
- issue を Copilot に割り当てました。

cloud agent がバックグラウンドで作業している間に、custom agent の作成と利用に取り組みます。[Copilot cloud agent では MCP server][cloud-agent-mcp] も利用でき、前のモジュールで確認した custom instruction も使えます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent の setup workflow に関するベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: Custom agent →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
