---
title: "练习 1 - 自定义指令（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：智能体模式 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要按特定方式完成，或者 Copilot 应了解一些背景信息，就应确保它能获取相关上下文。可以通过多种方式向 Copilot 提供特定上下文，其中关键方式之一是使用[指令文件][instruction-files]，为代码生成提供指引。

在本练习中，你将：

- 探索项目背景、编码指南和文档标准如何通过存储库自定义指令及按路径限定的指令文件提供给 Copilot。
- 在现有指令的约束下，生成筛选功能的第一个数据切片（发行商辅助函数）。
- 在 `.github/copilot-instructions.md` 中添加新的存储库级标准。
- 再次运行相同的提示，观察生成的代码如何遵循新标准。
- 将指令更新和筛选功能切片提交到 `main`，让 Copilot 在下一练习中使用更新后的指引。

> [!CAUTION]
> 生成的代码可能不会完全遵循你指定的标准。Copilot 的输出具有概率性。本练习旨在观察更新指令后的整体变化趋势，而不是要求输出与示例逐字一致。

## 指令文件

### 场景

和优秀的开发团队一样，Tailspin Toys 也制定了一系列开发实践准则和要求：

- 数据层必须始终具有单元测试。
- UI 应使用深色模式，并具有现代感。
- 应通过 TSDoc 文档注释为代码添加文档。
- 每个文件开头都应有一段注释，说明文件的用途。

通过指令文件，可以确保 Copilot 按照这些实践要求执行任务。

### 自定义指令

自定义指令可为 Copilot 提供上下文和偏好设置，帮助它理解代码风格和需求。借助这项功能，可以引导 Copilot 提供更相关的建议和代码片段。例如，可以指定编码约定、库，以及希望添加哪类注释。指令既可以针对整个存储库，也可以针对特定文件类型或任务。

指令文件有两种：

- `.github/copilot-instructions.md` 是一个指令文件，会随存储库中的**每个**请求发送给 Copilot。文件应包含与大多数请求相关的项目级信息。
- `.github/instructions/*.instructions.md` 文件可以针对特定任务或文件类型提供指引，例如特定编程语言、创建 UI 组件或编写单元测试。

> [!NOTE]
> 在 IDE 中，指令文件仅用于 Copilot Chat 代码生成，不用于代码补全或下一处编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot 云智能体在生成代码时都会使用存储库级指令，以及带有 `applyTo` frontmatter 的 `*.instructions.md` 文件。
>
> Copilot 还[支持其他标准的指令文件][custom-instructions-support]，包括 AGENTS.md 和 CLAUDE.md。

### 管理指令文件的最佳实践

完整讲解如何创建指令文件不在本研讨会的范围内，但示例项目展示了一种常见方法。总体而言：

- 将 `copilot-instructions.md` 中的内容限定为项目级指引，例如项目说明、结构和全局编码标准。
- 使用 `*.instructions.md` 文件为特定文件类型（单元测试、Astro 组件、数据层）或任务提供指引。
- 使用自然语言，保持指引清楚，并提供代码应如何编写（以及不应如何编写）的示例。

创建指令文件没有唯一正确的方法，正如使用 AI 也没有唯一正确的方法。可以通过实践找到适合项目的方式。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应有一组完善的指令文件。浏览本项目中的文件时，可以看到其中有多种任务的指引，例如 [UI 更新][ui-instructions]和 [Astro][astro-instructions]。
>
> Copilot 也可以帮助生成指令文件。不同界面的操作方式各不相同，例如 VS Code 中的 **Configure Chat → Generate Agent Instructions**，或 Copilot CLI 中的 `/init`。相关操作会在对应界面的课程中介绍。
>
> 需要模板或入门示例？可以浏览 [awesome-copilot][awesome-copilot]，其中包含指令文件、自定义智能体和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 探索本项目的自定义指令文件

花些时间阅读存储库自带的指令文件：其中包括一个核心 `copilot-instructions.md` 文件，以及一组用于不同任务的 `*.instructions.md` 文件。可以在编辑器或 GitHub 网页界面中打开这些文件。

1. 打开 `.github/copilot-instructions.md`。
2. 浏览文件，留意项目简介及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。注意 **Code standards** 下还有 **GitHub Actions Workflows** 指引。这些内容适用于你与 Copilot 的任何交互。
3. 打开 `.github/instructions` 文件夹并浏览其中的文件，留意 Astro 文件、Drizzle 数据层、测试等方面的指引。
4. 打开 `.github/instructions/unit-tests.instructions.md`。留意文件开头的 `applyTo` 字段，它根据相对于存储库根目录的 glob 模式限定指令适用的文件。例如，匹配 `**/*.test.ts` 的 TypeScript 测试文件会使用此指令。
5. 留意其中专门针对本项目单元测试的指令。
6. 打开 `.github/instructions/drizzle.instructions.md` 并滚动到末尾。留意指向其他指令文件（例如 `unit-tests.instructions.md`）和项目现有文件的链接。这样可以将大型指令拆分为可复用的小文件，并提供示例供 Copilot 参考。（其中的路径相对于指令文件，而非存储库根目录。）

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分记录了项目编码标准，但尚未要求代码中添加文档。接下来会添加 TSDoc 文档注释和文件级注释头的规则。

## 为更改创建分支

遵循最佳实践，为更改创建新分支。

