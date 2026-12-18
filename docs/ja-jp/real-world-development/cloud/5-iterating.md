---
title: "演習 5: GitHub Copilot の作業を反復して改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: agent の管理][previous-lesson] |
|:--|

## 作業をレビューする

この演習では、ユーザー体験の改善と機能追加を目的に、GitHub Copilot と複数のタスクに取り組みました。Copilot にコードのドキュメント追加、デザイン チームが改善を重ねられる関連ゲーム機能の作成、ハイ コントラストとライト モードの切り替えなどのアクセシビリティ機能を依頼しました。コードの変更を確認し、必要に応じて Copilot にフィードバックを伝え、作業を改善します。

### シナリオ

ここまで何度も説明したように、生成 AI を追加しても、ソフトウェア設計と DevOps の基本は変わりません。生成されたコードをレビューし、通常の DevOps プロセスに沿って作業します。そこで、チームのレビューを有効にする前に、Copilot が作成したドキュメント、関連ゲーム機能、アクセシビリティ機能を確認します。

## GitHub Copilot cloud agent のセキュリティ

Copilot cloud agent は非同期に、監視されずに作業するため、安全性を確保するためのセキュリティ制約が設定されています。次のような制約があります。

- Copilot は repository への読み取り権限を持ち、書き込みはコード用ブランチに対してのみ許可されます。
- cloud agent は GitHub Actions 内で動作し、作業用に分離された一時的な環境を作成します。
- GitHub Actions workflow の実行には、人による承認が必要です。
- MCP server などの[外部リソースへのアクセスは、既定で制限されています](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)。

## 生成されたドキュメントをレビューする

GitHub Copilot cloud agent が作成した最初の pull request (PR)、つまりコードへのドキュメント追加を確認します。GitHub.com の標準的な PR 画面を使います。

> [!NOTE]
> PR を確認すると、GitHub Copilot が firewall によってブロックされているという警告が表示される場合があります。MCP server への外部アクセスなどが既定で制限されているため、これは**想定される動作**です。必要であれば、[Copilot cloud agent の firewall をカスタマイズまたは無効化][agent-firewall]できます。

1. github.com の repository に戻ります。
2. **Pull Requests** を選択して、pull request の一覧を開きます。
3. **Add missing documentation** など、同様のタイトルが付いた pull request を開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、pull request のタイトルに **[WIP]** が含まれます。その場合は、Copilot の作業が完了するまで待ちます。数分かかることもあるので、休憩したり、これまでに学んだことを振り返ったりしてください。

4. pull request の準備ができたら **Files changed** タブを選択し、変更をレビューします。

    ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. 新しい TSDoc doc comment やその他のドキュメントを含む、更新されたコードを確認します。変更内容は状況によって異なります。

    変更を確認するときは、TSDoc doc comment、TypeScript の規約、コメント ヘッダーを探します。演習 2 の最初に確認した custom instruction file による変更です。

6. 更新内容を確認して問題がなければ、**Conversation** タブに戻り、下にスクロールします。
7. 一部の workflow が承認待ちになっていることを示す表示を探します。
8. workflow が承認待ちの場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. pull request のチェック欄で workflow がキューに追加されたことを確認します。問題がなければ、単一の Astro app のプロジェクト チェックが成功します。完了まで数分かかる場合があります。

## GitHub Copilot に変更を依頼する

pull request で Copilot とやり取りする方法は、変更を受け取るだけではありません。チーム メンバーに依頼するのと同じように、pull request やコードのインライン コメントで Copilot にメンションできます。Copilot はコメントを確認し、対応するためのセッションを開始します。結果は確率的に変わるため、依頼する内容を固定できません。たとえば、次のような変更を依頼できます。

- 各コード ファイルの先頭に、内容を簡潔に説明するコメント ヘッダーを追加する。
- TypeScript と Astro のファイルに TSDoc doc comment を追加する。
- Astro app の構造を説明する README を作成する。

1. 上記の案や、コードベースのドキュメントに関する別の案を使い、**@copilot** をメンションして生成されたドキュメントの変更を依頼するコメントを追加します。
2. **View Session** を選択して、Copilot の作業を確認します。Copilot が更新用の新しいセッションを開始します。
3. **Back to pull request** を選択すると、pull request に戻れます。

    ![Back to pull request](../../../_images/ex7-back-to-pr.png)

4. Copilot の作業が完了すると、pull request に新しい commit が追加されます。
5. **Files changed** タブを選択して、変更をレビューします。

納得できるまで Copilot と反復して作業できます。準備ができたら、PR を draft からレビュー可能な状態に変更して、main ブランチにマージします。

