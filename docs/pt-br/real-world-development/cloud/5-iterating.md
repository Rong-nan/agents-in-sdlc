---
title: "Exercício 5: Iteração no trabalho do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Aula anterior: Gerenciamento de agentes][previous-lesson] |
|:--|

## Revisão do trabalho

Neste laboratório, você trabalhou com o GitHub Copilot em várias tarefas voltadas à melhoria da experiência do usuário e à adição de funcionalidades. Pediu ao Copilot que adicionasse documentação ao código, criasse o recurso de jogos relacionados para a equipe de design iterar e implementasse recursos de acessibilidade, incluindo alternâncias de modo de alto contraste e modo claro. Agora, vamos explorar as alterações de código e, quando necessário, fornecer feedback ao Copilot para melhorar o trabalho.

### Cenário

Como foi destacado várias vezes, os fundamentos do design de software e de DevOps não mudam com a adição de IA generativa. Sempre devemos revisar o código gerado e seguir nosso processo normal de DevOps. Com isso em mente, vamos revisar as sugestões do GitHub Copilot para criar a documentação, o recurso de jogos relacionados e os recursos de acessibilidade antes de ativar a revisão para o restante da equipe.

## Segurança e GitHub Copilot cloud agent

Como o Copilot cloud agent executa suas tarefas de forma assíncrona e sem supervisão, certas restrições de segurança foram implementadas para manter tudo protegido. Elas incluem:

- O Copilot tem acesso somente de leitura ao repositório e acesso de escrita **somente** à branch que usará para o código.
- O cloud agent é executado dentro do GitHub Actions, que cria um ambiente separado e temporário para o trabalho.
- Todo fluxo de trabalho do GitHub Actions exige aprovação humana antes da execução.
- O [acesso a recursos externos é limitado por padrão](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall), incluindo servidores MCP.

## Revisão da documentação gerada

Vamos começar explorando a primeira solicitação de pull gerada pelo GitHub Copilot cloud agent — a que adiciona documentação ao código. Use a interface padrão de PR no GitHub.com.

> [!NOTE]
> Ao explorar a PR, talvez veja um aviso informando que o GitHub Copilot foi bloqueado por um firewall. Isso **é esperado**, pois o Copilot tem acesso limitado a recursos externos por padrão, inclusive chamadas a servidores MCP externos. Se quiser, você pode [personalizar ou desativar o firewall do Copilot cloud agent][agent-firewall].

1. Retorne ao seu repositório em github.com.
2. Selecione **Pull Requests** para abrir a lista de solicitações de pull.
3. Abra a solicitação de pull com um título semelhante a **Add missing documentation** ou outro título relacionado.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando na tarefa, a solicitação de pull terá o indicador **[WIP]**. Nesse caso, aguarde a conclusão. Isso pode levar alguns minutos; aproveite para fazer uma pausa ou refletir sobre o que aprendeu até aqui.

4. Quando a solicitação estiver pronta, selecione a aba **Files changed** e revise as alterações.

    ![Aba Files changed](../../../_images/shared-pr-files-changed.png)

5. Explore o código atualizado, que inclui os novos comentários TSDoc e outra documentação. As alterações exatas podem variar.

    Ao examinar as alterações, procure comentários TSDoc, convenções TypeScript e cabeçalhos de comentário. Eles vêm dos arquivos de instruções personalizados revisados no início do Exercício 2.

6. Depois de revisar as atualizações e confirmar que estão corretas, retorne à aba **Conversation** e role até o fim.
7. Você verá um indicador informando que alguns fluxos de trabalho aguardam aprovação.
8. Se houver fluxos aguardando aprovação, selecione **Approve and run workflows**.

   ![Aprovar e executar fluxos de trabalho](../../../_images/shared-approve-workflows.png)

9. Os fluxos entrarão na fila na seção de verificações da solicitação de pull. Se estiver tudo correto, as verificações do projeto serão aprovadas para o aplicativo Astro único. Isso pode levar alguns minutos.

## Solicitar alterações ao GitHub Copilot

