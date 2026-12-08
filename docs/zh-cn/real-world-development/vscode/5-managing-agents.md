---
title: "练习 5 - 监控和管理代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义代理][previous-lesson] |
|:--|

使用 GitHub Copilot 代理模式时，它会自主探索代码库、提出更改建议、编辑文件并运行命令。由于这些工作会在你的计算机上实时进行，VS Code 中的 Copilot Chat 会持续显示每次工具调用和文件编辑。你可以内联审阅每项差异、接受或拒绝单个更改，并通过后续提示引导对话，从而在不离开编辑器的情况下完善或扩展工作。

本练习将：

- 实时监控无障碍代理的工作。
- 审阅并接受建议的文件编辑。
- 在会话进行中引导代理，添加浅色模式切换和高对比度模式并列使用。

## 场景

[练习 4][previous-lesson]中使用的无障碍自定义代理正在实现高对比度模式。在工作进行期间，设计团队又提出一项请求：他们还希望增加浅色模式切换，供觉得默认主题过暗的用户使用。你无需从头开始新对话，可以引导现有会话继续完成这项工作。

## 监控 Copilot 的进度

Copilot Chat 视图会显示代理执行的每个步骤，包括探索的文件、运行的命令和提出的编辑。每项文件编辑都会以内联差异的形式显示，并提供 **Keep** 和 **Undo** 控件。

1. 返回练习 4 中打开的 Copilot Chat 视图。
2. 代理工作时，滚动聊天记录并查看每次工具调用。你会看到文件读取、文件编辑以及需要运行的终端命令。
3. 代理提出文件编辑时，差异会以内联方式显示：
    - 选择 **Keep** 接受更改。
    - 选择 **Undo** 撤销更改，让代理重新尝试。
4. 也可以打开聊天顶部的 **Files changed** 指示器，查看代理在本次会话中修改的完整文件列表。

> [!NOTE]
> 如果工具调用需要权限（例如运行终端命令），代理会暂停并显示 **Allow** 提示。只批准你认可的命令。

5. 等待代理完成高对比度模式。完成后应会显示总结，介绍它所做的更改。

## 引导代理添加浅色模式

高对比度模式完成后，可以继续在同一对话中添加浅色模式切换。由于继续使用同一聊天会话，代理会保留先前工作的上下文，包括已修改的组件、样式方法和本地存储模式。

1. 在 Copilot Chat 输入框中发送以下后续提示：

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. 代理会接着此前的工作，探索已做的更改并提出浅色模式相关修改。
3. 和高对比度模式一样，逐项审阅新提出的编辑，并对每项差异选择 **Keep** 或 **Undo**。
4. 如果代理的处理方向不符合预期，例如尝试以不喜欢的方式重构切换 UI，可以选择聊天输入框旁的 **Stop** 按钮停止任务，然后发送说明性的后续消息。

> [!TIP]
> 引导正在进行的会话比从头开始更快。可以使用后续提示请求调整（“简化 CSS——使用 CSS 变量，不要复制选择器”）、纠正方向（“不要添加第三个切换控件，把浅色模式整合到现有设置面板”）或扩展范围（“同时为两个切换控件添加键盘快捷键”）。

## 审阅工作集

提交工作前，快速检查代理修改的所有内容。

1. 在 VS Code 中打开 **Source Control** 视图。
2. 审阅更改文件的完整列表。应该能看到 Astro 组件、样式和相关测试的更新。
3. 打开其中几个更改文件并查看差异。确认包含自定义代理要求的无障碍模式，包括 ARIA 属性、键盘导航、语义化 HTML 和本地存储。
4. 确认满意后，从 Source Control 面板暂存并提交更改。下一课会发布这些更改。

## 总结和后续步骤

你使用 Copilot Chat 代理模式监控并引导正在进行的会话：逐项审阅文件编辑、接受或拒绝更改，并通过后续提示扩展工作，同时保留现有上下文。

本课程中，你了解了以下内容：

- 实时监控代理的工作。
- 接受或拒绝单个文件编辑。
- 通过后续提示引导正在进行的会话。

下一课中，你会将无障碍功能作为拉取请求发布，并审阅此实验中本地自定义代理生成的更改。

## 资源

- [VS Code 中的 Copilot Chat][copilot-chat-vscode]
- [使用代理模式][agent-mode]

---

| [← 上一课：自定义代理][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