![PR をレビュー可能な状態に変更する](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する issue を解決するため、Copilot が作成した PR を確認します。

1. GitHub.com の repository に戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** など、同様のタイトルの PR を選択します。
4. **Files changed** タブを選択し、生成されたコードをレビューします。
5. 更新内容を確認して問題がなければ、**Conversation** タブに戻り、下にスクロールします。
6. 一部の workflow が承認待ちになっていることを示す表示を探します。
7. workflow が承認待ちの場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

8. pull request のチェック欄で workflow がキューに追加されたことを確認します。問題がなければ、単一の Astro app のプロジェクト チェックが成功します。完了まで数分かかる場合があります。
9. **任意:** Codespace でこのブランチに切り替え、関連ゲーム機能を手動でテストできます。Codespace に移動してターミナルを開き、次のコマンドを実行します。`<branch-name>` は Copilot が作成したブランチ名 (例: **copilot/fix-8**) に置き換えてください。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot が関連ゲーム機能を作成しました。先ほどと同じように、Copilot cloud agent に更新を依頼して反復できます。たとえば、表示する関連ゲームの数を調整したり、コメント ヘッダーや TSDoc doc comment の追加を依頼したりできます。この作業を依頼したのは、custom instruction を更新する**前**だったことを思い出してください。これまでと同様に、**Conversation** タブでコメントを追加すると、Copilot が内容を確認して新しいセッションを開始します。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティ custom agent を使って実装したアクセシビリティ機能を確認します。この PR には、演習 3 で依頼したハイ コントラスト モードと、演習 4 の mission control で追加を依頼したライト モードが含まれます。

1. GitHub.com の repository に戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** など、同様のタイトルの PR を選択します。

> [!NOTE]
> Copilot がまだ作業中の場合、pull request のタイトルに **[WIP]** が含まれます。その場合は、作業が完了するまで待ちます。数分かかる場合があります。

4. **Files changed** タブを選択し、生成されたコードをレビューします。
5. 実装を確認し、特に次の点に注意します。
   - モードを切り替える UI component
   - ユーザー設定を保存する local storage の使い方
   - ハイ コントラストとライト モードの CSS またはスタイルの変更
   - アクセシビリティ属性 (ARIA label、キーボード操作など)
   - モード切り替えを管理する JavaScript/TypeScript コード

6. 更新内容を確認して問題がなければ、**Conversation** タブに戻り、下にスクロールします。
7. 一部の workflow が承認待ちになっていることを示す表示を探します。
8. workflow が承認待ちの場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. pull request のチェック欄で workflow がキューに追加されたことを確認します。問題がなければ、単一の Astro app のプロジェクト チェックが成功します。完了まで数分かかる場合があります。
10. **任意:** Codespace でこのブランチに切り替え、アクセシビリティ機能を手動でテストできます。Codespace に移動してターミナルを開き、次のコマンドを実行します。`<branch-name>` は Copilot が作成したブランチ名に置き換えてください。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    その後、アプリケーションを起動し、ブラウザーでハイ コントラストとライト モードを切り替えます。ページを再読み込みしても設定が保持されることを確認してください。

アクセシビリティ custom agent が、アクセシビリティのベスト プラクティスに沿って機能を実装するよう Copilot をガイドしたことがわかります。アクセシビリティに関する懸念や改善点があれば、前の PR と同じようにコメントで **@copilot** に更新を依頼できます。

## 任意の演習 — 委任を続ける

cloud agent は、実際のバックログ項目を割り当てて、別の作業に取り組んでいる間に処理してもらうと効果的です。repository に issue をいくつか追加して Copilot に割り当て、この方法を習慣にしましょう。たとえば、次のような作業があります。

- ゲーム詳細ページに支援者向けの関心フォームを作成する。
- ゲーム一覧ページにページネーションを実装する。
- データ アクセス helper に入力検証とエラー処理を追加する。

## まとめ

Cloud agent harness を完了しました。各レッスンでは、次のことを行いました。

- **repository に用意された custom instruction file を確認**し、その内容が後の cloud agent の出力にどう影響するかを確かめました。
- **issue を Copilot cloud agent に割り当て**、環境のセットアップ、計画、非同期の実行を確認しました。
- **アクセシビリティ用の custom agent を作成して使い**、ハイ コントラストとライト モードの切り替えを追加しました。
- **Copilot agents page を mission control として使い**、作業中のアクセシビリティ セッションを監視して案内しました。
- **cloud agent の pull request をレビューして反復**し、`@copilot` に変更を依頼して workflow を承認しました。

## レビューと次のステップ

Cloud agent harness を完了しました。さらに学びたい場合は、ここで試した内容を補完する別の harness に進んでください。

- 🖥️ **[VS Code harness](../../vscode/)** — IDE で Copilot Chat の agent mode と MCP integration を試します。
- 💻 **[CLI harness](../../cli/)** — Plan と Autopilot、agent skill、QA custom agent、Playwright MCP、Agent Merge、任意の `/delegate` を使い、ターミナルからレビュー済みの変更を 2 つリリースします。

自分の repository でも、次のような作業を試せます。

- リファクタリングやテスト カバレッジの issue を cloud agent に割り当てます。
- 別の分野を担当する custom agent を作成します。
- 別の技術スタック向けに `copilot-setup-steps.yml` を設定します。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot agent について][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent の setup workflow に関するベスト プラクティス][cloud-agent-best-practices]
- [Copilot cloud agent firewall を設定する][agent-firewall]

---

| [← 前のレッスン: agent の管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