Trabalhar com o Copilot em uma solicitação de pull não é uma via de sentido único. Você também pode marcar o Copilot em comentários — como faria com outros membros da equipe — na própria solicitação ou em comentários em linhas específicas do código. O Copilot verá esses comentários e iniciará outra sessão para resolvê-los. Como os resultados não são determinísticos, não fornecemos um texto prescritivo do que pedir. Algumas ideias de atualizações incluem:

- Adicionar cabeçalhos de comentário ao início de cada arquivo de código com uma breve descrição do que eles fazem.
- Adicionar comentários TSDoc aos arquivos TypeScript e Astro.
- Criar um README com uma descrição da estrutura do aplicativo Astro.

1. Adicione um comentário solicitando uma alteração na documentação gerada e marque **@copilot**, como faria com qualquer usuário. Use uma das ideias anteriores ou outra sugestão para a base de código.
2. Selecione **View Session** para acompanhar o trabalho do Copilot. Observe como ele inicia uma nova sessão para aplicar as alterações.
3. Selecione **Back to pull request** para retornar à solicitação de pull.

    ![Retorno à solicitação de pull](../../../_images/ex7-back-to-pr.png)

4. Depois que o Copilot concluir as alterações, você verá um novo commit na solicitação de pull.
5. Selecione a aba **Files changed** para revisar as alterações.

Continue iterando até ficar satisfeito. Então, transforme a PR de rascunho em pronta para revisão e mescle-a na branch principal.

![Transformar PR em pronta para revisão](../../../_images/ex7-ready-for-review.png)

## Revise o recurso de jogos relacionados

Voltemos à PR que o Copilot criou para resolver a issue sobre a exibição de jogos relacionados na página de detalhes do jogo.

1. Retorne ao seu repositório no GitHub.com.
2. Selecione a aba **Pull Requests**.
3. Selecione a PR com título semelhante a **Show related games on the game details page** ou um título mais detalhado.
4. Selecione a aba **Files changed** para revisar o código gerado.
5. Depois de revisar as atualizações e confirmar que estão corretas, retorne à aba **Conversation** e role até o fim.
6. Você verá um indicador informando que alguns fluxos de trabalho aguardam aprovação.
7. Se houver fluxos aguardando aprovação, selecione **Approve and run workflows**.

   ![Aprovar e executar fluxos de trabalho](../../../_images/shared-approve-workflows.png)

8. Os fluxos entrarão na fila na seção de verificações da solicitação de pull. Se estiver tudo correto, as verificações do projeto serão aprovadas para o aplicativo Astro único. Isso pode levar alguns minutos.
9. **Opcional:** você pode mudar para esta branch no codespace e testar manualmente o recurso de jogos relacionados. Navegue até o codespace, abra o terminal e execute os seguintes comandos (substitua `<branch-name>` pelo nome da branch criada pelo Copilot, por exemplo, **copilot/fix-8**):

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

O Copilot criou o recurso de jogos relacionados. Como antes, você pode trabalhar iterativamente com o Copilot cloud agent para solicitar atualizações. Por exemplo, talvez queira pedir que ele ajuste quantos jogos relacionados são exibidos ou que garanta que cabeçalhos de comentário e comentários TSDoc sejam adicionados (lembre-se: essa atribuição ocorreu **antes** de você atualizar suas instruções personalizadas). Como antes, faça essas solicitações adicionando um novo comentário na aba **Conversation**, que o Copilot verá e usará para iniciar uma nova sessão.

## Revise os recursos de acessibilidade

Por fim, vamos revisar os recursos de acessibilidade implementados pelo agente personalizado de acessibilidade. Esta PR deve incluir o modo de alto contraste atribuído no Exercício 3 e o modo claro solicitado no centro de controle no Exercício 4.

1. Retorne ao seu repositório no GitHub.com.
2. Selecione a aba **Pull Requests**.
3. Selecione a PR com título semelhante a **Add high contrast mode to website** ou um título mais detalhado.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando na tarefa, a solicitação de pull terá o indicador **[WIP]**. Nesse caso, aguarde a conclusão. Isso pode levar alguns minutos.

