---
title: "演習 1 - Custom instruction (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: GitHub Copilot cloud agent →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で進める必要がある場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストを利用できるようにします。[instruction file][instruction-files] は、Copilot が必要な作業だけでなく、その進め方も理解できるようにガイダンスを提供します。

この演習では、次のことを行います。

- repository の custom instruction とパス単位の instruction file を通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot にどう伝わるかを確認します。
- `.github/copilot-instructions.md` に、repository 全体に適用する新しい標準を追加します。

> [!NOTE]
> VS Code と CLI の harness とは異なり、この演習では変更前後の prompt を実行しません。Copilot cloud agent は GitHub issue に対して非同期で動作するため、影響をリアルタイムで並べて示すのは困難です。cloud agent が作成した pull request をこの harness の後半でレビューするときに、instruction file の影響を確認します。

## Instruction file

### シナリオ

優れた開発チームと同じように、Tailspin Toys にも開発プラクティスに関するガイドラインと要件があります。たとえば次のとおりです。

- データ レイヤーには常に unit test が必要です。
- UI はダーク モードで、モダンな印象にする必要があります。
- ドキュメントは TSDoc doc comment としてコード内に追加します。
- 各ファイルの先頭には、ファイルの役割を説明するコメント ブロックを追加します。

instruction file を使い、これらのプラクティスに沿ってタスクを実行するための情報を Copilot に提供します。

### Custom instruction

custom instruction を使うと、コーディング スタイルや要件を Copilot に理解させるためのコンテキストや設定を提供できます。コーディング規約、ライブラリ、コメントの書き方などを指定することで、関連性の高い提案やコード スニペットを得やすくなります。instruction は repository 全体向けにも、特定のファイル種別に適用するタスク レベルのコンテキストとしても作成できます。

instruction file には 2 種類あります。

- `.github/copilot-instructions.md` は、repository に対する**すべて**のリクエストで Copilot に送信される単一の instruction file です。技術スタック、開発中のものの概要、ベスト プラクティス、全般的なガイダンスなど、ほとんどの chat や CLI リクエストで役立つプロジェクト レベルの情報を記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル種別向けに作成できます。TypeScript や Astro などの言語、UI component や unit test などの作業に関するガイドラインを記載できます。

> [!NOTE]
> IDE で作業する場合、instruction file は Copilot Chat のコード生成にのみ使われ、コード補完や next-edit suggestion には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時に repository レベルの instruction と `applyTo` frontmatter を持つ `*.instructions.md` file の両方を使います。
>
> Copilot は AGENTS.md や CLAUDE.md など、[ほかの標準形式の instruction file][custom-instructions-support] もサポートしています。

### Instruction file を管理するためのベスト プラクティス

instruction file の作成に関する詳細な説明は、このワークショップの範囲外です。ただし、サンプル プロジェクトには代表的な方法が含まれています。基本的な考え方は次のとおりです。

- `copilot-instructions.md` には、開発中のもの、プロジェクト構造、全体的なコーディング標準など、プロジェクト レベルのガイダンスを記載します。
- `*.instructions.md` file は、unit test、Astro component、データ レイヤーなどのファイル種別や、特定のタスク向けに使います。
- 自然な言葉で、明確なガイダンスを記載します。望ましいコードと望ましくないコードの例を示します。

instruction file の作成方法にも、AI の使い方にも唯一の正解はありません。試しながら、プロジェクトに合った方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うすべてのプロジェクトに、十分な instruction file を用意してください。このプロジェクトを確認すると、[UI 更新][ui-instructions]や [Astro][astro-instructions] など、多くのタスクに対応する file があることに気づくでしょう。
>
> Copilot は instruction file の生成も支援できます。各 surface での手順は異なります (例: VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init`)。詳細が関係する場面では、使用中の surface のレッスンで説明します。
>
> template や出発点を探す場合は、instruction file、custom agent、その他のリソースをまとめた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトの custom instruction file を確認する

この repository に含まれる instruction file を確認します。中核となる `copilot-instructions.md` と、タスク別の `*.instructions.md` file を、エディターまたは GitHub web UI で開きます。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡潔な説明と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の下にある **GitHub Actions Workflows** のガイダンスにも注目してください。Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開いて確認します。Astro file、Drizzle データ レイヤー、テストなどに関する instruction があります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` field は、どのファイルに instruction を適用するかを決める glob (repository root からの相対パス) です。この例では、`**/*.test.ts` に一致する TypeScript test file が対象です。
5. このプロジェクトの unit test 作成に特化した instruction を確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、一番下まで確認します。`unit-tests.instructions.md` のようなほかの instruction file や、プロジェクト内の file へのリンクがあります。大きな instruction を小さく再利用しやすい単位に分け、コード生成時の例を示せます。そこに記載されたパスは repository root ではなく、instruction file からの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング標準が記載されていますが、コード内ドキュメントはまだ必須ではありません。次の手順で、TSDoc doc comment とファイル コメント ヘッダーのルールを追加します。

## repository 標準を追加する

ここで行う編集は 1 つです。`.github/copilot-instructions.md` に、コード内で TSDoc doc comment とファイル コメント ヘッダーを使うルールを追加します。後の演習で cloud agent に割り当てる issue にも、このルールが適用されます。

編集する前に、作業ブランチを作成します。cloud agent は issue の対象ブランチから instruction を読み込みますが、変更を整理して commit するためにブランチを使います。

1. codespace のターミナルで、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

前の説明のとおり、`.github/copilot-instructions.md` は Copilot にプロジェクト レベルの情報を提供します。repository のコーディング標準を記載して、コード提案の質を高めます。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. **Code formatting requirements** セクションを探します。27 行目付近にあります。プロジェクトのコーディング標準が記載されていますが、コード内ドキュメントのルールはまだありません。そのため、生成された helper に doc comment がありませんでした。
3. 既存の標準のすぐ下に次の Markdown 行を追加し、ファイル コメント ヘッダーと TSDoc doc comment を Copilot に追加させます。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで見たように、instruction file はグローバルなガイダンスを記載する repository レベル (`.github/copilot-instructions.md`) にも、特定の言語、ファイル種別、タスク向けの `*.instructions.md` にも作成できます。今回追加した doc comment のルールなど、プロジェクト全体の標準には repository レベルの file が適しています。

## instruction の更新を commit、push してマージする

cloud agent は、issue の対象ブランチから instruction file を読み込みます。次の演習で issue を Copilot に割り当てると、`main` からブランチが作成されます。cloud agent が instruction の変更を読み取れるよう、`main` にマージします。

1. 変更を stage して commit します。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチを push します。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` への pull request を作成し、マージします。次の演習で issue を割り当てると、cloud agent がこれらの instruction を使います。

> [!TIP]
> このワークショップでは `main` に直接作業してもかまいません。その場合はブランチを作成せず、`main` に直接 commit できます。ブランチを使う手順は、実際のプロジェクトに近い流れにするためのものです。

## まとめと次のステップ

このプロジェクトの instruction file から Copilot がコンテキストを取得する方法を確認し、`.github/copilot-instructions.md` に repository 全体で使う標準を追加しました。残りの harness で cloud agent が作成する pull request をレビューすると、この標準が適用されていることを確認できます。

次は、[最初の issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot の custom instruction file][instruction-files]
- [custom instruction 作成のベスト プラクティス][instructions-best-practices]
- [Copilot 向け custom instruction を改善する 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
