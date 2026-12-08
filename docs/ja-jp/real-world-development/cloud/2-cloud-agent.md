---
title: "演習 2 - GitHub Copilot クラウドエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

技術的負債に悩んでいない組織は、ほとんどないでしょう。未解決のセキュリティ問題、更新が必要なレガシーコード、実装する時間がなくバックログに残った機能要望などがあります。GitHub Copilot のクラウドエージェントは、コードの更新や機能の追加といった作業を自律的に実行できます。作業を終えると、人間の開発者がレビューできるドラフト PR を作成します。面倒な作業を任せて開発を加速し、開発者がより大きな課題に集中できるようになります。

Copilot クラウドエージェントでは、次の内容を学びます。

- コード生成環境をカスタマイズする方法
- 操作が安全に行われるようにする方法
- Issue の範囲を明確に定めることの重要性
- Copilot に Issue を割り当てる方法

## シナリオ

Tailspin Toys には解消したい技術的負債があります。最初のサイトを構築した委託先がドキュメントを適切に整備しておらず、実際にはまったくありません。まず、アプリケーション内のすべてのエクスポートされた関数に TSDoc のドキュメントコメントを追加します。

さらに、デザインチームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリに属する他のタイトルを「関連ゲーム」として表示し、利用者が引き続きゲームを見て回れるようにします。まだ完成度の高い実装は必要なく、UX の受け入れテストに使えるものを求めています。この機能は現在、UX の受け入れテストを進める上でのブロッカーになっていますが、現時点では優先度がさらに高い Issue がほかにあります。

どちらも、優先順位が下がりやすいタスクの例です。Copilot クラウドエージェントに割り当てれば、非同期に作業を進めてもらい、開発者は別のタスクに取り組めます。その後、戻って成果をレビューし、期待どおりか確認できます。

## GitHub Copilot クラウドエージェントの紹介

[GitHub Copilot クラウドエージェント](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)は、人間の開発者と同じようにバックグラウンドでタスクを実行できます。[GitHub Issue を Copilot に割り当てる](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)方法など、いくつかの方法で作業を依頼できます。割り当てると、Copilot は進捗を追跡するドラフトプルリクエストを作成し、環境をセットアップしてタスクに取りかかります。作業中でも完了後でも、Copilot のセッションを確認できます。提案された解決策のレビュー準備ができると、プルリクエストで通知されます。

## 適切な範囲の指示が重要

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。一見簡単な操作でも、詳しく見ると複雑さが見えてきます。そのため、[Copilot クラウドエージェントに依頼するタスクの範囲を慎重に決めてください][cloud-agent-best-practices]。AI ペアプログラマーとして扱い、段階を踏んで学び、試し、改善します。生成 AI を導入しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習では、カスタム指示と、それが Copilot を導く仕組みを確認しました。カスタム指示の演習をすでに行った場合は、`.github/copilot-instructions.md` が機能することを確認しています。まだの場合は、ここで内容を簡単に確認しましょう。Copilot クラウドエージェントに作業を割り当てる前に、このリポジトリに用意された指示ファイルを読み取り専用で確認して、後でその効果を見分けられるようにします。

GitHub Web UI でリポジトリの次のファイルを開くか、Codespace を起動済みの場合は Codespace で開きます。

- `.github/copilot-instructions.md` — **Code standards** セクション、特に TypeScript の規約と TSDoc ドキュメントコメントに関する要件を確認します。
- `.github/instructions/unit-tests.instructions.md` — `applyTo` フロントマターに注目してください。この指示は `**/*.test.ts` に適用されます。

次のセクションで `Code lacks documentation` Issue をクラウドエージェントに割り当てると、TSDoc ドキュメントコメント、TypeScript の規約、コメントヘッダーがプルリクエストに反映されるか確認できます。これらの指示ファイルの内容は、後の演習で PR をレビューするときにもう一度取り上げます。

## Copilot クラウドエージェントの開発環境をセットアップする

誰が作業する場合でも、コードを作成するには通常、適切な状態を保つための環境やセットアップスクリプトが必要です。Copilot にタスクを割り当てる場合も同様で、クラウドエージェントはソフトウェアエンジニアのように作業します。

クラウドエージェントは、作業環境に [GitHub Actions][github-actions] を使います。`.github/workflows/copilot-setup-steps.yml` で設定する[専用のセットアップワークフロー][setup-workflow]を作成すると、エージェントが作業を始める前に実行される環境をカスタマイズできます。これにより、必要な開発ツールや依存関係を利用できるようになります。このラボを円滑に進め、学習に集中できるよう、あらかじめ設定済みです。単一の Astro アプリのために、Node.js、プロジェクトの依存関係、エンドツーエンドテスト用のブラウザーバイナリ、マイグレーションとシードを適用した SQLite データベースを利用できるようにします。

