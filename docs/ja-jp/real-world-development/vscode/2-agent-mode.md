---
title: "演習 2 - Copilot Agent Mode で機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションの単純な変更でも、複数のファイルを更新し、テストを実行するなどの作業が必要になることがあります。開発者は通常、必要なファイルを探し、変更を加え、テストを実行し、問題をデバッグし、更新し忘れたファイルを見つけて、さらに変更します。作業は次々と続きます。

ここで Copilot Agent Mode が役立ちます。

Copilot Agent Mode は、IDE 内でより自律的に作業します。開発者と同じように既存のプロジェクト構造を調べ、必要な変更を行い、テストなどのタスクを実行して、見つかった問題を自動的に修正します。Agent Mode を使って Web サイトに機能を追加する方法を確認しましょう。

> [!NOTE]
> 名前は似ていますが、agent mode と cloud agent は異なる利用体験を提供します。agent mode は IDE 内で動作し、すぐにフィードバックを得て対話しながら作業できます。cloud agent はチームの一員のように非同期で作業し、issue と pull request を通じてやり取りすることを想定しています。

この演習では、次のことを学びます。

- Copilot Agent Mode がプロジェクトを調べ、関連ファイルを特定し、複数の変更を調整する方法。
- GitHub Copilot Agent Mode で UI とデータ レイヤーにわたる新機能を実装する方法。
- コードベースにマージする前に、Copilot Agent Mode が生成した変更とテストをレビューする方法。

## シナリオ

ゲームの一覧が増えているため、ユーザーがカテゴリと出版社で絞り込めるようにします。前の演習で publishers helper を追加しました。次は Copilot Agent Mode を使って、残りのデータ レイヤー、UI、テストを完成させます。

## Tailspin Toys Web サイトを実行する

変更を加える前に、Tailspin Toys Web サイトの現在の機能を確認します。

この Web サイトは、開発者をテーマにしたボードゲームのクラウドファンディング プラットフォームです。ゲームの一覧と詳細を表示できます。単一の Astro app がビルド時にページを静的 HTML として生成します。ページは frontmatter 内で Drizzle ORM を使ってローカル SQLite database に直接クエリするため、独立した backend API や client-side UI framework はありません。再利用可能なデータ アクセス helper は `src/lib/` に置き、操作が必要な場合は標準 DOM API を使う小さな Astro `<script>` を限定的に追加します。

### Web サイトを起動する

`npm run dev` タスクを実行すると、単一の Astro 開発サーバーを起動できます。次の手順で GitHub Codespace から実行します。

1. codespace に戻ります。前の演習のあとで `main` に戻っているはずです。
2. Codespace 内で <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押し、新しいターミナルを開きます。
3. フィルタリング作業用のブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドで Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーが起動すると、次のような URL が表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くよう促すダイアログが表示された場合は、**x** を選択して閉じます。

5. ターミナルの Astro server アドレス `http://localhost:4321` を、<kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら選択して Web サイトを開きます。

> [!NOTE]
> codespace では、ターミナルから localhost URL のリンクを選択すると `https://<your-codespace-name>-4321.app.github.dev/` に自動的に転送されます。これは Web server をホストしている codespace へのプライベート トンネルです。

### Web サイトを確認する

Web サイトが起動したら、機能を確認できます。主な機能は次のとおりです。

- **ホーム ページ**: ボードゲームの一覧、タイトル、画像、説明を表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、出版社、カテゴリなどの情報を表示します。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に、codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を始めます。モードとモデルの選択は演習によって異なります。それぞれの手順で必要な場合に説明します。

Web サイトは動作しますが、新しい機能を追加して改善します。まずバックログを確認しましょう。template からプロジェクトをセットアップすると issue のバックログが自動的に作成されています。GitHub Copilot に内容を表示してもらいます。

