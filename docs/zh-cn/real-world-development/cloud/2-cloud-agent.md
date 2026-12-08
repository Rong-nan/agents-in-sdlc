---
title: "练习 2 - GitHub Copilot 云端代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义说明][previous-lesson] |
|:--|

几乎所有组织都会遇到技术债问题，例如尚未解决的安全问题、需要更新的旧代码，或因缺少时间而长期积压的功能请求。GitHub Copilot 云端代理专为更新代码、添加功能等任务而设计，并能自主执行。任务完成后，它会创建草稿 PR，供开发人员审阅。这样既能将繁琐任务交给代理处理、加快开发流程，也能让开发人员专注于更重要的工作。

本练习将与 Copilot 云端代理一起了解以下内容：

- 如何自定义代码生成环境。
- 如何确保操作安全。
- 明确界定 issue 范围的重要性。
- 如何将 issue 分配给 Copilot。

## 场景

Tailspin Toys 有一些技术债需要处理。最初为网站开发的承包商没有留下完善的文档——事实上，你会发现项目完全缺少文档。团队希望首先为应用中的所有导出函数添加 TSDoc 文档注释。

此外，设计团队准备改进游戏发现体验。他们希望每个游戏详情页都显示相关游戏，也就是同一类别中的其他游戏。暂时不需要完善的实现，只需要一个可用于用户体验验收测试的版本。目前这项工作存在阻碍，但优先级低于其他 issue。

这两项任务都可能很快被推迟，因此适合分配给 Copilot 云端代理。它可以异步处理任务，让开发人员先处理其他工作，之后再回来审阅 Copilot 的成果并确认一切符合预期。

## 认识 GitHub Copilot 云端代理

