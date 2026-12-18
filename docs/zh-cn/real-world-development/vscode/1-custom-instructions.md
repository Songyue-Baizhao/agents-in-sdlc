---
title: "练习 1 - 自定义说明（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：智能体模式 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，或 Copilot 需要了解背景信息，就要确保它能获取这些上下文。你可以通过多种方式向 Copilot 提供特定上下文，其中重要的一种是[说明文件][instruction-files]，它们可以指导 Copilot 如何生成代码。

本练习将介绍如何：

- 通过存储库自定义说明和按路径限定的说明文件，向 Copilot 提供项目上下文、编码指南和文档规范。
- 在现有说明下使用 Copilot 生成筛选功能的第一个数据切片（发行商 helper）。
- 向 `.github/copilot-instructions.md` 添加一项新的存储库级规范。
- 重新运行相同提示，观察生成的代码如何应用新规范。
- 将说明更新和筛选切片提交到 `main`，供下一练习使用。

> [!CAUTION]
> 生成的代码可能不完全遵循你设置的规范。Copilot 的输出具有概率性。本练习旨在观察更新说明后行为的*整体趋势*，而不是要求输出逐字一致。

## 说明文件

### 场景

Tailspin Toys 有一套开发实践指南和要求，包括：

- 数据层始终需要单元测试。
- UI 应采用暗色模式并具有现代风格。
- 代码应包含 TSDoc 文档注释。
- 每个文件开头应添加注释块，说明文件的用途。

通过说明文件，可以确保 Copilot 获取正确的信息，并按这些实践完成任务。

### 自定义说明

自定义说明可以提供上下文和偏好，帮助 Copilot 更好地理解编码风格和要求。你可以指定编码规范、库以及注释风格，也可以为整个存储库或特定文件类型创建说明。

说明文件有两种：

- `.github/copilot-instructions.md`：每次针对该存储库的请求都会发送给 Copilot 的单个说明文件。内容应是适用于大多数 Copilot Chat 或 CLI 请求的项目级信息，例如技术栈、项目简介、最佳实践和全局指导。
- `.github/instructions/*.instructions.md`：为特定任务或文件类型创建的说明文件。它们可以为 TypeScript 等语言提供指导，也可以针对创建 UI 组件或单元测试等任务提供指导。

> [!NOTE]
> 在 IDE 中，说明文件只用于 Copilot Chat 代码生成，不用于代码补全或下一步编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot 云智能体在生成代码时，都会使用存储库级说明文件以及含 `applyTo` frontmatter 的 `*.instructions.md` 文件。
>
> 此外，Copilot 还支持其他规范的说明文件，包括 AGENTS.md 和 CLAUDE.md。

### 管理说明文件的最佳实践

本实验项目中的示例展示了实用的方法。概括来说：

- 将 `copilot-instructions.md` 作为项目级指导，说明项目内容、结构和全局编码规范。
- 使用 `*.instructions.md` 针对文件类型（例如单元测试、Astro 组件和数据层）或特定任务提供指导。
- 使用自然语言，保持说明清楚，并提供正反示例。

说明文件没有唯一正确的写法，与使用 AI 一样，需要通过尝试找到适合项目的方式。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应准备一组完善的说明文件。查看本项目时，你会发现针对 [UI 更新][ui-instructions]、[Astro][astro-instructions]等任务的说明。
>
> Copilot 也可以帮助生成说明文件。不同界面提供的方式不同，例如 VS Code 中的 **Configure Chat → Generate Agent Instructions**，或 Copilot CLI 中的 `/init`。对应课程会在相关处说明。
>
> 需要模板或起点？可以查看 [awesome-copilot][awesome-copilot]，其中包含说明文件、自定义智能体和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 查看项目中的自定义说明文件

此存储库已有一个核心 `copilot-instructions.md` 文件，以及多个适用于不同任务的 `*.instructions.md` 文件。使用编辑器或 GitHub 网页界面打开这些文件。

