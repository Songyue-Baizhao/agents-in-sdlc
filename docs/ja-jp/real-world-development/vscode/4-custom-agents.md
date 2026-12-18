---
title: "演習 4 - Custom agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## Custom agent とは

GitHub Copilot の [custom agent][custom-agents-concept] を使うと、開発ワークフローにある特定のタスクや分野に合わせた、専門的な AI アシスタントを作成できます。repository の `.github/agents` フォルダーに Markdown file で agent を定義し、特定の作業を効果的に行うための明確な instruction、ベスト プラクティス、コーディング パターン、専門知識を Copilot に提供できます。チームは専門知識を再利用できる agent としてまとめられます。たとえば、[WCAG][wcag] 準拠を徹底するアクセシビリティ agent、安全なコーディング プラクティスに従うセキュリティ agent、一貫したテスト パターンを保つテスト agent などです。

custom agent は、プロジェクト内の `.github/agents` フォルダー、またはグローバルな `~/.copilot/agents` に Markdown file で定義します。各 file には、少なくとも `name` と `description` を含む YAML frontmatter を記述し、そのあとに agent の動作、専門知識、instruction を定義する Markdown prompt を記述します。

### Custom agent と agent skill の違い

custom agent と [agent skill][agent-skills-concept] には似ている部分があります。どちらも主に Markdown file で定義し、AI に作業方法を伝えます。わかりやすく言うと、**custom agent は作業者、skill は tool** です。

custom agent は独自のコンテキスト ウィンドウを持ち、作業の一部として skill やほかの agent を調整するように設計されています。この lab では、アクセシビリティ custom agent がアクセシビリティ ガイドラインに沿ってサイトをレビューし、更新します。その作業の中で、pull request ワークフロー skill やテストを実行・管理する skill を呼び出すこともできます。

> [!NOTE]
> custom agent の作成に唯一の正解はありません。AI を使うほかの作業と同じように、環境やシナリオに合わせて試し、改善してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、すべてのユーザーがクラウドファンディング プラットフォームを利用できるよう取り組んでいます。最近のユーザー フィードバックでは、テキストと背景色のコントラストが十分でないため、現在のダーク テーマを読みづらいと感じるユーザーがいることがわかりました。このアクセシビリティの問題を解決するため、デザイン チームはユーザーが切り替えられるハイ コントラスト モードを求めています。

アクセシビリティは重要なため、できるだけ早く実装する必要があります。custom agent を使って機能を生成します。

この演習では、次のことを行います。

- 既存のアクセシビリティ custom agent を確認します。
- Copilot Chat のアクセシビリティ agent を使ってハイ コントラスト モードを実装します。

## アクセシビリティ custom agent を確認する

アクセシビリティ用の custom agent はすでに用意されています。内容を確認して、Copilot をどのようにガイドするかを理解しましょう。

codespace に戻り、ターミナルを開いて `main` からアクセシビリティ作業用の新しいブランチを作成します (演習 3 のフィルタリング PR とは分けて作業します)。

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` field がある YAML frontmatter を確認します。

> [!CAUTION]
> custom agent には `name` と `description` を含む frontmatter が必要です。

3. 続くセクションを読み、次の内容を確認します。
   - アクセシブルな Web サイトのコード生成に関する主な責任。
   - アクセシビリティのベスト プラクティス。
   - HTML、CSS、JavaScript のコード例。
   - よくある問題と間違い。

## Copilot Chat で custom agent を使う

VS Code では、`.github/agents` に定義した custom agent がすべて Copilot Chat ビュー下部の agents dropdown に表示されます。custom agent を選択すると、その agent 専用の instruction と tool が適用された chat session を開始できます。

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に、codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を始めます。モードとモデルの選択は演習によって異なります。それぞれの手順で必要な場合に説明します。

1. まだ選択されていない場合は、Chat ビューの agent dropdown で **Agent** を選択します。

   ![Chat ビューの agent picker](../../../_images/shared-chat-mode-selector.png)

2. Chat ビュー下部の agents dropdown を選択します (現在の agent が表示されます。既定では **default** です)。
3. 利用可能な agent から **Accessibility agent** を選択します。
4. 次の prompt をアクセシビリティ agent に送信します。

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. Copilot Chat はコードベースを調べ、変更を提案してプロジェクト file に適用します。各編集は file path とレビューできる diff とともに chat に表示されます。
6. agent が変更した file が増えると、**Files changed** の表示も更新されます。

> [!NOTE]
> この作業には数分かかる場合があります。Copilot は実際に repository を変更し、Astro component、CSS、関連テストなどを編集します。

次の演習では、進行中の作業をレビューして案内します。

## まとめと次のステップ

GitHub Copilot の [custom agent][custom-agents] を確認しました。custom agent は、特定のタスクや分野に合わせた専門的な AI アシスタントです。custom agent を使うと、チームの専門知識と標準を再利用できる agent にまとめ、Copilot が作業をより効果的に進められるようにできます。

この演習では、次のことを行いました。

- custom agent の定義方法を確認しました。
- Copilot Chat の agent mode で custom agent を使いました。

次は、agent の変更をレビューし、同じセッションにライト モードの切り替えを追加するよう依頼して、[作業を監視して案内します][next-lesson]。

## リソース

- [Custom agent について][custom-agents]
- [IDE で custom agent を作成する][creating-custom-agents-ide]
- [VS Code の custom agent][custom-agents-vscode]
- [Custom agent の設定][custom-agents-config]
- [awesome-copilot の custom agent][awesome-copilot-agents]

---

| [← 前のレッスン: Playwright MCP server で機能をテストする][previous-lesson] | [次のレッスン: agent の監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
