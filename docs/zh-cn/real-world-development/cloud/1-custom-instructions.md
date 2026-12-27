---
title: "练习 1 - 自定义指令（云智能体）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：Copilot 云智能体 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要按特定方式完成，或者 Copilot 应了解一些背景信息，就应确保它能获取这些上下文。[指令文件][instruction-files]可以提供相关指引，帮助 Copilot 理解你希望它做什么以及应如何完成。

在本练习中，你将：

- 探索项目背景、编码指南和文档标准如何通过存储库自定义指令及按路径限定的指令文件提供给 Copilot。
- 在 `.github/copilot-instructions.md` 中添加新的存储库级标准。

> [!NOTE]
> 与 VS Code 和 CLI 工作流不同，这里不会通过前后对比提示来展示影响。Copilot 云智能体会异步处理 GitHub 议题，因此很难实时并排演示差异。后续审查云智能体创建的拉取请求时，会看到指令文件产生的影响。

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

- `.github/copilot-instructions.md` 是一个指令文件，会随存储库中的**每个**请求发送给 Copilot。文件应包含与大多数 Copilot 聊天或 CLI 请求相关的项目级信息，例如所用技术栈、项目概况、最佳实践和全局指引。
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

## 添加新的存储库标准

接下来只需进行一项编辑：添加一条项目级规则，要求在代码中使用 TSDoc 文档注释和文件级注释头。后续练习中，云智能体处理议题时会使用这条规则。

编辑前，先创建一个分支（云智能体会读取议题目标分支中的指令，但此处仍会将更改单独提交）：

1. 在 codespace 终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

如前所述，`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。现在将存储库编码标准写清楚，以改进代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分（大约在第 27 行）。注意其中记录了项目编码标准，但还没有代码文档规则，这就是生成的帮助函数缺少文档注释的原因。
3. 在现有标准下方添加以下 Markdown 内容，要求 Copilot 添加文件注释头和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 如上一课所述，指令文件可以放在存储库级别的 `.github/copilot-instructions.md` 中，以提供全局指引；也可以使用 `*.instructions.md` 文件针对特定语言、文件类型或任务提供指引。项目级标准（例如文档注释规则）适合放在存储库级文件中。

## 提交、推送并合并指令更新

云智能体会从议题目标分支读取指令。下一练习中将把议题分配给 Copilot，因此指令更改必须先合并到 `main`，云智能体才能使用。

1. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud` 到 `main` 的拉取请求并合并。下一练习中，云智能体处理议题时就会读取这些指令。

> [!TIP]
> 如果更希望在本研讨会中直接使用 `main`，可以跳过分支步骤并直接提交到 `main`。创建分支是为了让工作坊更贴近真实项目的处理方式。

## 总结和后续步骤

你已了解 Copilot 如何从本项目的指令文件中获取上下文，并在 `.github/copilot-instructions.md` 中添加了新的存储库级标准。接下来的练习中，可以在云智能体生成的拉取请求中看到该标准的作用。

接下来，将[第一个议题分配给 Copilot 云智能体][next-lesson]。

## 资源

- [GitHub Copilot 自定义指令文件][instruction-files]
- [创建有效自定义指令的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot — 指令文件和其他资源合集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