```yaml
name: "Copilot Setup Steps"

# リポジトリの Actions タブからセットアップ手順をテストできます。
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 必要な手順に最低限必要な権限を設定します。Copilot には操作用の独自トークンが付与されます。
    permissions:
      # 依存関係のインストールなどでセットアップ手順内にリポジトリをクローンする場合は、`contents: read` 権限が必要です。ここでクローンしない場合は、手順の完了後に Copilot が自動でクローンします。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js (アプリ全体が Astro + Drizzle/libSQL になりました)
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

      # ビルドとテストでデータを利用できるように、ローカル SQLite データベースをマイグレーションしてシードします。
      - name: Set up the database
        run: npm run db:setup
```

一般的な GitHub ワークフローファイルと同じ形式ですが、いくつか重要な点があります。

- `copilot-setup-steps` というジョブが 1 つあります。このジョブは、Copilot がプルリクエストの作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーを使うと、リポジトリの **Actions** タブからワークフローを手動実行できます。Copilot の実行を待たずに、ワークフローが正常に動くかテストできます。

## ドキュメントを追加する

ドキュメントの重要性は広く理解されていますが、多くのプロジェクトでは情報が古かったり、まったく不足していたりします。この種の技術的負債は放置されやすく、生産性を下げ、コードベースの保守や新しい開発者の参加を難しくします。Copilot はドキュメントの作成が得意なので、この作業はクラウドエージェントに割り当てるのに適した Issue です。バックグラウンドで必要なドキュメントを作成してもらい、後の演習で成果をレビューします。

1. 新しいブラウザータブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい Issue のダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次のテキストを入力します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選択して Issue を作成します。
8. 右側にある **Assign to Copilot** を選択して、割り当てダイアログを開きます。

    ![Copilot を Issue に割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。
10. **Pull Requests** タブを選択します。
11. 新しく作成されたプルリクエストを開きます。タイトルは `[WIP]: Code lacks documentation` のようなものです。一覧に PR が表示されない場合は、少し待ってからブラウザーを更新してください。
12. 数分後、Copilot が TODO リストを作成したことを確認できます。

> [!NOTE]
> Copilot の TODO リストが PR に表示されるまで、数分かかることがあります。Copilot は前述のワークフローを実行して環境を作り、プロジェクトを分析して、課題に取り組む方法を検討しています。

13. リストを確認し、Copilot が実行するタスクを確認します。
14. プルリクエストのタイムラインを下にスクロールすると、Copilot が Issue の作業を開始したことを示す更新があります。
15. **View session** ボタンを選択します。

    ![Copilot セッションの表示](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 表示が更新されない場合は、ウィンドウを更新してください。

16. ライブセッションをスクロールして、Copilot がどのように問題を解決しているか確認します。コードを調べて状態を理解し、適切な計画を考えるために一時停止し、コードを作成する様子を確認できます。

この作業には数分かかるでしょう。Copilot クラウドエージェントの主な目的は、作業を非同期に進めて、ほかの作業に集中できるようにすることです。この機能を活用し、別のタスクもクラウドエージェントに割り当てる一方で、アプリケーションに機能を追加するコードを書きましょう。

## ゲーム詳細ページに関連ゲームのセクションを追加する

GitHub Copilot クラウドエージェントの大きな利点の一つは、作業を分担できることです。デザインチーム向けの関連ゲームのセクションを追加する作業は長時間かからないかもしれませんが、その時間を別の作業に使えます。クラウドエージェントに割り当ててみましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい Issue のダイアログを開きます。
4. **Blank issue** を選択して、空のテンプレートを使います。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次のテキストを入力します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. **Create** を選択して Issue を作成します。
8. 右側にある **Assign to Copilot** を選択して、割り当てダイアログを開きます。

    ![Copilot を Issue に割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

まもなく、Issue の最初のコメントに 👀 が表示され、Copilot が作業中であることがわかります。

![目の絵文字で Issue の作業中を示す Copilot](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼にも取り組んでいます。Copilot クラウドエージェントはソフトウェアエンジニアと同じように作業するため、常に監視する必要はありません。作業の完了後にレビューできます。それでは、カスタムエージェントの作成と使用について確認しましょう。

## まとめと次のステップ

このレッスンでは、[GitHub Copilot クラウドエージェント][copilot-agents]について学びました。クラウドエージェントに Issue を割り当てると、非同期に作業を進められます。技術的負債への対応、新機能の作成、別のフレームワークへのコード移行などを依頼できます。

次の内容を確認しました。

- コード生成環境をカスタマイズする方法
- 操作が安全に行われるようにする方法
- Issue の範囲を明確に定めることの重要性
- Copilot に Issue を割り当てる方法

クラウドエージェントがバックグラウンドで作業する間に、次はカスタムエージェントの作成と使用に取り組みます。[Copilot クラウドエージェントでは MCP サーバーも利用でき][cloud-agent-mcp]、前のモジュールで確認したカスタム指示も使用できます。

## リソース

- [Copilot クラウドエージェントについて][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot クラウドエージェントのセットアップワークフローに関するベストプラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
