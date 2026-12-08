---
title: "课程 9 - GitHub Copilot CLI 中的斜杠命令"
description: "探索管理上下文、选择模型、共享会话和可选云端委派的斜杠命令。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

与其他优秀的 CLI 工具一样，GitHub Copilot CLI 提供了许多斜杠命令。这些命令可以访问高级功能、查看后台信息并配置其他选项。你已经使用过 `/diff`、`/mcp`、`/skills`、`/agent` 和 `/pr` 等命令。现在来探索其他一些实用命令。

本课程将：

- 使用 `/context` 和 `/compact` 查看 Copilot 如何管理对话上下文。
- 使用 `/model` 探索可用模型。
- 了解如何使用 `/share` 导出或共享会话。
- 探索并行工作、工作树和委派给云端代理等可选命令。

## 场景

核心 CLI 工作流程已经完成。现在来了解一些额外功能，包括管理上下文、切换模型、共享会话，以及可选地将工作委派给 [Copilot 云端代理][about-cloud-agent]。

## 了解 Copilot CLI 上下文

处理大型或复杂任务时，可能会接近模型的最大上下文窗口。Copilot CLI 会在需要时自动压缩对话；你也可以使用斜杠命令检查或压缩上下文。

1. 返回 Codespace，如果 Copilot CLI 尚未打开，则从存储库根目录启动它。
2. 输入：

   ```plaintext
   /context
   ```

3. 查看模型、当前 token 用量，以及上下文在系统说明、工具、消息和可用空间之间的分布。
4. 压缩对话：

   ```plaintext
   /compact
   ```

5. 再次输入 `/context` 并比较结果。如果当前对话已经很短，变化可能并不明显。

> [!NOTE]
> 当上下文窗口逐渐占满时，Copilot CLI 会自动压缩上下文。如果想自行决定压缩时间，可以使用 `/compact`。切换到无关任务并希望使用全新对话时，可以使用 `/clear` 或 `/new`。

## 选择模型

不同模型各有优势，不同开发人员也有自己的偏好。Copilot CLI 可以列出模型并选择要使用的模型。

1. 输入：

   ```plaintext
   /model
   ```

2. 浏览可用模型及其用量信息。
3. 保留当前模型、选择其他模型，或按 <kbd>Esc</kbd> 关闭列表。

## 共享会话

团队成员之间共享经验有助于提升大家使用 AI 工具的能力。`/share` 命令可以将会话导出为 Markdown 或 HTML 文件、创建共享链接，或发布为 GitHub gist。

1. 输入 `/help`，查看当前安装版本中 `/share` 命令的选项。
2. 如果要共享此会话，请选择合适的目标，例如使用 `/share file` 导出为本地 Markdown 文件。
3. 将导出的内容发送给其他人或发布之前，先审阅内容。会话导出可能包含提示、响应和项目详情。

发布链接或 gist 是可选操作。不要发布团队不打算公开的存储库内容或对话内容。

## 可选：扩展并行工作或委派任务

核心工作坊已经完成。Copilot CLI 还为大型任务提供以下命令：

- `/fleet` 可以将独立子任务交给多个子代理并行处理。
- `/worktree` 可以为另一项任务创建隔离的 Git 工作树。
- `/delegate` 可以将任务发送给 Copilot 云端代理，让它异步工作并可能创建拉取请求。

这些命令是可选的，因为它们可能创建额外的工作树或远程工作。尝试之前，先开始一个范围明确的新任务，并通过常规工作流程审阅结果。如果想深入了解异步代理工作方式，请继续学习[云端代理工作坊][cloud-workshop]。

## 总结和后续步骤

Copilot CLI 中的斜杠命令可以帮助配置工具、共享会话并了解后台运行情况。本课程中你：

- 使用 `/context` 和 `/compact` 查看 Copilot 如何管理对话上下文。
- 使用 `/model` 探索可用模型。
- 了解如何使用 `/share` 导出或共享会话。
- 探索了并行工作、工作树和委派给云端代理等可选命令。

Copilot CLI 还有更多斜杠命令可供探索！最后一课将[回顾所学内容][next-lesson]，并介绍后续学习方式。

## 资源

- [Copilot CLI 命令参考][cli-reference]
- [Copilot CLI 中的上下文管理][context-management]
- [关于 Copilot 云端代理][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
