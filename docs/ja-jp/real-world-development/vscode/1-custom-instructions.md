---
title: "演習 1 - Custom instruction (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Agent mode →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で進める必要がある場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストを利用できるようにします。特定のコンテキストを Copilot と共有する方法はいくつかあります。その中でも重要なのが、コード生成のガイダンスを提供する [instruction file][instruction-files] です。

この演習では、次のことを行います。

- repository の custom instruction とパス単位の instruction file を通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot にどう伝わるかを確認します。
- *現在の* instruction を使って、フィルタリング用データ スライスの最初の部分 (publishers helper) を作成します。
- `.github/copilot-instructions.md` に repository 全体に適用する新しい標準を追加します。
- 同じ prompt をもう一度実行し、生成されたコードに新しい標準が適用される様子を確認します。
- instruction の更新とフィルタリング用データ スライスを `main` に commit し、次の演習で新しいガイダンスを使えるようにします。

> [!CAUTION]
> 生成されたコードは、設定した標準から外れる場合があります。Copilot は非決定的に動作します。この演習では、instruction の更新後に振る舞いが変化する*傾向*を確認します。出力を 1 文字ずつ一致させることが目的ではありません。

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

instruction file の作成に関する詳しい説明は、このワークショップの範囲外です。ただし、サンプル プロジェクトには代表的な方法が含まれています。基本的な考え方は次のとおりです。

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

## 作業ブランチを作成する

ここでは、変更を行うためのブランチを作成します。

1. 前の演習で使った codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## instruction を更新する*前に* Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に、codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を始めます。モードとモデルの選択は演習によって異なります。それぞれの手順で必要な場合に説明します。

custom instruction の効果を確認するため、まず現在の instruction file を使って prompt を送信します。そのあと instruction を更新して同じ prompt を再送信し、違いを確認します。

1. 前の演習から開いているエディター タブを閉じ、Copilot が必要なコンテキストだけを使うようにします。
2. `src/lib/publishers.ts` を開き、helper の作成場所を Copilot に伝えます。
3. Chat ビューの agent dropdown で **Agent** を選択し、Copilot がファイルを変更できるようにします。

   ![Chat ビューの agent picker](../../../_images/shared-chat-mode-selector.png)

4. 次の prompt を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot はプロジェクトを調べ、helper file とテストなどにコードを適用します。
6. 提案された helper が型付き関数であり、最初の引数として `db` client を受け取り、型付きの publisher 配列を返すことを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータ レイヤー規約によるものです。
7. 提案されたコードに TSDoc doc comment とファイル レベルのコメント ヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示がなくても doc comment を追加する場合があります。その場合も問題ありません。instruction の更新後に一貫性が向上することが重要です。

## repository 標準を追加する

前の説明のとおり、`.github/copilot-instructions.md` は Copilot にプロジェクト レベルの情報を提供します。repository のコーディング標準を文書化して、コード提案の質を高めます。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. **Code formatting requirements** セクションを探します。27 行目付近にあります。プロジェクトのコーディング標準が記載されていますが、コード内ドキュメントのルールはまだありません。そのため、生成された helper に doc comment がありませんでした。
3. 既存の標準のすぐ下に次の Markdown 行を追加し、ファイル コメント ヘッダーと TSDoc doc comment を追加するよう Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで見たように、instruction file はグローバルなガイダンスを記載する repository レベル (`.github/copilot-instructions.md`) にも、特定の言語、ファイル種別、タスク向けの `*.instructions.md` にも作成できます。今回追加した doc comment のルールなど、プロジェクト全体の標準には repository レベルの file が適しています。

## prompt を再実行して変化を確認する

1. Copilot Chat に戻り、**New Chat** を選択して会話をクリアします。
2. `src/lib/publishers.ts` を再度開き、Copilot の対象ファイルを指定します。
3. 先ほどと**同じ prompt** を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案された file の先頭に、次のようなコメント ブロックが追加されたことを確認します。

   ```typescript
   /**
    * Tailspin Toys Crowd Funding platform の publisher データ アクセス helper です。
    * database から publisher 情報を取得する関数を提供します。
    */
   ```

5. 提案された関数に、次のような TSDoc comment が含まれていることを確認します。

   ```typescript
   /**
    * すべての publisher の ID と名前の一覧を返します。
    *
    * @param db - Drizzle database client。
    * @returns publisher object の配列に解決する promise。
    */
   ```

Copilot に新しいプロジェクト標準を適用させ、次の演習で使うコードに反映できました。

## instruction とブランチを commit して push する

instruction file も repository のほかの file と同様に、source control で管理します。変更を commit して repository に push します。

1. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
2. ターミナルで次のコマンドを実行し、instruction と helper の変更が含まれていることを確認します。

   ```bash
   git status
   ```

3. instruction の更新と、helper の基盤として Copilot が変更したすべての file を stage して commit します。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status にテストなどの追加変更が表示された場合は、それらの file も追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチを repository に push します。

   ```bash
   git push -u origin custom-instructions
   ```

## pull request を作成してマージする

ブランチを push したので、pull request を作成し、バックログにあるドキュメント標準の issue に関連付けます。手動で行うこともできますが、repository に接続済みの GitHub tool を使って Copilot に依頼します。issue を見つけ、issue を解決する PR を作成して、マージしてもらいます。

> [!NOTE]
> この演習では、初めて Copilot に GitHub 上の操作を依頼します。プロジェクトの template では GitHub tool が workspace に接続済みのため、セットアップは必要ありません。Copilot が初めて tool を使うときは、VS Code で GitHub へのサインインを求められる場合があります。案内に従って許可してください。後の演習で Model Context Protocol による接続方法を学びます。

1. codespace で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、agent picker で **Agent** が選択されていることを確認します。
3. instruction file の更新に関する issue を見つけ、現在のブランチから PR を作成し、instruction の更新と新しい publishers helper の基盤の両方を説明するよう Copilot に依頼します。

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が issue を探して PR を作成します。
5. Copilot が GitHub 操作の **Allow** を求めたら、コマンドを確認して必要に応じて **Allow** を選択します。
6. PR が作成されたら、次の prompt で PR をマージし、ローカル ブランチを main に戻すよう Copilot に依頼します。

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. Copilot が GitHub 操作と shell command の **Allow** を求めたら、コマンドを確認して必要に応じて **Allow** を選択します。

GitHub Copilot の支援で pull request を作成してマージできました。

## まとめと次のステップ

このプロジェクトの instruction file から Copilot がコンテキストを取得する方法を確認し、VS Code の Copilot Chat で次のことを行いました。

- 既存の instruction でコード生成 prompt を送り、Copilot の出力を確認しました。
- `.github/copilot-instructions.md` に repository 全体の標準を追加しました。
- 同じ prompt を再実行し、新しい標準が提案されたコードに反映されることを確認しました。
- instruction の更新と helper の基盤を `main` に commit し、次の演習で使えるようにしました。

次は、Copilot がコードベース全体に新機能を追加するときに、[agent mode で instruction を使います][next-lesson]。

## リソース

- [GitHub Copilot の custom instruction file][instruction-files]
- [custom instruction 作成のベスト プラクティス][instructions-best-practices]
- [Copilot 向け custom instruction を改善する 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用 custom instruction][personal-instructions]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
