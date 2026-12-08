---
title: "Exercício 4 - Monitoramento e gerenciamento de agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Nos exercícios anteriores, você pediu ao Copilot cloud agent que assumisse três tarefas separadas voltadas à melhoria da experiência do usuário e à adição de funcionalidades. Embora o cloud agent tenha sido criado para operar de forma assíncrona e autônoma, monitorar essas tarefas continua importante.

Há várias ferramentas disponíveis para gerenciar as tarefas atribuídas ao cloud agent, incluindo a [página de agentes][agents-page] no GitHub.com. Nesse centro de controle, você pode ver todas as tarefas de agentes com solicitações de pull abertas. Também pode explorar as operações realizadas e até direcionar uma sessão em andamento para orientá-la.

Nesta lição, você:

- explorará a página de agentes para monitorar tarefas do cloud agent;
- direcionará uma sessão em andamento para solicitar funcionalidade adicional.

## Cenário

Depois de atribuir ao agente a criação de um modo de alto contraste, a equipe percebeu que seria útil adicionar também um modo claro. Como o trabalho já estava atualizando o estilo do site e adicionando a funcionalidade de alternância, parecia lógico incluir esse recurso. Você deseja direcionar o trabalho do agente para garantir que ele adicione o modo claro além do modo de alto contraste.

## Revise as tarefas do GitHub Copilot cloud agent

Vamos verificar o status atual de todas as tarefas atribuídas ao Copilot cloud agent.

1. Navegue até a [página de agentes do Copilot](https://github.com/copilot/agents).
2. Observe a lista de tarefas no painel principal e no painel esquerdo. Você deverá ver as tarefas atribuídas ao Copilot, incluindo:
    - atualização da documentação da base de código;
    - geração de APIs para modificar jogos;
    - adição de um modo de alto contraste ao site.
3. Selecione uma das tarefas em execução. Revise as tarefas executadas pelo Copilot. Elas podem incluir:
    - fazer o checkout do código do repositório;
    - criar o ambiente de trabalho do Copilot;
    - configurar servidores MCP;
    - executar várias etapas para concluir a tarefa atribuída.

> [!NOTE]
> As etapas exatas variam conforme o estado do trabalho do Copilot e a abordagem usada.

4. Observe também o painel da solicitação de pull à direita. Ele permite acompanhar a PR e os arquivos alterados para monitoramento adicional.

## Direcionar o cloud agent

Agora que você viu as tarefas ativas, vamos pedir ao Copilot que inclua a alternância do modo claro enquanto ele trabalha no modo de alto contraste.

1. Selecione a sessão relacionada à adição do modo de alto contraste. O título exato pode variar conforme o nome usado pelo Copilot e o estado atual do trabalho.

    ![Sessão de acessibilidade no centro de controle](../../../_images/ex6-accessibility-session.png)

2. Observe a sessão por alguns minutos, até que ela indique que a configuração foi concluída e o trabalho começou. Isso será visível quando você vir mensagens semelhantes às mostradas abaixo.
3. No diálogo **Steer active session while Copilot is working**, adicione o seguinte prompt:

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Captura de tela da tarefa do cloud agent na página de agentes, com o diálogo para direcionar a sessão ativa destacado](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pressione <kbd>Enter</kbd> para enviar o prompt.
5. Observe como o Copilot reconhece o prompt e o incorpora ao fluxo.

## Deixe o Copilot fazer o trabalho

Como antes, o Copilot começará a trabalhar na tarefa atualizada. Ele incorporará a nova solicitação ao fluxo depois de concluir a etapa específica em que estava trabalhando quando você enviou a mensagem.

Como antes, isso levará alguns minutos. Aproveite o tempo para pausar e refletir sobre tudo o que você aprendeu e explorou até aqui.

## Resumo e próximos passos

Esta lição apresentou a página de agentes do Copilot, seu centro central para monitorar e orientar tarefas do GitHub Copilot cloud agent. Nesse centro de controle, você pode acompanhar todas as tarefas ativas e concluídas, revisar o trabalho realizado e até redirecionar tarefas em andamento para ajustar o escopo ou fornecer orientações adicionais.

Você explorou estes conceitos:

- como usar o centro de controle e a página de agentes para monitorar tarefas do cloud agent;
- como redirecionar uma sessão em andamento para solicitar funcionalidade adicional.

Com o Copilot concluindo o trabalho nos recursos de acessibilidade, podemos agora voltar nossa atenção à [iteração nas solicitações de pull criadas pelo Copilot][next-lesson].

## Recursos

- [Página de agentes do Copilot][agents-page]
- [Sobre agentes personalizados][custom-agents]

---

| [← Aula anterior: Agentes personalizados][previous-lesson] | [Próxima aula: Iteração no trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
