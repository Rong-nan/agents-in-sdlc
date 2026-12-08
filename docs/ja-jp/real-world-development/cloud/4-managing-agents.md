---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

この数回の演習では、Copilot クラウドエージェントに、ユーザー体験の改善や機能追加を目的とする 3 つの別々のタスクを依頼しました。クラウドエージェントは非同期かつ自律的に作業しますが、タスクを監視することも大切です。

クラウドエージェントに割り当てたタスクを管理するツールはいくつかあります。その一つが GitHub.com の[エージェントページ][agents-page]です。この Mission control では、オープンなプルリクエスト (PR) があるすべてのエージェントタスクを確認できます。実行された操作を調べたり、進行中のセッションを誘導したりできます。

このレッスンでは、次のことを行います。

- エージェントページでクラウドエージェントのタスクを監視します。
- 進行中のセッションを誘導し、機能の追加を依頼します。

## シナリオ

エージェントにハイコントラストモードの作成を依頼した後、チームはライトモードも追加するとよいと考えました。サイトのスタイルと切り替え機能を更新しているため、同時に追加するのが自然です。エージェントの作業を誘導し、ハイコントラストモードに加えてライトモードも追加してもらいましょう。

## Copilot クラウドエージェントのタスクを確認する

Copilot クラウドエージェントに割り当てたタスクの現在の状態を確認しましょう。

1. [Copilot エージェントページ](https://github.com/copilot/agents)を開きます。
2. メインペインと左側のペインにあるタスク一覧を確認します。次のような、Copilot に割り当てたタスクが表示されます。
   - コードベースのドキュメントを更新する
   - ゲーム変更用の API を生成する
   - Web サイトにハイコントラストモードを追加する
3. 実行中のタスクを選択します。Copilot が行った次のような作業を確認できます。
   - リポジトリからコードをチェックアウトする
   - Copilot が作業する環境を作成する
   - MCP サーバーを設定する
   - 割り当てられたタスクを完了するための各種手順を実行する

> [!NOTE]
> 表示される具体的な手順は、Copilot の作業状況や採用した方法によって異なります。

4. 右側に表示されるプルリクエスト (PR) ペインも確認します。PR と変更されたファイルを表示し、追加の監視を行えます。

## クラウドエージェントを誘導する

実行中のタスクを確認できました。次に、ハイコントラストモードの作業中にライトモードの切り替え機能も追加するよう Copilot に依頼します。

1. ハイコントラストモードの追加に関するセッションを選択します。正確なタイトルは Copilot が付けた名前や作業状況によって異なります。

    ![Mission control に表示されるアクセシビリティセッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業が始まったことを示すメッセージが表示されるまで、数分間セッションを確認します。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![エージェントページのクラウドエージェントタスク。Copilot の作業中にアクティブなセッションを誘導するダイアログが強調表示されています](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業の流れに追加したことを確認します。

## Copilot に作業を任せる

これまでと同様に、Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で作業中だった手順を終えた後、新しい依頼を作業の流れに組み込みます。

この作業にも数分かかります。待つ間に、ここまでに学んだことを振り返りましょう。

## まとめと次のステップ

このレッスンでは、Copilot クラウドエージェントのタスクを監視し、誘導するための中心的な場所である Copilot エージェントページを確認しました。この Mission control では、進行中および完了したタスクを追跡し、実行中の作業をレビューし、途中でタスクの方向を修正できます。

次の内容を確認しました。

- Mission control とエージェントページでクラウドエージェントのタスクを監視する
- 進行中のセッションを誘導して、機能の追加を依頼する

Copilot がアクセシビリティ機能を実装している間に、次は Copilot が作成したプルリクエストを[反復して改善][next-lesson]します。

## リソース

- [Copilot エージェントページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復改善 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
