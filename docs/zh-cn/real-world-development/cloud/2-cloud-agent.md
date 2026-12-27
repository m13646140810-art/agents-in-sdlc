---
title: "练习 2 - GitHub Copilot 云智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义指令][previous-lesson] |
|:--|

几乎所有组织都面临技术债务，例如未解决的安全问题、需要更新的旧代码，或长期积压而无暇实现的功能请求。GitHub Copilot 云智能体能够自主更新代码和添加功能。完成后，它会生成一个草稿 PR，供开发人员审查，从而将繁琐任务委派出去，加快开发流程，让开发人员专注于更重要的工作。

在本课程中，你将使用 Copilot 云智能体：

- 自定义代码生成环境。
- 确保操作安全。
- 了解清晰定义任务范围的重要性。
- 将议题分配给 Copilot。

## 场景

Tailspin Toys 希望解决一些技术债务。最初承包网站开发的团队留下的文档状况不佳——实际上完全缺少文档。第一步是为应用程序中所有导出的函数添加 TSDoc 文档注释。

此外，设计团队已准备好改善游戏发现体验。他们希望在每款游戏的详情页中显示相关游戏（即同一类别中的其他游戏），让访客可以继续浏览。目前不需要完善的实现，只需要能用于验收测试用户体验的版本。这项工作目前是一个阻塞项，但眼下还有其他优先级更高的议题。

这两项工作都容易被延后，很适合分配给 Copilot 云智能体。云智能体可以异步处理它们，让开发人员先做其他工作，然后再回来审查并确认结果。

## 介绍 GitHub Copilot 云智能体

