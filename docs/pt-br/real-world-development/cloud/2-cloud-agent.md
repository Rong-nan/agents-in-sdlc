---
title: "Exercício 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Aula anterior: Instruções personalizadas][previous-lesson] |
|:--|

Provavelmente, poucas ou nenhuma organização não enfrenta dificuldades com dívida técnica. Isso pode incluir questões de segurança não resolvidas, código legado que precisa ser atualizado ou solicitações de recursos que ficaram no backlog porque simplesmente não havia tempo para implementá-las. O cloud agent do GitHub Copilot foi criado para executar tarefas como atualizar código e adicionar funcionalidades de forma autônoma. Quando o agente conclui o trabalho, ele gera uma solicitação de pull em rascunho pronta para revisão por uma pessoa desenvolvedora. Isso permite delegar tarefas tediosas, acelerar o desenvolvimento e liberar desenvolvedores para se concentrar em aspectos de maior abrangência.

Você explorará os seguintes conceitos com o Copilot cloud agent:

- personalizar o ambiente de geração de código;
- garantir que as operações sejam realizadas com segurança;
- entender a importância de issues com escopo claro;
- atribuir issues ao Copilot.

## Cenários

A Tailspin Toys deseja resolver parte de sua dívida técnica. Os contratados inicialmente contratados para criar a primeira versão do site deixaram a documentação em um estado inadequado — na prática, ela praticamente não existe. Como primeiro passo, a equipe deseja que comentários TSDoc sejam adicionados a todas as funções exportadas no aplicativo.

Além disso, a equipe de design está pronta para melhorar a descoberta de jogos. Gostariam que a página de detalhes de cada jogo exibisse jogos relacionados — outros títulos da mesma categoria — para que as pessoas continuem navegando. Ainda não precisam de uma implementação completa; querem algo utilizável para testes de aceitação da experiência. Isso é um bloqueio atualmente, mas existem outras issues com prioridade maior no momento.

Ambas são tarefas que podem ser facilmente adiadas e são excelentes candidatas para o Copilot cloud agent. O agente pode trabalhar nelas de forma assíncrona, permitindo que a pessoa desenvolvedora foque em outras tarefas e depois revise o trabalho do Copilot para confirmar se tudo está como esperado.

## Apresentação do GitHub Copilot cloud agent

