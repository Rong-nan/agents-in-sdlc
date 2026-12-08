---
title: "练习 4 - 监控和管理代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前面的几项练习中，你让 Copilot 云端代理处理了三项任务，目标都是改善用户体验并添加功能。云端代理虽然会异步自主工作，但监控这些任务仍然很重要。

可以使用多种工具管理分配给云端代理的任务，包括 GitHub.com 上的[代理页面][agents-page]。在这个任务控制中心，可以查看所有包含未关闭拉取请求（PR）的代理任务，了解代理执行的操作，甚至可以引导正在进行的会话。

本课程将：

- 浏览代理页面，监控云端代理任务。
- 引导正在进行的会话，请求添加其他功能。

## 场景

将任务分配给代理以创建高对比度模式后，团队意识到也可以趁此机会添加浅色模式。既然已经在更新网站样式并添加切换功能，就适合同时加入这一功能。现在要引导代理的工作，让它在实现高对比度模式的同时也添加浅色模式。

## 查看 Copilot 云端代理任务

先查看分配给 Copilot 云端代理的所有任务的当前状态。

1. 打开 [Copilot 代理页面](https://github.com/copilot/agents)。
2. 查看主窗格和左侧窗格中的任务列表。这里应该能看到分配给 Copilot 的任务，包括：
    - 更新代码库文档。
    - 为修改游戏生成 API。
    - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的步骤，包括：
    - 从存储库检出代码。
    - 为 Copilot 创建工作环境。
    - 设置 MCP 服务器。
    - 执行完成分配任务所需的各种步骤。

> [!NOTE]
> 显示的具体步骤会根据 Copilot 的工作状态和采用的方案而变化。

4. 同时留意右侧出现的拉取请求（PR）窗格。可以在其中查看 PR 和更改的文件，以便进一步监控。

## 引导云端代理

现在已经了解当前正在进行的任务，接下来可以要求 Copilot 在实现高对比度模式的同时添加浅色模式。

1. 选择用于添加高对比度模式的会话。会话标题具体是什么，取决于 Copilot 使用的名称和当前工作状态。

    ![任务控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 等待几分钟，直到会话显示设置已完成并开始执行任务。看到类似下方的消息时，就说明已经开始工作。
3. 在 **Steer active session while Copilot is working** 对话框中，添加以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![代理页面中的云端代理任务截图，其中高亮显示 Steer active session while copilot is working 对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 注意 Copilot 会确认收到提示并将其加入工作流程。

## 让 Copilot 完成工作

和之前一样，Copilot 会继续处理更新后的任务！收到消息时，它可能正在执行某个步骤；完成该步骤后，就会将新请求加入工作流程。

与之前一样，这需要几分钟。此时可以暂停一下，回顾目前学到和探索的内容。

## 总结和后续步骤

本课程介绍了 Copilot 代理页面，这是监控和引导 GitHub Copilot 云端代理任务的中心位置。通过任务控制中心，可以跟踪所有正在进行和已完成的任务、审阅代理正在执行的工作，还可以重定向正在运行的任务，以调整范围或补充指导。

你了解了以下概念：

- 使用任务控制中心和代理页面监控云端代理任务。
- 重定向正在进行的会话，请求添加其他功能。

Copilot 正在完成无障碍功能，接下来可以[迭代 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 代理页面][agents-page]
- [关于自定义代理][custom-agents]

---

| [← 上一课：自定义代理][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