1. 返回上一练习中使用的 codespace。
2. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）打开新终端。
3. 创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions
   ```

## 更新指令前，先使用 Copilot Chat

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下面的练习前，返回 codespace，打开 Copilot Chat 面板并选择 **New Chat**，开始全新的对话。不同练习使用的模式和模型可能不同，相关步骤会在需要时说明。

要了解自定义指令的影响，先在现有指令文件下发送提示。稍后更新指令后，再发送相同的提示进行对比。

1. 关闭之前练习中打开的编辑器选项卡，让 Copilot 只获取所需上下文。
2. 打开 `src/lib/publishers.ts`，让 Copilot 知道辅助函数应放在哪里。
3. 在 Chat 视图的智能体下拉列表中选择 **Agent**，让 Copilot 可以应用文件更改。

   ![显示 Chat 视图中智能体选择器的截图](../../../_images/shared-chat-mode-selector.png)

4. 发送以下提示：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot 会探索项目并应用代码更新，通常会同时更改辅助函数文件和测试文件。
6. 留意建议的辅助函数是一个类型化函数，以 `db` 客户端作为第一个参数，并返回类型化的发行商数组。这遵循 `.github/instructions/drizzle.instructions.md` 中适用于 `src/lib/*.ts` 的数据层约定。
7. 注意建议的代码**没有** TSDoc 文档注释和文件级注释头。

> [!CAUTION]
> 由于 Copilot 的输出具有概率性，它有可能在未收到指示时也添加文档注释。如果发生这种情况也没关系；本练习的重点仍然是观察更新指令后的一致性变化。

## 添加新的存储库标准

如前所述，`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。现在将存储库编码标准写清楚，以改进代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分（大约在第 27 行）。注意其中记录了项目编码标准，但还没有代码文档规则，这就是生成的辅助函数没有文档注释的原因。
3. 在现有标准下方添加以下 Markdown 内容，要求 Copilot 添加文件注释头和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 如上一课所述，指令文件可以放在存储库级别的 `.github/copilot-instructions.md` 中，以提供全局指引；也可以使用 `*.instructions.md` 文件针对特定语言、文件类型或任务提供指引。项目级标准（例如文档注释规则）适合放在存储库级文件中。

## 再次运行提示并观察变化

1. 返回 Copilot Chat 并选择 **New Chat** 清空缓冲区。
2. 再次选择 `src/lib/publishers.ts`，让 Copilot 聚焦于正确文件。
3. 发送与之前完全相同的提示：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 留意建议文件现在会以类似以下注释开头：

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 留意建议函数现在包含类似以下 TSDoc 注释：

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

你刚刚引导 Copilot 遵循新的项目标准，并将其应用到下一个练习会接续使用的真实代码中。

## 提交指令并推送分支

指令文件和其他资源一样，都由源代码管理。现在提交并推送分支。

1. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）打开新终端。
2. 在终端中运行以下命令，确认指令更新和辅助函数更改均已存在：

   ```bash
   git status
   ```

3. 在终端中暂存并提交指令更新及 Copilot 为辅助函数基础所做的所有更改：

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # 如果 git status 显示还有其他配套更新（例如测试），也要将那些文件加入暂存区。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. 将分支推送到存储库：

   ```bash
   git push -u origin custom-instructions
   ```

## 创建并合并拉取请求

分支已推送，现在创建拉取请求，并将它与待办事项中的文档标准议题关联起来。也可以手动完成，但这里会让 Copilot 使用已连接到项目的 GitHub 工具查找议题、创建用于关闭该议题的 PR，然后合并。

> [!NOTE]
> 这是 Copilot 首次代表你操作 GitHub。项目模板已为工作区配置 GitHub 工具，因此无需设置。Copilot 首次使用工具时，VS Code 可能会提示你登录 GitHub。按照提示完成操作。后续课程会介绍此连接如何通过 Model Context Protocol 工作。

1. 在 codespace 中打开 Copilot Chat。
2. 按 <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）打开 Copilot Chat 视图，并确认智能体选择器中选中 **Agent**。
3. 要求 Copilot 查找与更新指令文件相关的议题，并从当前分支创建 PR，说明其中包含指令更新和新的发行商辅助函数基础：

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot 会查找议题并创建 PR。
5. 当 Copilot 提示 **Allow** 它代表你执行 GitHub 操作时，检查命令并酌情选择 **Allow**。
6. PR 创建后，使用以下提示要求 Copilot 合并 PR，并让当前分支返回 main：

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. 当 Copilot 提示 **Allow** 它代表你执行 GitHub 操作和 shell 命令时，检查命令并酌情选择 **Allow**。

你已在 GitHub Copilot 的帮助下创建并合并拉取请求。

## 总结和后续步骤

你已了解 Copilot 如何从本项目的指令文件获取上下文，并在 VS Code 中使用 Copilot Chat 完成以下工作：

- 发送代码生成提示，观察 Copilot 在现有指令下的输出。
- 在 `.github/copilot-instructions.md` 中添加新的存储库级标准。
- 再次运行相同的提示，观察建议代码如何遵循新标准。
- 将指令更新和辅助函数基础提交到 `main`，供下一练习使用。

接下来，在[智能体模式][next-lesson]中应用这些指令，让 Copilot 跨代码库添加新功能。

## 资源

- [GitHub Copilot 自定义指令文件][instruction-files]
- [创建有效自定义指令的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [GitHub Copilot 个人自定义指令][personal-instructions]
- [Awesome Copilot — 指令文件和其他资源合集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