1. 打开 `.github/copilot-instructions.md`。
2. 查看项目简介以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。注意 **Code standards** 中的 **GitHub Actions Workflows** 子部分。这些内容适用于你与 Copilot 的所有交互。
3. 打开 `.github/instructions` 文件夹并浏览其中的文件，包括针对 Astro、Drizzle 数据层、测试等内容的说明。
4. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo` 字段，它使用相对于存储库根目录的 glob 来匹配文件；例如，符合 `**/*.test.ts` 的 TypeScript 测试文件会匹配。
5. 查看针对本项目单元测试的说明。
6. 最后，打开 `.github/instructions/drizzle.instructions.md` 并查看底部的链接。这些链接指向其他说明文件（例如 `unit-tests.instructions.md`）和项目现有文件。路径相对于说明文件所在目录，而不是存储库根目录。

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分介绍了项目编码规范，但尚未要求为代码添加文档。接下来会添加 TSDoc 注释和文件注释头规范。

## 创建更改分支

遵循最佳实践，为更改创建分支。

1. 从上一练习返回 Codespace。
2. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux），在 Codespace 中打开新终端。
3. 创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions
   ```

## 更新说明前使用 Copilot Chat

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，返回 Codespace，打开 Copilot Chat 面板并选择 **New Chat**，开始全新对话。模式和模型会因练习而异；每一步会在需要时说明。

先在当前说明下发送提示，然后更新说明并再次发送相同提示，以观察自定义说明的影响。

1. 关闭之前练习中打开的编辑器标签页，让 Copilot 只获取需要的上下文。
2. 打开 `src/lib/publishers.ts`，让 Copilot 知道 helper 应放在哪个文件。
3. 在 Chat 视图的智能体下拉菜单中选择 **Agent**，让 Copilot 应用文件更改。

   ![Chat 视图中显示智能体选择器的截图。](../../../_images/shared-chat-mode-selector.png)

4. 发送以下提示：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot 会探索项目并应用代码更新，通常会同时修改 helper 文件及其测试。
6. 注意生成的 helper 是一个类型化函数：它将 `db` 客户端作为第一个参数，并返回类型化的发行商数组。这来自 `.github/instructions/drizzle.instructions.md` 中适用于 `src/lib/*.ts` 的数据层规范。
7. 注意生成的代码**缺少** TSDoc 文档注释和文件级注释头。

> [!CAUTION]
> Copilot 具有概率性，因此它也有可能在没有明确说明的情况下添加文档注释。即使如此也没有关系；更新说明后行为更一致才是本练习的重点。

## 添加新的存储库规范

`.github/copilot-instructions.md` 用于提供项目级信息。现在添加一条编码规范，改善 Copilot 的代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分，约在第 27 行。它描述了项目编码规范，但尚未要求添加代码文档，这也解释了为什么生成的 helper 没有文档注释。
3. 在现有规范下方添加以下 Markdown 内容，要求 Copilot 添加文件注释头和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 如上一课所示，可以在存储库级文件 `.github/copilot-instructions.md` 中添加全局指导，也可以使用 `*.instructions.md` 为特定语言、文件类型或任务提供指导。刚添加的文档注释规范是项目级标准，因此存储库级文件是合适的位置。

## 重新发送提示并观察变化

1. 返回 Copilot Chat 并选择 **New Chat**，清除对话上下文。
2. 再次打开 `src/lib/publishers.ts`，让 Copilot 聚焦到正确文件。
3. 发送与之前相同的提示：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 查看建议的文件是否包含类似以下内容的注释块：

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 查看建议的函数是否包含类似以下内容的 TSDoc 注释：

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

你刚刚引导 Copilot 遵循新的项目规范，并将它应用到下一练习要使用的实际代码中。

## 提交说明并推送分支

说明文件与存储库中的其他文件一样，都应通过源代码管理进行维护。现在提交并推送分支。

1. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux），打开新终端。
2. 在终端中运行以下命令，确认说明更新和 helper 更改都已存在：

   ```bash
   git status
   ```

3. 暂存并提交说明更新及 Copilot 为 helper 基础实现所更改的每个文件：

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # If git status shows additional supporting updates (for example tests), add those files too.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. 将分支推送到存储库：

   ```bash
   git push -u origin custom-instructions
   ```

## 创建并合并拉取请求

分支推送后，创建拉取请求并关联待办事项中的文档规范议题。也可以让 Copilot 查找议题、创建用于关闭该议题的 PR，然后合并它。

> [!NOTE]
> 这是第一次让 Copilot 代表你在 GitHub 上操作。项目模板已连接 GitHub 工具，因此无需额外设置。Copilot 首次使用工具时，VS Code 可能会提示你登录 GitHub。按提示授权即可。后续练习会介绍此连接的工作方式（Model Context Protocol）。

1. 在 Codespace 中打开 Copilot Chat。
2. 按 <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）打开 Copilot Chat 视图，并确保智能体选择器中已选中 **Agent**。
3. 让 Copilot 查找与更新说明文件有关的议题，并从当前分支创建 PR，说明其中包含说明更新和新的 publishers helper 基础实现：

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot 开始查找议题并创建 PR 后，按提示审查命令，并酌情选择 **Allow**，允许其代表你执行 GitHub 操作。
5. PR 创建后，要求 Copilot 合并 PR 并让本地分支返回 main：

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

6. 按提示审查并允许 Copilot 执行 GitHub 操作和 shell 命令。

现在，你已借助 GitHub Copilot 创建并合并了拉取请求！

## 总结与后续步骤

你了解了 Copilot 如何读取说明文件，并使用 Copilot Chat 在 VS Code 中：

- 发送代码生成提示，并观察现有说明下 Copilot 生成的内容。
- 向 `.github/copilot-instructions.md` 添加新的存储库级规范。
- 再次发送相同提示，观察建议的代码如何应用新规范。
- 将说明更新和 helper 基础实现提交到 `main`，供下一练习使用。

接下来，在[智能体模式][next-lesson]中运用这些说明，让 Copilot 跨代码库添加新功能。

## 资源

- [GitHub Copilot 自定义说明文件][instruction-files]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义说明的 5 个技巧][copilot-instructions-five-tips]
- [GitHub Copilot 个人自定义说明][personal-instructions]
- [Awesome Copilot：说明文件及其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://github.com/github/awesome-copilot
