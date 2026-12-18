---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2 つの pull request、再利用可能なカスタマイズ、追加のリソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot CLI を使って、Tailspin Toys の一連のワークフローを進めました。次のことを行いました。

- Codespace を準備し、Copilot CLI をインストールして、プロジェクトを確認し、登録済みのフィルタリング issue を見つけました。
- 星評価を追加し、転送されたブラウザーで結果をレビューして、最初の pull request (PR) を手動でマージしました。
- フィルタリング issue から作業を始め、Plan モードで方法を決め、Autopilot モードで実装し、Interactive モードでレビューしました。
- custom instruction でエージェントをガイドし、既存の `quality-checks` skill をカスタマイズして、unit test、lint、type check を実行しました。
- Playwright Model Context Protocol (MCP) server を追加し、実際のブラウザーでフィルタリング機能を確認しました。
- 品質保証 (QA) の custom agent を作成して選択し、要件、カバレッジ、skill の結果、ブラウザーでの検証根拠を確認しました。
- フィルタリング機能の変更全体をレビューし、Agent Merge による PR のマージを許可しました。
- コンテキスト、モデル、共有、任意の cloud agent への委任に使える slash command を確認しました。

## リリースした機能

このワークショップでは、更新した `main` からそれぞれブランチを作り、2 つの PR を作成しました。

1. **星評価:** 既存の `starRating` と、評価がないことを示す表示をゲームカードに追加します。
2. **フィルタリングと品質ワークフロー:** フィルタリング機能を実装し、instruction を更新して機能に適用し、`quality-checks` のレポートをカスタマイズし、QA プロファイルを作成して、関連するテストを追加します。

フィルタリングの計画から PR の作成までは、同じ会話とブランチを使いました。ワークショップを簡潔にするため、作業を 1 つの PR にまとめました。

## さまざまな検証方法

自動テスト、自分で行うブラウザーの確認、MCP を介した Copilot によるブラウザー操作という、複数の方法でコードを確認しました。`quality-checks` skill は unit test、lint、type check を実行し、新しい形式で結果を報告しました。QA agent は、要件とテスト カバレッジのレビューにその結果を加えて確認しました。

追加するテストは、実際に不足している範囲を補うものにしてください。QA の実行で新しいテストが必要ない場合もあります。マージを許可する前に、コードと検証の根拠を確認し、変更後は影響する検証結果を更新してください。

## ベスト プラクティス

Copilot に与えるコンテキストと tool が、作業結果に影響します。このワークショップでは、instruction を更新し、skill をカスタマイズし、QA プロファイルを作成し、MCP server を設定しました。会話をまたいでこれらのカスタマイズを再利用し、チームのニーズに合わせて調整できます。instruction は標準を定め、skill は繰り返し実行できるタスクをまとめ、custom agent は専門的な役割を定義し、MCP server は外部 tool に接続します。エージェントの要約だけでなく、実際の変更と tool の結果を確認してください。

タスクに応じて**モードとモデル**を選択します。**Plan** は実装前に方法を検討するとき、**Interactive** は変更に関与し続けたいとき、**Autopilot** は範囲が明確なタスクを実行するときに使います。定型的な編集には高速なモデルを、複雑な作業には高性能なモデルを選択します。

環境と同じくらい、コンテキストも重要です。何を、なぜ、どのように作成したいのかを明確に伝えると、出力は大きく変わります。

## さらに試す

基本的なワークフローを完了しました。次の CLI 機能も試してみてください。

- `/review` で、code review agent に変更の分析を依頼します。
- `/rubber-duck` で、問題について対話し、別の視点を得ます。
- `/fleet` で、独立したサブタスクを並行して調整します。
- `/worktree` で、別のタスクを分離します。
- `/delegate` で、タスクを Copilot cloud agent に送ります。

## 次のステップ

どの tool も、使い続けることで活用方法が上達します。実際の製品コードや趣味のコード、長い間作りたいと思っていた小さなアプリなどで活用してください。チームと学びを共有し、ほかの人からも学びましょう。ドキュメントも引き続き確認してください。

ターミナルから Tailspin Toys を拡張したい場合は、任意の[Foundry Backer Concierge シリーズ][foundry]に進みます。別の環境で試す場合は、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、または [Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI で pull request を管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
