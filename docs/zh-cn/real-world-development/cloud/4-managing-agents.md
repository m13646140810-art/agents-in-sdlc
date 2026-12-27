---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前两节练习中，你让 Copilot 云智能体处理了三项任务，重点是改善用户体验和添加功能。虽然云智能体能够异步自主工作，但监控这些任务仍然很重要。

你可以使用多种工具管理分配给云智能体的任务，例如 GitHub.com 上的[智能体页面][agents-page]。在这个控制中心，可以查看所有具有未关闭拉取请求 (PR) 的智能体任务、了解它们执行的操作，也可以引导仍在进行中的会话。

在本课程中，你将：

- 探索智能体页面并监控云智能体任务。
- 引导正在运行的会话，要求添加其他功能。

## 场景

将高对比度模式任务分配给智能体后，团队意识到也可以同时添加浅色模式。既然网站样式和切换功能都在更新，加入浅色模式也很合理。你将引导智能体同时添加浅色模式和高对比度模式。

## 查看 Copilot 云智能体任务

查看当前分配给 Copilot 云智能体的任务状态。

1. 访问 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务列表。应能看到已分配给 Copilot 的任务，例如：
    - 更新代码文档。
    - 生成用于修改游戏的 API。
    - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作，例如：
    - 从存储库检出代码。
    - 创建 Copilot 工作环境。
    - 设置 MCP 服务器。
    - 执行完成任务所需的各种操作。

> [!NOTE]
> 根据 Copilot 当前工作状态及其采用的方法，列出的具体步骤会有所不同。

4. 同时查看右侧显示的 PR 面板，在这里可以查看 PR 和更改的文件，以便进一步监控。

## 引导云智能体

现在已了解当前任务，接下来要求 Copilot 在处理高对比度模式时也加入浅色模式切换。

1. 选择与高对比度模式任务对应的会话。具体标题会因 Copilot 使用的名称和工作状态而异。

    ![Mission Control 中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到它完成环境设置并开始工作。出现类似以下消息时，表示它已开始处理任务。
3. 在 **Steer active session while Copilot is working** 对话框中，添加以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Copilot 智能体页面截图，突出显示“Steer active session while Copilot is working”对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 留意 Copilot 如何确认提示，并将其纳入工作流程。

## 让 Copilot 继续工作

和之前一样，Copilot 会继续处理更新后的任务！它会在完成收到消息时正在执行的步骤后，将新请求纳入工作流程。

这也需要几分钟，正好可以暂停一下，回顾目前学习和探索的内容。

## 总结和后续步骤

本课程介绍了 Copilot 智能体页面，这是监控和引导 GitHub Copilot 云智能体任务的中心位置。在这个控制中心中，可以跟踪所有活动和已完成任务、审查正在执行的工作，还可以重定向进行中的任务以调整范围或提供更多指引。

本课程探索了以下概念：

- 使用 Mission Control 和智能体页面监控云智能体任务。
- 重定向正在运行的会话以请求添加功能。

Copilot 正在完成功能实现，接下来可以[迭代审查 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
