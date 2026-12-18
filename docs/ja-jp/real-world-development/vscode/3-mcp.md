---
title: "演習 3 - Playwright MCP server で機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: Agent mode][previous-lesson] · [次のレッスン: Custom agent →][next-lesson]

agent mode でフィルタリング機能を作成しました。pull request を開く前に、ブラウザーで実際に動作することを確認します。自分でアプリを操作する代わりに、**Playwright MCP server** を接続し、Copilot に実際のブラウザーを操作させて機能をテストします。その後、ブランチを公開して PR を作成します。

この演習では、次のことを行います。

- Model Context Protocol (MCP) と MCP server が新しい tool で Copilot を拡張する方法を学びます。
- Playwright MCP server を workspace に追加します。
- Copilot に Playwright MCP を使わせて、ブラウザーでフィルタリング機能を手動テストします。
- ブランチを公開して、フィルタリング作業の pull request を作成します。

## Model Context Protocol (MCP) とは

agent mode は、エディターの外部にアクセスできるとさらに便利になります。Copilot が外部 tool やサービスと通信するための標準が Model Context Protocol (MCP) です。

![agent mode がコンテキスト、LLM、tool (MCP server と VS Code 拡張機能が提供する tool を含む) と連携する仕組みを示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) を使うと、AI agent が外部 tool やサービスと通信できます。resources を使って最新情報にアクセスしたり、tools を使って依頼された操作を実行したりできます。

これらの tool や resource には、AI agent と外部の tool やサービスをつなぐ MCP server を介してアクセスします。MCP server は、既存の API や NPM package などのローカル tool と AI agent の間の通信を管理します。各 MCP server は、それぞれ異なる tool と resource を提供します。

よく使われている MCP server の例を紹介します。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub repository、issue、pull request を管理する API にアクセスできます。repository の作成、更新、issue や pull request の管理などを agent が実行できます。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright によるブラウザー自動化機能を提供します。Web ページへの移動、フォームの入力、ボタンの選択などを agent が実行できます。

