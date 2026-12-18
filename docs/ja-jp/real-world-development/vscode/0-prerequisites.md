---
title: "演習 0: 前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

VS Code の演習を始める前に、必要なものを準備します。Tailspin Toys repository のコピーを作成し、作業用の [codespace][codespaces] を起動します。エディターで GitHub Copilot Chat が動作することも確認します。

## 演習用 repository をセットアップする

演習で作成するコードのために、[template][template-repository] から自分用の repository を作成します。新しい repository には演習に必要なファイルがすべて含まれます。演習中はこの repository を使います。

1. 新しいブラウザー ウィンドウで [Tailspin Toys template][tailspin-template] に移動します。
2. lab repository のページで **Use this template** ボタンを選択し、自分用のコピーを作成します。続いて **Create a new repository** を選択します。

    ![Use this template ボタン](../../../_images/ex0-use-template.png)

3. GitHub または Microsoft 主催のイベントでワークショップを受講している場合は、メンターの案内に従います。それ以外の場合は、GitHub Copilot を利用できる組織に新しい repository を作成します。

    ![repository template の設定を入力する画面](../../../_images/ex0-repository-settings.png)

4. 作成した repository のパス (**organization-or-user-name/repository-name**) を控えておきます。演習中に参照します。

> [!NOTE]
> **バックログの準備は完了しています**
>
> template から repository を作成すると、GitHub issue のバックログも自動的に作成されます。ワークショップではこの issue を使って作業します。自分で issue を登録する必要はありません。

## Codespace を作成する

次に、codespace を使って演習に取り組みます。

[GitHub Codespaces][codespaces] は、ブラウザーから直接コードを作成、実行、デバッグできるクラウド開発環境です。複数のプログラミング言語、拡張機能、tool に対応した、機能豊富な IDE を利用できます。

1. 作成した repository に移動します。
2. 緑色の **Code** ボタンを選択します。

    ![Code ボタンを選択する](../../../_images/ex0-code-button.png)

3. **Codespaces** タブを選択し、**+** ボタンを選択して新しい Codespace を作成します。

    ![新しい codespace を作成する](../../../_images/ex0-create-codespace.png)

codespace の作成には数分かかりますが、サービスを手動でインストールするよりも早く完了します。その間に GitHub Copilot のほかの機能を確認してもかまいません。次の演習で詳しく説明します。

> [!CAUTION]
> 今後の演習でも codespace を使います。いったん、ブラウザーのタブで開いたままにしてください。

> [!NOTE]
> このワークショップは codespace またはローカルの [dev container][dev-containers] で動作するように構成されています。どちらも必要な前提条件がインストール済みの環境を提供します。ローカルで実行する場合は、VS Code で clone した repository を開き、表示されたら **コンテナーで再度開く**を選択します。codespace と同じ dev container が構築されます。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## GitHub Copilot Chat と agent mode を使う

VS Code で GitHub Copilot Chat の agent mode を使うには、IDE に GitHub Copilot Chat 拡張機能がインストールされている必要があります。GitHub Codespaces を使っている場合は、すでにインストールされています。

> [!TIP]
> GitHub Copilot Chat 拡張機能がインストールされていない場合は、[Visual Studio Code Marketplace からインストール][copilot-chat-extension]できます。または Visual Studio Code の Extensions ビューを開き、**GitHub Copilot Chat** を検索して **Install** を選択します。

拡張機能をインストールしたら、利用するために GitHub アカウントで認証する必要がある場合があります。

1. codespace に戻ります。
2. エディターの右側に Copilot Chat が表示されていない場合は、codespace の上部にある **Copilot Chat** アイコンを選択します。
3. Copilot Chat ウィンドウに「Hello world」などのメッセージを入力して Enter を押します。Copilot Chat が有効になります。
4. 認証されていない場合は、GitHub アカウントへのサインインを求められます。画面の案内に従って認証します。

    ![Copilot Chat の認証を求める画面](../../../_images/ex1-copilot-authentication.png)

5. 認証が完了すると、Copilot Chat ウィンドウが表示されます。

## まとめ

演習用 repository のコピーを作成し、コード作成に使う codespace の準備を始めました。

## 次のステップ

Copilot を使ってみましょう。プロジェクトの規約を Copilot に伝える[演習 1 - Custom instruction][next-lesson]に進んでください。

## リソース

- [GitHub Codespaces の概要][codespaces]
- [template から repository を作成する][template-repository]
- [Codespaces を使い始める][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
