---
title: "课程 3 - 代理模式：Plan 和 Autopilot"
description: "使用 Plan 确认方案、使用 Autopilot 根据 issue 实现筛选功能，并在 Interactive 模式下审阅结果。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

我们刚刚为项目添加了一个小功能，但更大的更改需要更完善的流程。GitHub Copilot CLI 能够融入组织现有的工作流程，帮助我们以正确的方式构建正确的功能。接下来的几课将介绍典型的代理驱动开发流程：从 issue 着手生成新功能，确保代码有效、功能符合预期，最后成功合并到项目中。

> [!NOTE]
> 在整个功能工作流程中，你会继续使用同一对话和分支。通常会针对不同文件类型使用不同分支或 PR；本工作坊为了聚焦核心概念而简化了流程。

本课程将：

- 根据 GitHub issue 开始新的 Copilot 对话。
- 在 Plan 模式下明确需求。
- 使用 Autopilot 模式实现新功能。
- 审阅代码。
- 在转发的浏览器中手动验证功能。

继续实现此功能时，你还会更新存储库说明、自定义现有的 `quality-checks` 技能、添加 MCP 验证、创建 QA 代理并打开功能 PR。

## 场景

Tailspin Toys 的游戏目录不断增加，访客需要按类别和发行商筛选游戏。积压工作中的 issue 说明了这项功能，但在开始编码前，还需要确认是否允许同时选择多个类别等细节。你将使用 Plan 模式讨论这些决定，然后授权 Autopilot 在明确范围内实现功能。

## 背景

在开发流程中引入 AI 编码代理并不会改变基本原则。事实上，这些原则会更加重要！大多数开发人员都会遵循类似以下的流程：

1. 从已创建的 issue 开始，了解需要完成的任务。
2. 制定实现计划。
3. 编写并审阅代码。
4. 运行测试以验证代码。
5. 手动验证新功能。
6. 创建拉取请求 (PR)。
7. 代码通过审查且持续集成流程成功后，合并代码。

> [!NOTE]
> 具体流程会因团队和组织而异，但大多数流程都与上述方式类似。

遵循这种标准方法，可以确保 AI 生成的代码符合要求，并经过与手动编写代码相同的审查流程。

## 对话模式

**对话模式**决定代理拥有多大程度的自主权。按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 可在不同模式间切换：

- **Interactive**：你与代理共同工作。代理提出更改建议，并等待你输入后再继续。
- **Plan**：代理先制定计划，但不能编辑项目文件。
- **Autopilot**：代理自主工作，编写代码、运行测试并不断迭代，直到任务完成。

先使用 Plan 模式审阅计划，然后切换到 Autopilot 来实现。

## 从 issue 开始

开始筛选工作前，返回 Codespace 并确认存储库和终端已准备就绪。

1. 返回 Codespace。如果它已停止，请重新启动后再继续。
2. 确认星级评分 PR 已经合并。
3. 如果终端尚未打开，按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）。
4. 更新 `main`，然后创建筛选功能分支：

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. 启动 Copilot CLI：

   ```bash
   copilot --yolo
   ```

6. 按两次 <kbd>Tab</kbd> 打开 **Issues** 选项卡。
7. 按 <kbd>A</kbd> 显示所有 issue。
8. 使用方向键选中标题为 **Allow users to filter games by category and publisher** 的 issue。
9. 按 <kbd>C</kbd> 将 issue 添加到提示中并返回 **Session** 选项卡。

现在可以看到提示以 `#7`（或类似编号）开头。`#` 可将 GitHub 上的 issue 或拉取请求 (PR) 添加到上下文中。

## 规划筛选功能

在实现功能或执行任务前制定计划，可以先明确应该采用的方法。对于复杂任务，花些时间规划总是有帮助的。现在切换到 Plan 模式，请 Copilot 制定计划。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 切换到 Plan 模式。确认提示下方的模式指示器显示 **Plan**。
2. 在上一步添加的 issue 引用后输入以下提示：

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot 会先探索项目，再确定合适的实现方案并制定计划。

3. Copilot 可能会询问筛选功能应如何工作。根据自己的偏好回答，没有标准答案！
4. 计划完成后，按 <kbd>Control</kbd>+<kbd>E</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）展开计划。
5. 上下滚动审阅计划。
6. 如果计划中的任何内容与你的决定不符，请要求 Copilot 修改。

## 批准 Autopilot

计划已经编写并审阅完毕，现在开始实现！使用 Autopilot 让 Copilot 执行计划。

Autopilot 会让 Copilot 持续迭代问题，直到它认为任务完成。

1. 选择 **Accept plan and build on autopilot (recommended)**，或已安装版本中名称类似的选项。
2. 确认提示下方的模式指示器显示 **Autopilot**。
3. 观察 Copilot 如何按照既定计划迭代、生成代码并运行测试。

> [!NOTE]
> 批准计划后，实现可能会立即开始，因此请先审阅计划。如果 Copilot 报告缺少依赖项或端口冲突，请先解决设置问题，再将检查视为已完成。

## 审阅并验证实现

生成的代码与其他代码一样，需要在合并前审阅。现在审阅代码并运行网站，确认一切正常。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 切换到 Interactive 模式。确认模式指示器不再显示 **Plan** 或 **Autopilot**。
2. 输入 `/diff`，检查筛选功能的实现和测试。
3. 根据 issue 和规划阶段作出的决定检查结果。
4. 完成代码审阅后，按 <kbd>Esc</kbd> 退出差异视图。
5. 查看项目检查结果，并要求 Copilot 解决任何失败。

## 体验新功能

代码看起来没问题，但实际运行情况如何？像之前一样启动应用，并通过 Codespaces 转发端口在浏览器中打开网站。

1. 请 Copilot 启动应用：

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces 报告端口 `4321` 可用时，选择 **Open in Browser**。
3. 尝试按类别筛选、按发行商筛选，以及计划中约定的组合方式。
4. 确认重置筛选和无结果时的行为符合 issue 和你的决定。
5. 返回 Codespace，并请 Copilot 停止它启动的开发服务器。

## 总结和后续步骤

你使用不同的对话模式来构建和审阅功能。本课程中你：

- 根据 GitHub issue 开始新的 Copilot 对话。
- 在 Plan 模式下明确需求。
- 使用 Autopilot 模式实现新功能。
- 审阅代码。
- 在转发的浏览器中手动验证功能。

接下来深入了解代码生成方式，确保代码符合文档规范：[使用自定义说明][next-lesson]。

## 资源

- [GitHub Copilot CLI 中的 Autopilot][autopilot]
- [Copilot CLI 命令参考][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