4. Selecione a aba **Files changed** para revisar o código gerado.
5. Revise a implementação, prestando atenção especial a:
   - componentes da interface que alternam entre modos;
   - uso do armazenamento local para persistir as preferências do usuário;
   - alterações de CSS ou estilo nos modos de alto contraste e claro;
   - atributos de acessibilidade (rótulos ARIA, navegação pelo teclado etc.);
   - qualquer código JavaScript/TypeScript que gerencie a troca de modos.

6. Depois de revisar as atualizações e confirmar que estão corretas, retorne à aba **Conversation** e role até o fim.
7. Você verá um indicador informando que alguns fluxos de trabalho aguardam aprovação.
8. Se houver fluxos aguardando aprovação, selecione **Approve and run workflows**.

   ![Aprovar e executar fluxos de trabalho](../../../_images/shared-approve-workflows.png)

9. Os fluxos entrarão na fila na seção de verificações da solicitação de pull. Se estiver tudo correto, as verificações do projeto serão aprovadas para o aplicativo Astro único. Isso pode levar alguns minutos.
10. **Opcional:** você pode mudar para esta branch no codespace para testar manualmente os recursos de acessibilidade. Navegue até o codespace, abra o terminal e execute os seguintes comandos (substitua `<branch-name>` pelo nome da branch criada pelo Copilot):

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    Em seguida, inicie o aplicativo e teste as alternâncias de modo de alto contraste e modo claro no navegador para confirmar que funcionam como esperado e permanecem após recarregar a página.

Observe como o agente personalizado de acessibilidade ajudou a orientar o Copilot na implementação desses recursos seguindo as melhores práticas de acessibilidade. Se identificar problemas ou melhorias de acessibilidade, você pode marcar **@copilot** em um comentário para solicitar atualizações, como fez nas PRs anteriores.

## Exercício opcional — continue delegando

O cloud agent funciona melhor quando você entrega itens reais do backlog e direciona sua atenção para outro lugar. Para criar o hábito, crie algumas issues adicionais no repositório e atribua-as ao Copilot. Algumas ideias:

- Crie um formulário de interesse de apoiadores na página de detalhes do jogo.
- Implemente paginação na página da lista de jogos.
- Adicione validação de entrada e tratamento de erros aos auxiliares de acesso aos dados.

## Resumo

Você concluiu a trilha do cloud agent. Ao longo destas aulas:

- **Inspecionou os arquivos de instruções personalizados fornecidos por este repositório** para observar seu efeito no trabalho do cloud agent.
- **Atribuiu issues ao Copilot cloud agent** e acompanhou a preparação do ambiente, o planejamento e a execução assíncrona.
- **Criou e usou um agente personalizado** para acessibilidade, adicionando alternâncias de modo de alto contraste e modo claro.
- **Usou a página de agentes do Copilot como centro de controle** para monitorar e direcionar a sessão de acessibilidade durante a execução.
- **Revisou e iterou nas solicitações de pull do cloud agent**, marcando `@copilot` para solicitar alterações e aprovando fluxos de trabalho.

## Revisão e próximos passos

Você concluiu a trilha do cloud agent. Para continuar explorando, as outras trilhas complementam o que você praticou aqui:

- 🖥️ **[Trilha do VS Code](../../vscode/)** — explore o modo agente do Copilot Chat e a integração MCP diretamente no IDE.
- 💻 **[Trilha do CLI](../../cli/)** — realize duas alterações revisadas no terminal com os modos Plan e Autopilot, habilidades de agente, um agente personalizado de QA, Playwright MCP, Agent Merge e uma ponte opcional `/delegate` para o cloud agent.

No seu próprio repositório, experimente estas ideias de acompanhamento:

- Atribua uma issue de refatoração ou cobertura de testes ao cloud agent.
- Crie um agente personalizado para outra área.
- Configure `copilot-setup-steps.yml` para outra pilha tecnológica.

## Recursos

- [GitHub Copilot][github-copilot]
- [Sobre agentes do Copilot][copilot-agents]
- [Atribuir GitHub Issues ao Copilot][assign-issue]
- [Melhores práticas do fluxo de configuração do Copilot cloud agent][cloud-agent-best-practices]
- [Configurar o firewall do Copilot cloud agent][agent-firewall]

---

| [← Aula anterior: Gerenciamento de agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
