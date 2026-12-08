---
slug: zh-cn/real-world-development/cloud
title: "GitHub Copilot 云端代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[GitHub Copilot 云端代理](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)可在云端异步运行。你在 GitHub 上分配工作后，云端代理会在后台接手任务，探索存储库、进行更改并创建拉取请求，而你可以继续处理其他事情。

在这组练习中，你将添加云端代理要遵循的自定义说明，然后分配一个 GitHub issue，让它实现相应工作。你还将审阅并使用自定义代理来引导它的工作方式，通过代理仪表板监控并引导会话，最后审阅它创建的拉取请求并继续迭代。

## 练习

| 练习 | 主题 | 说明 |
|----------|-------|-------------|
| [0. 先决条件][ex0] | 设置 | 创建存储库和 codespace |
| [1. 自定义说明][ex1] | 上下文 | 添加云端代理要遵循的自定义说明 |
| [2. 云端代理][ex2] | 异步代理 | 将 issue 分配给 Copilot 云端代理 |
| [3. 自定义代理][ex3] | 专用代理 | 审阅并使用自定义代理 |
| [4. 管理代理][ex4] | 监控 | 监控并引导代理会话 |
| [5. 迭代][ex5] | 审阅 | 审阅 PR、迭代 Copilot 的工作并选择后续步骤 |

## 先决条件

参加本工作坊前，请确保具备以下条件：

- [ ] 拥有有效的 **Copilot Student、Pro、Pro+、Business 或 Enterprise** 计划的 GitHub 账户
- [ ] 已为你的账户或组织启用 Copilot 云端代理

> [!TIP]
> 没有付费计划？通过 [GitHub Education][callout-student-plan-education] 验证身份的学生可免费使用 GitHub Copilot。**Copilot Student** 计划包含本工作坊所用的代理、MCP、代码审查和 Copilot CLI 功能，因此可用它完成所有开发环境中的练习。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> Copilot 云端代理适用于 **Copilot Student、Pro、Pro+、Business 和 Enterprise**，所有计划均可使用，Copilot Free 除外。对于 Copilot Business 或 Enterprise，管理员必须为组织启用该功能。

> [!NOTE]
> 本练习路径不涉及 MCP。若想了解如何将 MCP 服务器与 Copilot 配合使用，请参阅 [CLI 练习路径](../cli/)或 [VS Code 练习路径](../vscode/)。

## 开始

**[从练习 0：先决条件开始 →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