異なる tool や resource にアクセスできる MCP server はほかにもあります。GitHub は、発見しやすくしエコシステムへの貢献を促すために [MCP registry](https://github.com/mcp) を公開しています。

> [!CAUTION]
> セキュリティに関して、MCP server はプロジェクト内のほかの依存関係と同じように扱ってください。利用前にソース コードと公開元を慎重に確認し、セキュリティへの影響を検討します。信頼できる MCP server のみを使い、機密性の高い resource や操作へのアクセスを許可するときは注意してください。

## MCP の設定を確認する

`.vscode/mcp.json` file では、この VS Code workspace で利用できる MCP server を設定します。

1. codespace で `.vscode/mcp.json` を開きます。
2. 次のように、`github` server がすでに設定されています。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

`github` の設定はプロジェクト template に含まれているため、前の演習で Copilot が issue のバックログを読み取れました。[リモート GitHub MCP server][remote-github-mcp-server]を使うので、ローカルへのインストールは不要です。VS Code は HTTP で接続し、Copilot が最初に tool を使うときに GitHub で認証します。

## Playwright MCP server を追加する

次に 2 つ目の server を追加します。[Playwright MCP server][playwright-mcp-server] を使うと、Copilot がブラウザーを操作できます。機能をテストするために必要な機能です。

1. `.vscode/mcp.json` で `github` と並べて `playwright` entry を追加します。次のようになります。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. file を保存します。

リモートの `github` server と異なり、`playwright` は**ローカル** server です。VS Code は `npx @playwright/mcp@latest` を実行して起動します。`--headless` flag は Playwright に画面を表示せずブラウザーを実行させます。codespace には表示用デスクトップがないため必要です。

> [!NOTE]
> Tailspin Toys project では end-to-end test に Playwright を使うため、通常、Playwright が使うブラウザーはすでにインストールされています。Copilot からブラウザーが見つからないと報告された場合は、`npx playwright install chromium` を実行して再度試すよう依頼します。

## server を起動して信頼する

VS Code は MCP server を**必要に応じて起動**します。Copilot が初めて server の tool を使うときに server を起動し、信頼するか確認します。

1. `.vscode/mcp.json` で `playwright` entry の上に **Start** 操作が表示されます。これを選択して server を起動し、設定が正しいことを確認します。
2. VS Code から server を信頼するか確認された場合は、設定を確認して信頼することを選択し、server を起動します。

手動で起動する必要はありません。次の手順で tool を初めて使うときに VS Code が起動し、信頼の確認を表示します。

## フィルタリング機能をテストする

[Playwright MCP server][playwright-mcp-server] は、Copilot が操作できる実際のブラウザーを提供します。ユーザーがアプリを操作して確認する代わりに、agent がページを開き、移動し、フィルターを適用し、結果を読み取ってから、確認した内容をまとめます。会話を離れずに機能の動作を確認できます。

Playwright MCP server は、スクリーンショットではなくページの [accessibility tree][playwright-mcp-server] を使います。agent は button、link、list item など、構造化されラベル付けされた要素を使って推論します。これは支援技術と同じ仕組みのため、簡単な機能確認がアクセシビリティの基本確認にもなります。

server に接続し、アプリを起動した状態で、次の prompt を Copilot に送信してフィルタリング機能を確認します。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP server を介してブラウザーを起動し、手順を実行して結果を報告します。報告内容を issue の受け入れ基準と照らし合わせます。想定と異なる場合は、pull request を作る前に追加の質問をするか、コードを修正するよう依頼してください。

> [!NOTE]
> このテストを実行するには、`http://localhost:4321` でアプリが起動している必要があります。開発サーバーを停止した場合は、prompt を送る前に再起動します。Copilot が初めて Playwright MCP server を使うとき、ブラウザーをダウンロードする場合があります。見つからないと報告された場合は `npx playwright install chromium` を実行して再試行するよう依頼します。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開して pull request を作成する

機能が動作することを確認できたので、チームのレビュー用に pull request (PR) を作成します。まず `filtering-vscode` ブランチを公開します。

1. codespace の **Source Control** パネルに移動し、Copilot が作成した変更を確認します。
2. **+** アイコンを選択して変更を stage します。
3. **Sparkle** ボタンで commit message を生成します。

   ![変更内容が表示された Source Control パネル](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択して、ブランチを repository に push します。

## pull request を作成する

pull request は github.com や GitHub command-line interface (CLI) などから作成できます。ここでは、GitHub Copilot に作成してもらいます。関連する issue を見つけ、issue と関連付けて PR を作成できます。

1. Copilot Chat パネルに移動して **New Chat** を選択し、新しいセッションを開始します。
2. GitHub tool を使えるよう、agent dropdown で **Agent** が選択されていることを確認します。
3. 次の prompt で PR の作成を依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 情報の取得や操作を行うため **Continue** の選択を求められた場合は許可します。GitHub tool を初めて使うときは認証を求められる場合があります。画面の案内に従ってください。
5. Copilot が issue を検索して該当するものを見つけ、PR を作成したことを確認します。
6. Copilot が表示したリンクを選択して pull request をレビューします。ただし、**まだマージしないでください**。

## まとめと次のステップ

この演習では、次のことを行いました。

- Model Context Protocol (MCP) と MCP server が新しい tool で Copilot を拡張する方法を学びました。
- Playwright MCP server を workspace に追加しました。
- ブラウザーでフィルタリング機能を手動テストしました。
- ブランチを公開して、フィルタリング作業の pull request を作成しました。

MCP server で機能を*テスト*しましたが、MCP は Copilot を拡張する方法の 1 つです。次は、アクセシビリティのレビューなど、目的を絞ったタスクを効率化する[custom agent を作成します][next-lesson]。

## リソース

- [MCP とは何か、なぜ話題になっているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code の MCP server][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