[GitHub Copilot 云端代理](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)可以像开发人员一样在后台执行任务。就像与开发人员协作一样，可以通过多种方式启动任务，例如[将 GitHub issue 分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配任务后，Copilot 会创建草稿拉取请求来跟踪进度、设置工作环境并开始处理任务。无论任务正在进行还是已经完成，都可以查看 Copilot 会话。解决方案准备好供你审阅时，它会在拉取请求中提及你。

## 明确界定任务范围的重要性

GitHub Copilot 并非魔法——它无法让你跳过思考。即使是看似简单的操作，深入分析后也会发现其复杂性，因此[为 Copilot 云端代理明确界定任务范围][cloud-agent-best-practices]非常重要。应将它视为 AI 结对编程伙伴：分阶段工作、学习、试验并不断调整。加入生成式 AI 并不会改变软件开发的基本原则。

## 本存储库中的自定义说明

前面的练习介绍了自定义说明及其对 Copilot 的引导作用。如果你完成过自定义说明练习，已经了解 `.github/copilot-instructions.md` 的作用；如果还没有，也可以趁此快速查看。分配任务给 Copilot 云端代理之前，先以只读方式浏览存储库中已有的说明文件，之后就能留意这些说明如何影响结果。

在存储库的 GitHub 网页界面中打开以下文件；如果已启动 codespace，也可以在那里打开：

- `.github/copilot-instructions.md`：查看 **Code standards** 部分，尤其是 TypeScript 约定和 TSDoc 文档注释要求。
- `.github/instructions/unit-tests.instructions.md`：留意 `applyTo` frontmatter，它会将这些说明限定在 `**/*.test.ts` 文件。

下一节将 `Code lacks documentation` issue 分配给云端代理时，观察生成的拉取请求是否包含 TSDoc 文档注释、TypeScript 约定和注释头；这些要求来自上述说明文件。后续练习审阅 PR 时还会再次提到。

## 为 Copilot 云端代理设置开发环境

无论由谁编写代码，通常都需要特定环境并运行一些设置脚本，以确保环境状态良好。将任务分配给 Copilot 时也是如此；它会像软件工程师一样处理任务。

云端代理使用 [GitHub Actions][github-actions] 作为工作环境。可以创建[专用设置工作流][setup-workflow]，并将其配置在 `.github/workflows/copilot-setup-steps.yml` 中，让它在代理开始工作前运行，以便获得必需的开发工具和依赖项。为简化实验流程并提供学习机会，本实验已预先配置此工作流。它会确保 Copilot 能使用 Node.js、项目依赖项、端到端测试所需的浏览器二进制文件，以及单个 Astro 应用已经迁移并填充数据的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 允许你从存储库的 "Actions" 选项卡手动测试设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 将权限限制为 *你的步骤* 所需的最低级别。Copilot 会使用自己的令牌执行操作。
    permissions:
      # 如果要在设置步骤中克隆存储库（例如安装依赖项），需要 `contents: read` 权限。如果设置步骤不克隆存储库，步骤完成后 Copilot 会自动为你克隆。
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

      # 迁移并填充本地 SQLite 数据库，以便构建和测试时有可用数据。
      - name: Set up the database
        run: npm run db:setup
```

此文件与其他 GitHub 工作流文件类似，但有几个要点：

- 它只包含一个名为 `copilot-setup-steps` 的作业。Copilot 开始处理拉取请求前，GitHub Actions 会运行此作业。
- 注意 `workflow_dispatch` 触发器。它允许你从存储库的 **Actions** 选项卡手动运行工作流，这样可以先验证工作流是否成功，而不必等 Copilot 启动它。

## 添加文档

虽然人人都知道文档的重要性，但大多数项目中的文档要么已经过时，要么完全缺失。这类技术债经常得不到处理，会降低工作效率，也让维护代码库或帮助新开发人员加入团队变得更困难。Copilot 擅长生成文档，因此非常适合将这项工作交给 Copilot 云端代理。它会在后台生成所需文档。后续练习会回来审阅结果。

1. 在新的浏览器标签页中，打开 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新建 issue 对话框。
4. 选择 **Blank issue** 创建空白 issue。
5. 将 **Title** 设置为 `Code lacks documentation`。
6. 将 **Description** 设置为：

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. 选择 **Create** 创建 issue。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

  ![将 issue 分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。
10. 选择 **Pull Requests** 选项卡。
11. 打开刚创建的拉取请求（PR），标题应类似于 `[WIP]: Code lacks documentation`。如果列表中暂时没有新 PR，请稍等片刻并刷新浏览器窗口。
12. 几分钟后，Copilot 应该会创建一个待办事项列表。

> [!NOTE]
> Copilot 创建待办事项列表可能需要几分钟。它正在创建环境（运行前面介绍的工作流）、分析项目并确定解决问题的最佳方案。

13. 查看待办事项列表以及 Copilot 准备完成的任务。
14. 向下滚动拉取请求时间线，查看 Copilot 开始处理 issue 的更新。
15. 选择 **View session** 按钮。

  ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 可能需要刷新窗口才能看到更新后的状态指示器。

16. 浏览实时会话，了解 Copilot 如何解决问题，包括探索代码、了解当前状态、暂停思考并决定合适的方案，以及编写代码。

这可能需要几分钟。Copilot 云端代理的主要目标之一是异步执行任务，让我们能专注于其他工作。接下来就利用这一点：先再分配一项任务给 Copilot 云端代理，然后编写代码，为应用添加功能。

## 为游戏详情页添加相关游戏部分

如前所述，GitHub Copilot 云端代理的一大优势是可以拆分工作：你专注于一组任务时，它可以处理另一组任务。为设计团队添加相关游戏部分或许并不需要太久，但这些时间仍可用于其他工作。现在就把任务分配给 Copilot 云端代理吧！

1. 返回 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新建 issue 对话框。
4. 选择 **Blank issue** 使用空白模板。
5. 将 **Title** 设置为：`Show related games on the game details page`
6. 将 **Description** 设置为：

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. 选择 **Create** 创建 issue。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

  ![将 issue 分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

很快就会在 issue 的第一条评论中看到一组 👀，表示 Copilot 已开始处理！

![Copilot 使用眼睛表情符号表示正在处理 issue](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 正在认真处理第二项请求！Copilot 云端代理的工作方式类似于软件工程师，不需要主动监控它；等任务完成后再审阅即可。现在来创建并使用自定义代理。

## 总结和后续步骤

本课程介绍了 [GitHub Copilot 云端代理][copilot-agents]。可以将 issue 分配给云端代理，让它异步处理任务。Copilot 可以帮助处理技术债、创建新功能，或协助将代码从一个框架迁移到另一个框架。

你了解了以下概念：

- 自定义代码生成环境。
- 确保操作安全。
- 明确界定 issue 范围的重要性。
- 将 issue 分配给 Copilot。

云端代理正在后台处理任务，现在可以开始创建和使用自定义代理。[Copilot 云端代理也可以使用 MCP 服务器][cloud-agent-mcp]，并且可以读取前面模块介绍的自定义说明。

## 资源

- [关于 Copilot 云端代理][copilot-agents]
- [将 GitHub issue 分配给 Copilot][assign-issue]
- [Copilot 云端代理设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义代理 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