[GitHub Copilot 云智能体](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) 可以像人类开发者一样在后台执行任务。可以通过多种方式分配工作，例如[将 GitHub 议题分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配后，Copilot 会创建草稿拉取请求跟踪进度、设置环境并开始处理任务。会话执行期间或完成后，都可以查看 Copilot 的工作。它准备好让你审查解决方案时，会在拉取请求中提及你。

## 明确任务范围的重要性

GitHub Copilot 并非魔法，仍然需要思考。即便看似简单的操作，深入分析后也会发现复杂之处，因此请注意[为 Copilot 云智能体合理限定任务范围][cloud-agent-best-practices]。应将它视为 AI 结对程序员：分阶段工作、学习、试验并不断调整。引入生成式 AI 并不会改变软件开发的基本原则。

## 本存储库中的自定义指令

前面的练习介绍了自定义指令及其对 Copilot 的引导作用。如果已经完成过自定义指令练习，就已经见过 `.github/copilot-instructions.md` 的效果；如果尚未学习，现在可以快速查看。将工作分配给 Copilot 云智能体之前，先只读浏览存储库中的指令文件，以便稍后观察它们的影响。

在存储库的 GitHub 网页界面中，或在已运行的 codespace 中打开以下文件：

- `.github/copilot-instructions.md`：检查 **Code standards** 部分，尤其是 TypeScript 约定和 TSDoc 文档注释要求。
- `.github/instructions/unit-tests.instructions.md`：留意 `applyTo` frontmatter，它将指令限定到 `**/*.test.ts` 文件。

下一节中将 `Code lacks documentation` 议题分配给云智能体时，留意生成的 PR 中是否包含 TSDoc 文档注释、TypeScript 约定和注释头。这些要求来自上述指令文件。稍后的 PR 审查练习中还会再次关注。

## 设置 Copilot 云智能体的开发环境

编写代码通常需要特定的开发环境和设置脚本，确保所有内容都处于正确状态。不论由谁完成开发都是如此。将任务分配给 Copilot 时也需要类似的设置。

云智能体使用 [GitHub Actions][github-actions] 环境处理工作。可以创建[专用设置工作流][setup-workflow] `.github/workflows/copilot-setup-steps.yml`，在智能体开始工作前运行，以便安装所需的开发工具和依赖项。项目已预先配置好这些内容，以便顺利完成实验。它会为单个 Astro 应用提供 Node.js、项目依赖项、端到端测试所需的浏览器二进制文件，以及已迁移并填充种子数据的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 允许你从存储库的“Actions”选项卡测试这些设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 将权限设置为这些步骤所需的最低限度。Copilot 会获得自己的令牌来执行操作。
    permissions:
      # 如果希望在设置步骤中克隆存储库（例如用于安装依赖项），则需要 `contents: read` 权限。如果未在设置步骤中克隆，Copilot 会在步骤完成后自动克隆。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端/应用设置 - Node.js（整个应用现在基于 Astro + Drizzle/libSQL）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # 迁移本地 SQLite 数据库并填充种子数据，确保构建和测试有可用数据。
      - name: Set up the database
        run: npm run db:setup
```

该文件看起来像普通 GitHub 工作流，但有几个关键点：

- 其中包含一个名为 `copilot-setup-steps` 的作业，会在 Copilot 开始处理拉取请求之前通过 GitHub Actions 运行。
- 注意 `workflow_dispatch` 触发器，它允许你在存储库的 **Actions** 选项卡中手动运行工作流。这样可以先确认工作流能成功运行，不必等待 Copilot 触发。

## 添加文档

大家都知道文档的重要性，但大多数项目都存在信息过时或完全缺少文档的情况。这类技术债务经常得不到处理，会降低工作效率，也让维护代码库或引入新开发者更困难。Copilot 擅长创建文档，因此很适合将此议题分配给 Copilot 云智能体。它会在后台生成所需文档。稍后的练习中会回来审查结果。

1. 在新的浏览器标签页中访问 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新议题对话框。
4. 选择 **Blank issue** 创建新议题。
5. 将 **Title** 设置为 `Code lacks documentation`。
6. 将 **Description** 设置为：

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot** 打开分配对话框。

  ![将 Copilot 分配给议题](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。
10. 选择 **Pull Requests** 选项卡。
11. 打开刚生成的拉取请求 (PR)，标题类似 `[WIP]: Code lacks documentation`。如果列表中尚未出现新 PR，请稍等片刻并刷新浏览器。
12. 几分钟后，Copilot 应会创建待办事项列表。

> [!NOTE]
> Copilot 生成待办事项可能需要几分钟，因为它需要创建环境（运行前面介绍的工作流）、分析项目并确定最佳处理方式。

13. 检查列表和即将执行的任务。
14. 在拉取请求时间线中向下滚动，应能看到 Copilot 已开始处理议题的更新。
15. 选择 **View session** 按钮。

  ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 可能需要刷新页面才能看到更新后的指示器。

16. 查看实时会话，了解 Copilot 如何解决问题，包括探索代码和了解状态、暂停思考并确定合适方案，以及创建代码。

这项工作可能需要几分钟。Copilot 云智能体的主要优势之一是可以异步执行任务，让我们有空处理其他工作。现在利用这一点，再分配一个任务给云智能体，然后将注意力转向为应用添加功能。

## 在游戏详情页添加相关游戏

如前所述，Copilot 云智能体的一大优势是可以拆分工作，让你专注于一项任务，而智能体处理另一项任务。为设计团队添加相关游戏区块可能不需要很久，但这些时间仍可以用来处理其他工作。现在将该任务分配给 Copilot 云智能体。

1. 返回 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新议题对话框。
4. 选择 **Blank issue** 使用空白模板。
5. 将 **Title** 设置为 `Show related games on the game details page`。
6. 将 **Description** 设置为：

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot** 打开分配对话框。

  ![将 Copilot 分配给议题](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

稍后，议题的第一条评论中会出现 👀 表情，表示 Copilot 正在处理任务。

![Copilot 使用 eyes 表情表示正在处理议题](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 正在处理第二项任务！云智能体的工作方式类似软件工程师 (SWE)，因此无需主动监控，等工作完成后再审查即可。现在转而了解如何创建和使用自定义智能体。

## 总结和后续步骤

本课程介绍了 [GitHub Copilot 云智能体][copilot-agents]。你可以将议题分配给 Copilot，让它异步处理技术债务、创建新功能，或将代码迁移到其他框架。

本课程探索了以下概念：

- 自定义代码生成环境。
- 确保操作安全。
- 明确限定任务范围的重要性。
- 将议题分配给 Copilot。

云智能体在后台工作时，可以转向[创建并使用自定义智能体][next-lesson]。[Copilot 云智能体还支持 MCP 服务器][cloud-agent-mcp]，并可使用前面模块中介绍过的自定义指令。

## 资源

- [关于 Copilot 云智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义智能体 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