1. Chat ビューの agent dropdown で **Agent** を選択します。**Agent** は自律的に計画し、ファイルをまたぐ変更を実装し、ターミナル コマンドを実行して tool を呼び出します。

   ![Chat ビューの agent picker](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデルから **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> このワークショップの作成者が特定のモデルを推奨しているわけではありません。ワークショップの作成時に Claude Sonnet 4.5 を使用したため、手順にも記載しています。提案の一貫性を高め、学習しやすくすることを意図しています。ただし LLM は確率的に動作するため、ワークショップと異なる提案が表示されることがあります。これは通常の動作です。

> [!NOTE]
> LLM の確率的な性質により、Copilot が異なる MCP command を使う場合がありますが、タスクは完了できるはずです。

3. 次の prompt を Copilot に送信して、バックログの issue を確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して、すべての issue を一覧表示する command を実行します。
5. 生成された issue の一覧を確認します。

Copilot がユーザーに最も役立つと考えた順に、項目を優先順位付けしたことを確認できます。

## Instruction file を確認する

Copilot にコードを生成させる前に、作業のコンテキストを与える instruction file を確認します。Web サイトに機能を追加する方法が記載された [user interface (UI)][ui-instructions] file を使います。

1. codespace で `.github/instructions/ui.instructions.md` に移動します。
2. 機能追加のガイダンスを確認します。次の内容が含まれます。
   - アーキテクチャの概要。
   - component 設計、テスト可能性、アクセシビリティの原則。
   - Astro、Tailwind CSS、Drizzle など、ファイル種別ごとの instruction file へのリンク。

> [!TIP]
> instruction file から、ほかの instruction file やプロジェクト内の file を参照できます。パスは instruction file の場所からの相対パスです。再利用や複雑な instruction の分割、例や template の提示に役立ちます。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md

## フィルタリング機能を実装する

フィルタリング機能を完成させるには、少なくとも 3 つの更新が必要です。

- データ レイヤー (`src/lib/`) の残りのフィルタリング ロジックを追加または調整します。
- フィルタリングの動作に対するテストを追加または更新します。
- ゲーム一覧ページにフィルタリング UI を追加します。

さらに、コードベースにマージする前にテストが成功する必要があります。Copilot Agent Mode にこれらの作業を依頼します。

1. Copilot との現在の会話を続けるか、**New Chat** を選択して新しい会話を開始します。
2. **Add Context**、**Instructions**、**ui** の順に選択して、instruction file を追加します。

   ![UI instruction file を選択する画面](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューの agent dropdown で引き続き **Agent** が選択されていることを確認します。

   ![Chat ビューの agent picker](../../../_images/shared-chat-mode-selector.png)

4. モデルが **Claude Sonnet 4.5** のままであることを確認します。
5. バックログにある関連 issue の要件に基づいて機能を実装するよう、次の prompt で Copilot に依頼します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調べ、機能に関係する file を探します。データ レイヤーの helper、UI、テストを見つけたあと、file を変更してテストを実行します。

   ![Copilot がプロジェクト file を調べる画面](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトの調査、file の変更、テストの実行などを行います。タスクとコードベースの複雑さによっては数分かかります。処理中にコード エディターで **Keep** と **Undo** が表示されることがあります。Copilot が作業を終えると、すべての変更に **Keep** または **Undo** が表示されるため、作業中に選択する必要はありません。

7. Copilot の確認に応じて **Continue** を選択し、テストを実行します。

   ![テストの実行を確認する Copilot Chat のダイアログ](../../../_images/ex3-agent-mode-run-tests.png)

8. 処理中に一時停止したり、テストが失敗したりする場合があります。問題ありません。Copilot はエラーを検出しなくなるまで、コード生成とテストを繰り返します。

   ![Copilot Agent Mode の完了した Chat セッション](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot やほかの AI tool が生成したコードは、必ずレビューしてください。

10. Web サイトを表示しているブラウザーに戻り、新しい機能を試します。
11. 動作を確認してコードをレビューしたら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

GitHub Copilot Agent Mode を使って、Tailspin Toys Web サイトに機能を追加する方法を学びました。この演習では、次のことを確認しました。

- GitHub Copilot Agent Mode で UI とデータ レイヤーにまたがる新機能を実装する方法。
- Copilot Agent Mode がプロジェクトを調べ、関連ファイルを特定し、複数の変更を調整する方法。
- コードベースにマージする前に、Copilot Agent Mode が生成した変更とテストをレビューする方法。

次は、[Playwright MCP server で機能をテストし][next-lesson]、pull request を作成します。

### 追加の演習 — ページ分割を実装する

ゲームの一覧が増えると、ページ分割が必要になります。この演習で学んだことを使い、Copilot に Web サイトのページ分割を依頼してください。次の点を検討します。

- 既存の instruction file を使うなど、既存のベスト プラクティスに従います。
- ページ分割の方法を決めます。ページ サイズをユーザーが選べるようにするか、固定にするかを検討します。
- 希望する実装に必要なガイダンスを Copilot に prompt で伝えます。
- Copilot に変更とコンテキストを追加で伝え、反復が必要な場合があります。Copilot と作業するときの通常の流れです。

## リソース

- [Copilot の ask、edit、agent mode: それぞれの動作と使い分け][choose-mode]
- [VS Code の agent mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