O [GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) pode executar tarefas em segundo plano, de maneira semelhante a uma pessoa desenvolvedora. Assim como ao trabalhar com uma pessoa, isso pode ser feito de várias formas, inclusive [atribuindo uma GitHub Issue ao Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Após a atribuição, o Copilot cria uma solicitação de pull em rascunho para acompanhar o progresso, prepara um ambiente e começa a trabalhar na tarefa. Você pode acompanhar a sessão do Copilot enquanto ela está em andamento ou depois de concluída. Quando estiver pronta para sua revisão, a solução proposta será marcada na solicitação de pull.

## A importância de instruções com escopo claro

Não há mágica no GitHub Copilot — você não pode dispensar o raciocínio. Mesmo operações aparentemente simples ganham complexidade quando seus detalhes são examinados, por isso [defina com cuidado o escopo das tarefas para o Copilot cloud agent][cloud-agent-best-practices]. Trate-o como um copiloto de programação com IA: trabalhe por etapas, aprenda, experimente e adapte-se. Os fundamentos do desenvolvimento de software não mudam com a adição de IA generativa.

## Instruções personalizadas neste repositório

Exercícios anteriores apresentaram instruções personalizadas e a maneira como elas orientam o Copilot. Se você já concluiu uma atividade prática de instruções personalizadas, viu `.github/copilot-instructions.md` em ação; caso contrário, este é um bom momento para examiná-lo rapidamente. Antes de atribuir trabalho ao Copilot cloud agent, faça uma leitura dos arquivos de instruções já incluídos neste repositório para identificar seus efeitos posteriormente.

Abra os seguintes arquivos na interface web do GitHub do seu repositório ou em um codespace já em execução:

- `.github/copilot-instructions.md` — revise a seção **Code standards**, especialmente as expectativas para convenções TypeScript e comentários TSDoc.
- `.github/instructions/unit-tests.instructions.md` — observe o frontmatter `applyTo`, que limita essas instruções aos arquivos `**/*.test.ts`.

Ao atribuir a issue `Code lacks documentation` ao cloud agent na próxima seção, observe na solicitação de pull resultante os comentários TSDoc, as convenções TypeScript e os cabeçalhos de comentário — eles vêm desses arquivos de instruções. Ressaltaremos isso novamente ao revisar PRs em um exercício posterior.

## Configuração do ambiente de desenvolvimento para o Copilot cloud agent

Criar código, independentemente de quem esteja envolvido, normalmente exige um ambiente específico e scripts de configuração que garantam que tudo esteja pronto. Isso também vale ao atribuir tarefas ao Copilot, que executa os trabalhos de forma semelhante a um agente de engenharia de software.

O cloud agent usa o [GitHub Actions][github-actions] como ambiente. Você pode personalizá-lo criando um [fluxo de configuração especial][setup-workflow], definido em `.github/workflows/copilot-setup-steps.yml`, para ser executado antes de o trabalho começar. Isso permite que o agente tenha acesso às ferramentas e dependências de desenvolvimento necessárias. A configuração já foi preparada para o laboratório, de modo a ajudar o fluxo e viabilizar esta atividade prática. Ela garante que o Copilot tenha acesso ao Node.js, às dependências do projeto, aos binários de navegador para testes ponta a ponta e ao banco SQLite migrado e preenchido do aplicativo Astro:

```yaml
name: "Copilot Setup Steps"

# Permite testar as etapas de configuração pela aba "Actions" do repositório
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Use as menores permissões necessárias às suas etapas. O Copilot receberá seu próprio token para executar as operações.
    permissions:
      # Para clonar o repositório nas etapas de configuração, será necessário contents: read.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Configuração de frontend / aplicativo — todo o aplicativo agora usa Astro + Drizzle/libSQL
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      # Instale os navegadores do Playwright para testes ponta a ponta
      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # Migre e preencha o banco SQLite local para que compilação e testes tenham dados
      - name: Set up the database
        run: npm run db:setup
```

O arquivo é semelhante a qualquer outro fluxo do GitHub, mas apresenta alguns pontos importantes:

- Contém um único job chamado `copilot-setup-steps`. Esse job é executado no GitHub Actions antes de o Copilot começar a trabalhar na solicitação de pull.
- Observe o gatilho `workflow_dispatch`, que permite executar o fluxo manualmente pela aba **Actions** do repositório. Isso é útil para testar se o fluxo é executado corretamente em vez de aguardar o Copilot executá-lo.

## Adicionar documentação

Embora todos entendam a importância da documentação, muitos projetos têm informações desatualizadas ou não possuem documentação. Esse é o tipo de dívida técnica que muitas vezes não é resolvido, reduzindo a produtividade e dificultando a manutenção da base de código ou a integração de novas pessoas à equipe. Felizmente, o Copilot se destaca na criação de documentação, e esta é uma issue perfeita para atribuir ao Copilot cloud agent. Ele trabalhará em segundo plano para gerar a documentação necessária. Em um exercício futuro, você retornará para revisar o trabalho.

1. Navegue até seu repositório em github.com em uma nova aba do navegador.
2. Selecione a aba **Issues**.
3. Selecione **New issue** para abrir o diálogo da nova issue.
4. Selecione **Blank issue** para criar a nova issue.
5. Defina o **Title** como `Code lacks documentation`.
6. Defina o **Description** como:

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. Selecione **Create** para criar a issue.
8. No lado direito, selecione **Assign to Copilot** para abrir o diálogo de atribuição.

  ![Atribuindo o Copilot a uma issue](../../../_images/shared-assign-copilot.png)

9. Selecione **Assign**.

  ![Detalhes da atribuição do Copilot](../../../_images/ex4-assign-copilot-details.png)

10. Selecione a aba **Pull Requests**.
11. Abra a solicitação de pull recém-gerada, cujo título será semelhante a `[WIP]: Code lacks documentation`. Se a nova PR não aparecer na lista, aguarde um ou dois minutos e atualize a janela.
12. Depois de alguns minutos, você verá que o Copilot criou uma lista de tarefas.

> [!NOTE]
> Pode levar vários minutos para a lista de tarefas do Copilot aparecer na PR. O Copilot está preparando o ambiente (executando o fluxo destacado anteriormente), analisando o projeto e determinando a melhor abordagem para resolver o problema.

13. Revise a lista e as tarefas que serão concluídas.
14. Role a linha do tempo da solicitação de pull e veja uma atualização indicando que o Copilot começou a trabalhar na issue.
15. Selecione o botão **View session**.

  ![Visualização da sessão do Copilot](../../../_images/ex4-view-session.png)

> [!CAUTION]
> Talvez seja necessário atualizar a janela para ver o indicador atualizado.

16. Observe que você pode percorrer a sessão ao vivo e ver como o Copilot resolve o problema. Isso inclui explorar o código e compreender o estado, pausar para pensar e decidir o plano adequado e também criar código.

Esse processo pode levar vários minutos. Um dos principais objetivos do Copilot cloud agent é permitir que ele execute tarefas de forma assíncrona, liberando-nos para focar em outras tarefas. Aproveitaremos esse recurso atribuindo outra tarefa ao Copilot cloud agent e, ao mesmo tempo, voltaremos nossa atenção à criação de código para adicionar recursos ao aplicativo.

## Adicione uma seção de jogos relacionados à página de detalhes do jogo

Como destacado, uma das grandes vantagens do GitHub Copilot cloud agent é a capacidade de dividir o trabalho: você pode se concentrar em um conjunto de tarefas enquanto ele trabalha em outro. Embora adicionar uma seção de jogos relacionados para a equipe de design possa não levar muito tempo, esse tempo poderia ser usado em outras atividades. Vamos atribuí-la ao Copilot cloud agent.

1. Retorne ao seu repositório em github.com.
2. Selecione a aba **Issues**.
3. Selecione **New issue** para abrir o diálogo da nova issue.
4. Selecione **Blank issue** para usar o modelo em branco.
5. Defina o **Title** como: `Show related games on the game details page`
6. Defina o **Description** como:

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. Selecione **Create** para criar a issue.
8. No lado direito, selecione **Assign to Copilot** para abrir o diálogo de atribuição.

  ![Atribuindo o Copilot a uma issue](../../../_images/shared-assign-copilot.png)

9. Selecione **Assign**.

Em pouco tempo, você verá um conjunto de 👀 no primeiro comentário da issue, indicando que o Copilot está trabalhando nela.

![O Copilot usa o emoji de olhos para indicar que está trabalhando na issue](../../../_images/ex4-issue-eyes-emoji.png)

O Copilot agora está trabalhando diligentemente em sua segunda solicitação. O Copilot cloud agent trabalha de forma semelhante a um agente de engenharia de software; não é necessário monitorá-lo continuamente, mas sim revisar o trabalho após sua conclusão. Agora vamos voltar nossa atenção à criação e ao uso de agentes personalizados.

## Resumo e próximos passos

Esta lição apresentou o [GitHub Copilot cloud agent][copilot-agents]. Com o cloud agent, você pode atribuir issues ao Copilot para que ele execute o trabalho de forma assíncrona. Use-o para resolver dívidas técnicas, criar novos recursos ou migrar código de um framework para outro.

Você explorou estes conceitos:

- personalizar o ambiente de geração de código;
- garantir que as operações sejam realizadas com segurança;
- entender a importância de issues com escopo claro;
- atribuir issues ao Copilot.

Com o cloud agent trabalhando em segundo plano, podemos voltar nossa atenção à criação e ao uso de agentes personalizados. O [Copilot cloud agent também pode usar servidores MCP][cloud-agent-mcp] e possui instruções personalizadas disponíveis, que exploramos em módulos anteriores.

## Recursos

- [Sobre o Copilot cloud agent][copilot-agents]
- [Atribuir GitHub Issues ao Copilot][assign-issue]
- [Melhores práticas do fluxo de configuração do Copilot cloud agent][cloud-agent-best-practices]

| [Próxima aula: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
