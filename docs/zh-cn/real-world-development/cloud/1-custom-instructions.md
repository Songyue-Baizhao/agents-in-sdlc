---
title: "练习 1 - 自定义说明（云智能体）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：Copilot 云智能体 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，或 Copilot 需要了解背景信息，就要确保它能获取这些上下文。[说明文件][instruction-files]可以提供指导，让 Copilot 不仅了解要完成什么，也了解应如何完成。

本练习将介绍如何：

- 通过存储库自定义说明和按路径限定的说明文件，向 Copilot 提供项目上下文、编码指南和文档规范。
- 向 `.github/copilot-instructions.md` 添加新的存储库级规范。

> [!NOTE]
> 与 VS Code 和 CLI 工作环境不同，本练习不会比较更新前后的提示。Copilot 云智能体会在 GitHub 上异步处理议题，因此难以实时并排展示效果。稍后的练习中，你可以在审查云智能体创建的拉取请求时看到这些说明的影响。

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
> Copilot 还支持其他规范的说明文件，包括 AGENTS.md 和 CLAUDE.md。

### 管理说明文件的最佳实践

本实验项目中的示例展示了实用的方法。概括来说：

- 将 `copilot-instructions.md` 作为项目级指导，说明项目内容、结构和全局编码规范。
- 使用 `*.instructions.md` 针对文件类型（例如单元测试、Astro 组件和数据层）或特定任务提供指导。
- 使用自然语言，保持说明清楚，并提供正反示例。

说明文件没有唯一正确的写法，与使用 AI 一样，需要通过尝试找到适合项目的方式。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应准备一组完善的说明文件。查看本项目时，你会发现针对 [UI 更新][ui-instructions]和 [Astro][astro-instructions]等任务的说明。
>
> Copilot 也可以帮助生成说明文件。不同界面提供的方式不同，例如 VS Code 中的 **Configure Chat → Generate Agent Instructions**，或 Copilot CLI 中的 `/init`。对应课程会在相关处说明。
>
> 需要模板或起点？可以查看 [awesome-copilot][awesome-copilot]，其中包含说明文件、自定义智能体和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 查看项目中的自定义说明文件

花些时间查看本存储库中已有的说明文件。核心说明文件为 `copilot-instructions.md`，另有多个适用于不同任务的 `*.instructions.md` 文件。可以在编辑器或 GitHub 网页界面中打开它们。

1. 打开 `.github/copilot-instructions.md`。
2. 查看项目简介以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。注意 **Code standards** 中的 **GitHub Actions Workflows** 子部分。这些内容适用于你与 Copilot 的所有交互。
3. 打开 `.github/instructions` 文件夹并浏览其中的文件，包括针对 Astro、Drizzle 数据层、测试等内容的说明。
4. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo` 字段，它指定说明适用的文件 glob；例如，符合 `**/*.test.ts` 的 TypeScript 测试文件会匹配。
5. 查看针对本项目单元测试的说明。
6. 最后，打开 `.github/instructions/drizzle.instructions.md` 并查看底部的链接。这些链接指向其他说明文件（例如 `unit-tests.instructions.md`）和项目现有文件。路径相对于说明文件所在目录，而不是存储库根目录。

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分介绍了项目编码规范，但尚未要求为代码添加文档。接下来会添加 TSDoc 注释和文件注释头规范。

## 添加存储库级规范

接下来要编辑的是本练习中的唯一一处：添加项目级规则，要求代码使用 TSDoc 文档注释和文件级注释头。稍后的练习中，云智能体处理分配给它的议题时也会遵循此规范。

先创建工作分支（云智能体会从议题目标分支读取说明，但仍建议干净地提交更改）：

1. 在 Codespace 终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

如前所述，`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。现在添加编码规范，以改善代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分，约在第 27 行。它描述了项目编码规范，但尚未包含代码文档要求，这也解释了为什么生成的 helper 没有文档注释。
3. 在现有规范下方添加以下 Markdown 内容，要求添加文件注释头和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 说明文件可以创建在存储库级文件 `.github/copilot-instructions.md` 中，为所有请求提供全局指导；也可以创建为 `*.instructions.md`，为特定语言、文件类型或任务提供指导。刚添加的文档注释规则属于项目级规范，因此适合放在存储库级文件中。

## 提交、推送并合并说明更新

云智能体会读取议题目标分支中的说明。下一练习中将从 `main` 分支创建智能体分支，因此说明更新需要先合并到 `main`。

1. 暂存并提交更改：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud` 合并到 `main` 的拉取请求，并合并该 PR。这样，下一练习中分配议题时，云智能体就会读取这些说明。

> [!TIP]
> 如果希望在本研讨会中直接使用 `main`，可以跳过分支步骤，直接提交到 `main`。此处创建分支是为了模拟真实项目的工作方式。

## 总结与后续步骤

你探索了 Copilot 如何读取本项目的说明文件，并向 `.github/copilot-instructions.md` 添加了新的存储库级规范。稍后的练习中，你会看到云智能体生成的拉取请求如何遵循此规范。

接下来，将[第一个议题分配给 Copilot 云智能体][next-lesson]。

## 资源

- [GitHub Copilot 说明文件][instruction-files]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义说明的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot：说明文件及其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
