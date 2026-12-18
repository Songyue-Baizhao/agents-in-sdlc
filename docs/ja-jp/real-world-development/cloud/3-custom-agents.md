---
title: "演習 3 - Custom agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## Custom agent とは

GitHub Copilot の [custom agent][custom-agents-concept] を使うと、開発ワークフローにある特定のタスクや分野に合わせた、専門的な AI アシスタントを作成できます。repository の `.github/agents` フォルダーに Markdown ファイルで agent を定義し、特定の作業を効果的に行うための明確な instruction、ベスト プラクティス、コーディング パターン、専門知識を Copilot に提供できます。チームは専門知識を再利用できる agent としてまとめられます。たとえば、[WCAG][wcag] 準拠を徹底するアクセシビリティ agent、安全なコーディング プラクティスに従うセキュリティ agent、一貫したテスト パターンを保つテスト agent などです。

custom agent は、プロジェクト内の `.github/agents` フォルダー、またはグローバルな `~/.copilot/agents` に Markdown ファイルで定義します。各ファイルには、少なくとも `name` と `description` を含む YAML frontmatter を記述し、そのあとに agent の動作、専門知識、instruction を定義する Markdown prompt を記述します。

### Custom agent と agent skill の違い

custom agent と [agent skill][agent-skills-concept] には似ている部分があります。どちらも主に Markdown ファイルで定義し、AI に作業方法を伝えます。わかりやすく言うと、**custom agent は作業者、skill は tool** です。

custom agent は独自のコンテキスト ウィンドウを持ち、作業の一部として skill やほかの agent を調整するように設計されています。この演習では、アクセシビリティ custom agent がアクセシビリティ ガイドラインに沿ってサイトをレビューし、更新します。その作業の中で、pull request ワークフロー skill やテストを実行・管理する skill を呼び出すこともできます。

> [!NOTE]
> custom agent の作成に唯一の正解はありません。AI を使うほかの作業と同じように、環境やシナリオに合わせて試し、改善してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

この演習では、custom agent を使って次のことを行います。

- custom agent の定義方法を確認します。
- custom agent にタスクを割り当てます。

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、すべてのユーザーがクラウドファンディング プラットフォームを利用できるよう取り組んでいます。最近のユーザー フィードバックでは、テキストと背景色のコントラストが十分でないため、現在のダーク テーマを読みづらいと感じるユーザーがいることがわかりました。このアクセシビリティの問題を解決するため、デザイン チームはユーザーが切り替えられるハイ コントラスト モードを求めています。

アクセシビリティは重要なため、できるだけ早く実装する必要があります。custom agent を使って機能を生成します。

## アクセシビリティ custom agent を確認する

アクセシビリティ用の custom agent はすでに用意されています。内容を確認して、Copilot をどのようにガイドするかを理解しましょう。

codespace に戻り、アクセシビリティ custom agent のファイルを確認します。

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` フィールドがある YAML frontmatter を確認します。

> [!CAUTION]
> custom agent には `name` と `description` を含む frontmatter が必要です。

3. 続くセクションを読み、次の内容を確認します。
   - アクセシブルな Web サイトのコード生成に関する主な責任。
   - アクセシビリティのベスト プラクティス。
   - HTML、CSS、JavaScript のコード例。
   - よくある問題と間違い。

## issue を作成して割り当てる

Mission control は、環境の agent を管理する場所です。Copilot cloud agent にタスクを割り当て、監視し、作業中のセッションに追加のガイダンスを伝えられます。まず、ハイ コントラスト モードの作成を Copilot に依頼します。

1. repository に移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい issue のダイアログを開きます。
4. **Blank issue** を選択して、空の issue を作成します。
5. **Title** に `Add high contrast mode to website` と入力します。
6. **Description** に次の内容を入力します。

    ```plaintext
    We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
    ```

7. **Create** を選択して issue を作成します。
8. 右側の **Assign to Copilot** を選択して、割り当てのダイアログを開きます。
9. custom agent の一覧から **Accessibility agent** を選択します。

    ![custom agent と Accessibility が強調表示された cloud agent 割り当て画面](../../../_images/ex5-select-custom-agent.png)

10. **Assign** を選択します。
11. Copilot がバックグラウンドで作業を開始します。

## まとめと次のステップ

GitHub Copilot の [custom agent][custom-agents] を確認しました。custom agent は、特定のタスクや分野に合わせた専門的な AI アシスタントです。custom agent を使うと、チームの専門知識と標準を再利用できる agent にまとめ、Copilot が作業をより効果的に進められるようにできます。

この演習では、次のことを行いました。

- custom agent の定義方法を確認しました。
- custom agent にタスクを割り当てました。

Copilot がハイ コントラスト モードを実装している間に、[mission control から agent セッションを監視して案内します][next-lesson]。

## リソース

- [Custom agent について][custom-agents]
- [組織で custom agent を使う準備をする][org-custom-agents]
- [Enterprise で custom agent を使う準備をする][enterprise-custom-agents]

---

| [← 前のレッスン: GitHub Copilot cloud agent][previous-lesson] | [次のレッスン: agent の監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
