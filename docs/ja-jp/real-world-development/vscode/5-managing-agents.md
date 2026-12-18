---
title: "演習 5 - agent を監視して管理する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: Custom agent][previous-lesson] |
|:--|

GitHub Copilot を agent mode で使うと、コードベースを調べ、変更を提案し、file を編集し、command を実行するなど、自律的に作業します。VS Code の Copilot Chat では、作業は自分のマシンでリアルタイムに進むため、tool の呼び出しや file の編集を逐一確認できます。diff をインラインでレビューし、個々の変更を受け入れるか拒否するか選び、エディターを離れずに追加の prompt で会話を調整・拡張できます。

この演習では、次のことを行います。

- アクセシビリティ agent の作業をリアルタイムで監視します。
- 提案された file の編集をレビューして受け入れます。
- セッション中に agent に依頼を追加し、ハイ コントラストとともにライト モードの切り替えを追加します。

## シナリオ

[演習 4][previous-lesson] で使ったアクセシビリティ custom agent は、ハイ コントラスト モードを実装中です。作業中にデザイン チームから追加の依頼がありました。既定のテーマが暗すぎると感じるユーザーのために、ライト モードの切り替えも追加してほしいとのことです。新しい会話を始めるのではなく、既存のセッションに依頼を追加します。

## Copilot の進捗を監視する

Copilot Chat ビューには、agent が調べた file、実行した command、提案した編集など、各手順が表示されます。file の編集は diff と **Keep** / **Undo** の操作とともに chat に表示されます。

1. 演習 4 で使った Copilot Chat ビューに戻ります。
2. agent の作業中に chat をスクロールし、tool の呼び出しを確認します。file の読み取りと編集、実行を求められたターミナル command が表示されます。
3. agent が file の編集を提案すると、diff がインラインで表示されます。
    - 変更を受け入れるには **Keep** を選択します。
    - 変更を取り消し、agent に再度試してもらうには **Undo** を選択します。
4. chat 上部の **Files changed** 表示を開くと、このセッション中に agent が変更した file 全体を確認できます。

> [!NOTE]
> ターミナル command の実行などで tool の権限が必要になると、agent は一時停止し **Allow** を表示します。許可する command を確認してから承認してください。

5. agent がハイ コントラスト モードの実装を終えるまで待ちます。最後に変更内容の概要が表示されます。

## agent にライト モードを追加するよう依頼する

ハイ コントラスト モードができたので、同じ会話でライト モードの切り替えも追加します。同じ chat session を続けるため、agent は前の作業で変更した component、採用したスタイル、設定した local storage の方法などのコンテキストを保持しています。

1. Copilot Chat の入力欄に次の prompt を送信します。

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. agent は前の変更を確認し、ライト モードの追加を提案します。
3. 変更ごとに diff を確認し、これまでと同じように **Keep** または **Undo** を選択します。
4. agent が希望と異なる方向に進んだ場合 (たとえば toggle UI を意図しない形で再構成しようとした場合) は、chat 入力欄の横にある **Stop** ボタンで停止し、追加の説明を送信します。

> [!TIP]
> セッション中の agent に追加の指示を出すと、最初からやり直すより早く作業できます。たとえば「CSS を簡潔にして、selector の重複ではなく CSS variable を使う」、「toggle を 3 つにせず既存の設定 panel にライト モードを追加する」、「両方の toggle にキーボード ショートカットも追加する」といった prompt で調整や拡張ができます。

## 変更された file をレビューする

commit する前に、agent が変更した内容をすべて確認します。

1. VS Code で **Source Control** ビューを開きます。
2. 変更された file の一覧を確認します。Astro component、style、関連するテストが更新されています。
3. 変更された file をいくつか開き、diff を確認します。custom agent のアクセシビリティ パターン、ARIA 属性、キーボード操作、semantic HTML、local storage による設定の保存が反映されていることを確認します。
4. 問題がなければ、Source Control パネルから変更を stage して commit します。次のレッスンで公開します。

## まとめと次のステップ

Copilot Chat の agent mode を使い、進行中のセッションを監視して案内しました。file の編集を確認して受け入れるか拒否するか選び、コンテキストを失わずに作業を拡張する prompt を追加しました。

この演習では、次のことを行いました。

- agent の作業をリアルタイムで監視しました。
- 個々の file の編集を受け入れたり拒否したりしました。
- 追加の prompt で、進行中のセッションを調整しました。

[次のレッスン][next-lesson]では、アクセシビリティ機能を pull request として公開し、この lab でローカル custom agent が作成した変更をレビューします。

## リソース

- [VS Code の Copilot Chat][copilot-chat-vscode]
- [Agent mode の使い方][agent-mode]

---

| [← 前のレッスン: Custom agent][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
