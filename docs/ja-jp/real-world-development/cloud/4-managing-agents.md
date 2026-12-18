---
title: "演習 4 - agent を監視して管理する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

ここまでの演習では、ユーザー体験の改善と機能追加を目的に、GitHub Copilot cloud agent に 3 つの別々のタスクを依頼しました。cloud agent は非同期かつ自律的に動作しますが、タスクを監視することも重要です。

cloud agent に割り当てたタスクを管理する方法はいくつかあります。GitHub.com の [agents page][agents-page] では、open pull request (PR) があるすべての agent タスクを確認できます。実行された操作を調べたり、実行中のセッションに追加のガイダンスを伝えたりできます。

このレッスンでは、次のことを行います。

- agents page で cloud agent のタスクを監視します。
- 実行中のセッションに依頼を追加し、機能を拡張します。

## シナリオ

ハイ コントラスト モードの作成を依頼したあと、チームはライト モードも追加する良い機会だと考えました。サイトのスタイル更新と切り替え機能を実装中のため、ライト モードも一緒に追加するのが合理的です。agent がハイ コントラストに加えてライト モードも追加するよう、作業の範囲を調整します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの現在の状態を確認します。

1. [Copilot agents page](https://github.com/copilot/agents) に移動します。
2. メイン ペインと左側のペインに表示されるタスクの一覧を確認します。Copilot に割り当てた次のタスクが表示されます。
    - コードベースのドキュメントを更新する。
    - ゲームを変更する API を生成する。
    - Web サイトにハイ コントラスト モードを追加する。
3. 実行中のタスクを選択し、Copilot が実行した操作を確認します。次のような操作が含まれます。
    - repository からコードを checkout する。
    - Copilot の作業環境を作成する。
    - MCP server をセットアップする。
    - 割り当てられたタスクを完了するための各種手順を実行する。

> [!NOTE]
> 表示される手順は、Copilot の作業状況や採用した方法によって異なります。

4. 右側に表示される pull request (PR) ペインも確認します。PR と変更されたファイルを確認し、追加で監視できます。

## cloud agent の作業を調整する

実行中のタスクを確認できたので、Copilot がハイ コントラスト モードに取り組んでいる間に、ライト モードの切り替えも追加するよう依頼します。

1. ハイ コントラスト モードの追加に関するセッションを選択します。表示されるタイトルは、Copilot が付けた名前や作業状況によって異なります。

    ![mission control に表示されるアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業が始まったことを示すメッセージが表示されるまで、数分間セッションを確認します。
3. **Steer active session while Copilot is working** ダイアログに次の prompt を入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Copilot が作業中の agent task に指示を追加するダイアログ](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押して prompt を送信します。
5. Copilot が prompt を認識し、作業に含めることを確認します。

## Copilot の作業を待つ

先ほどと同じように、Copilot が更新されたタスクに取り組みます。メッセージを送信した時点で進行中だった手順が終わると、新しい依頼が作業に加えられます。

今回も数分かかります。その間に休憩して、ここまでに学んだことや試したことを振り返りましょう。

## まとめと次のステップ

Copilot agents page を使って、GitHub Copilot cloud agent のタスクを監視し、案内する方法を確認しました。mission control では、実行中と完了済みのタスクを追跡し、作業内容をレビューして、進行中のタスクの範囲を調整したり追加のガイダンスを伝えたりできます。

このレッスンでは、次のことを行いました。

- mission control と agents page で cloud agent のタスクを監視しました。
- 実行中のセッションに追加機能を依頼しました。

Copilot がアクセシビリティ機能を実装している間に、[Copilot が作成した pull request を反復して改善します][next-lesson]。

## リソース

- [Copilot agents page][agents-page]
- [Custom agent について][custom-agents]

---

| [← 前のレッスン: Custom agent][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
